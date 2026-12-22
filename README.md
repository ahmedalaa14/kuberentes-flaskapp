# Flask and MySQL on Kubernetes

A small Flask application backed by MySQL, deployed to a local Minikube cluster. Kubernetes runs two Flask replicas and a single MySQL StatefulSet, with services for application and database traffic.

## Architecture

![Architecture diagram for the Flask and MySQL Minikube deployment](docs/architecture.svg)

HTTP requests enter through the Flask NodePort service and are routed to either Flask pod. The app connects to MySQL through the headless `db-service`; MySQL stores its data on a persistent volume claim. ConfigMaps provide non-sensitive settings and a Kubernetes Secret provides the database password.

## Prerequisites

- Docker
- Minikube
- `kubectl`

Start Minikube and check that `kubectl` is using its context:

```bash
minikube start
kubectl config current-context
```

The context should be `minikube`.

## Build and load the images locally

Build both images from this repository and load them into Minikube:

```bash
docker build -t ahmedalaa14/flask-k8s:latest ./flaskapp
docker build -t ahmedalaa14/mysql:latest ./database

minikube image load ahmedalaa14/flask-k8s:latest
minikube image load ahmedalaa14/mysql:latest
```

These commands make the images available in Minikube's local image store. **They do not push images to Docker Hub.** The Kubernetes manifests use `imagePullPolicy: Never`, so the image names and tags must match exactly.

To confirm Minikube has both images:

```bash
minikube image ls | grep -E 'ahmedalaa14/(flask-k8s|mysql)'
```

## Deploy

Run these commands from the repository root. Create the namespace first, then apply the application resources:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -R \
  -f k8s/configmaps \
  -f k8s/database \
  -f k8s/flask \
  -f k8s/secrets \
  -f k8s/storage \
  -f k8s/limitrange.yaml \
  -f k8s/networkploicy.yaml
```

The empty `k8s/ingress.yaml` is intentionally excluded; this setup currently exposes the app with a NodePort, not an Ingress.

Check that the pods and service endpoints are ready:

```bash
kubectl get pods,services,endpoints -n flaskapp
kubectl rollout status deployment/flask-deployment -n flaskapp
kubectl rollout status statefulset/mysql -n flaskapp
```

Expected: two ready Flask pods, one ready MySQL pod, and endpoints listed for `flask-nodeport-service` and `db-service`.

## Configuration

| Resource | Purpose |
| --- | --- |
| `k8s/configmaps/configmap-flask.yaml` | Flask database host, database name, and username |
| `k8s/configmaps/configmap-database.yaml` | MySQL database name |
| `k8s/secrets/mysql-secret.yaml` | Development root and application database passwords |
| `k8s/storage/pv.yaml` | Optional host-path PersistentVolume example |
| `k8s/networkploicy.yaml` | Allows MySQL ingress only from pods labeled `app=flaskapp-pod` |

The workloads read their database settings from `flask-config`, `mysql-config`, and `mysql-secret`. After changing a ConfigMap or Secret, recreate the affected pods so they receive the updated environment variables:

```bash
kubectl rollout restart deployment/flask-deployment -n flaskapp
kubectl rollout restart statefulset/mysql -n flaskapp
```

## Open and test the app

For Minikube's Docker driver on Linux, use the Minikube service helper. Keep this command running in its terminal; it prints a local URL:

```bash
minikube service flask-nodeport-service -n flaskapp --url
```

Open the printed URL in a browser, or test it from another terminal:

```bash
curl -i <URL_FROM_MINIKUBE_SERVICE>
curl -i <URL_FROM_MINIKUBE_SERVICE>/health
```

The root route (`/`) displays data from MySQL and inserts a sample row on each request. The health route (`/health`) returns `OK` without accessing the database.

The NodePort is `32707`. On setups where the Minikube node IP is reachable from the host, you can also use:

```bash
minikube ip
curl -i http://<MINIKUBE_IP>:32707/
curl -i http://<MINIKUBE_IP>:32707/health
```

## Scaling and persistence

Scale the stateless Flask Deployment independently of MySQL:

```bash
kubectl scale deployment/flask-deployment --replicas=3 -n flaskapp
kubectl get pods -n flaskapp -l app=flaskapp-pod
```

MySQL uses a StatefulSet volumeClaimTemplate named `mysql-storage`. A pod restart preserves data when the underlying PersistentVolumeClaim remains present:

```bash
kubectl get pvc -n flaskapp
kubectl delete pod/mysql-0 -n flaskapp
kubectl rollout status statefulset/mysql -n flaskapp
```

Each call to `/` inserts a row. You can use repeated requests and then inspect the pod logs or exec into MySQL to confirm that the row count persists across restarts:

```bash
kubectl exec -n flaskapp statefulset/mysql -- \
  bash -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" mydatabase -e "SELECT COUNT(*) FROM items;"'
```

## Remove the deployment

Delete the namespace to remove the namespaced application resources:

```bash
kubectl delete namespace flaskapp
```

To stop the local cluster while retaining it for later use:

```bash
minikube stop
```

## Troubleshooting

### `ErrImageNeverPull` or `ErrImagePull`

With `imagePullPolicy: Never`, Kubernetes will not download a missing image. Build and load the exact image used by each workload:

```bash
docker build -t ahmedalaa14/flask-k8s:latest ./flaskapp
docker build -t ahmedalaa14/mysql:latest ./database
minikube image load ahmedalaa14/flask-k8s:latest
minikube image load ahmedalaa14/mysql:latest
```

Check the image names and tags in `k8s/flask/deployment.yaml` and `k8s/database/statefulset.yaml`. After loading a previously missing image, restart the affected workload:

```bash
kubectl rollout restart deployment/flask-deployment -n flaskapp
kubectl rollout restart statefulset/mysql -n flaskapp
kubectl get pods -n flaskapp -w
```


### Service manifest reports unknown fields under `metadata`

Kubernetes Service fields such as `selector`, `type`, and `ports` belong under `spec`, not `metadata`. The NodePort manifest is at `k8s/flask/NodePort.yaml`.

### A pod is not ready or keeps restarting

Inspect its events and logs:

```bash
kubectl describe pods -n flaskapp
kubectl logs -n flaskapp deployment/flask-deployment
kubectl logs -n flaskapp statefulset/mysql
kubectl get events -n flaskapp --sort-by=.lastTimestamp
```

Confirm the required ConfigMaps and Secret exist:

```bash
kubectl get configmaps,secrets -n flaskapp
```

### The app cannot connect to MySQL

Check that the MySQL pod is ready and the headless service has an endpoint:

```bash
kubectl get pods,services,endpoints -n flaskapp
kubectl logs -n flaskapp statefulset/mysql
```

The Flask configuration uses `db-service` as the MySQL host. Verify that `flask-config`, `mysql-config`, and `mysql-secret` exist in the `flaskapp` namespace, and that both workloads use the same database credentials.

### The NodePort times out from the host

Some Minikube drivers, including Docker on Linux, do not make the node IP directly reachable from the host. Use the service helper instead:

```bash
minikube service flask-nodeport-service -n flaskapp --url
```

Keep the command running while accessing the printed URL. If it still fails, check that the service has ready endpoints:

```bash
kubectl get service/flask-nodeport-service endpoints/flask-nodeport-service -n flaskapp
kubectl get pods -n flaskapp -o wide
```

### The service has no endpoints

Services only route traffic to matching, ready pods. Check pod readiness and compare the service selectors with the pod labels:

```bash
kubectl describe service flask-nodeport-service -n flaskapp
kubectl get pods --show-labels -n flaskapp
kubectl get endpoints flask-nodeport-service -n flaskapp
```

The Flask services select pods labeled `app=flaskapp-pod`.

## Security note

The checked-in Secret manifest contains development credentials. Do not use these credentials in a shared or production cluster; use appropriately managed secrets and avoid committing real credentials to source control.

## Repository layout

```text
.
├── database/          # MySQL image and initialization SQL
├── docs/              # Architecture diagram
├── flaskapp/          # Flask application and image definition
└── k8s/
    ├── configmaps/
    ├── database/      # MySQL StatefulSet and service
    ├── flask/         # Flask Deployment and services
    ├── secrets/
    └── storage/
```
