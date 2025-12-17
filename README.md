# MQTT Broker (Eclipse Mosquitto) with Auth via Docker and Kubernetes

This repo provides a ready-to-run Mosquitto MQTT broker requiring username/password authentication, both for Docker and Kubernetes.

## MicroK8s/Kubectl Quick Commands

Cluster and basics:

```
# Wait until MicroK8s is fully ready
microk8s status --wait-ready
# List all namespaces in the cluster
microk8s.kubectl get ns
```

Workload health (namespace: mqtt-broker):

```
# List Pods and Services
microk8s.kubectl -n mqtt-broker get pods,svc
# Show Pods with node IP/host and more details
microk8s.kubectl -n mqtt-broker get pods -o wide
# Show resolved endpoints (Pod IPs) behind Services
microk8s.kubectl -n mqtt-broker get endpoints
# Detailed info about Mosquitto Pods (state, reasons, events)
microk8s.kubectl -n mqtt-broker describe pod -l app=mosquitto
# Follow Mosquitto logs (last 200 lines, then stream)
microk8s.kubectl -n mqtt-broker logs -l app=mosquitto --tail=200 -f
# Recent events ordered by time (good for diagnosing issues)
microk8s.kubectl -n mqtt-broker get events --sort-by=.lastTimestamp
```

Rollouts and debugging:

```
# Watch Deployment rollout progress until complete
microk8s.kubectl -n mqtt-broker rollout status deploy/mosquitto
# Restart the Deployment (recreate Pods)
microk8s.kubectl -n mqtt-broker rollout restart deploy/mosquitto
# Forward local port 1883 to the Service for quick testing
microk8s.kubectl -n mqtt-broker port-forward svc/mosquitto 1883:1883
```

Resources (if metrics-server enabled):

```
# Show CPU and memory usage per Pod
microk8s.kubectl top pods -n mqtt-broker
```

Host port check (ensure 6183 is bound by the pod and not by Docker):

```
# Check which process (if any) is listening on 6183
ss -ltnp | grep 6183 || sudo ss -ltnp | grep 6183
```

## VM Access

Access your VM via:

```
ssh <login>@andromeda.lasdpc.icmc.usp.br -p 2183
```

External access: your professor opened port `6183`. We'll expose internal MQTT port `1883` as `6183` externally.

## Quick Start (VM + MicroK8s)

1) Copy the project to the VM

```
scp -P 2183 -r /home/draude/Documents/IC/mqtt-broker ema@andromeda.lasdpc.icmc.usp.br:~/mqtt-broker
```

2) SSH into the VM

```
ssh ema@andromeda.lasdpc.icmc.usp.br -p 2183
```

3) Install/prepare MicroK8s (if not already)

```
sudo snap install microk8s --classic
sudo usermod -aG microk8s $USER
sudo chown -f -R $USER ~/.kube || true
newgrp microk8s <<'EOF'
microk8s status --wait-ready
microk8s enable dns
microk8s enable hostpath-storage
EOF
```

4) Create Mosquitto credentials (run as your normal user)

```
cd ~/mqtt-broker
mkdir -p mosquitto
sudo apt update && sudo apt install -y mosquitto-clients
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>
```

5) Deploy to Kubernetes (Service=ClusterIP; Pod binds hostPort=6183)

```
cd ~/mqtt-broker
docker compose down 2>/dev/null || true  # ensure port 6183 is free

microk8s.kubectl apply -f k8s/namespace.yaml
microk8s.kubectl apply -f k8s/configmap.yaml -n mqtt-broker

microk8s.kubectl -n mqtt-broker create secret generic mosquitto-auth \
  --from-file=passwordfile=mosquitto/passwordfile --dry-run=client -o yaml | \
  microk8s.kubectl apply -f -

microk8s.kubectl apply -f k8s/deployment.yaml -n mqtt-broker
microk8s.kubectl apply -f k8s/service.yaml -n mqtt-broker

microk8s.kubectl -n mqtt-broker get pods,svc
microk8s.kubectl -n mqtt-broker logs -l app=mosquitto --tail=100
```

6) Test

```
# From the VM
mosquitto_sub -h 127.0.0.1 -p 6183 -t test/topic -u <user> -P <password> &
mosquitto_pub -h 127.0.0.1 -p 6183 -t test/topic -m "hello" -u <user> -P <password>

# From outside the VM (replace <vm-ip>)
mosquitto_sub -h <vm-ip> -p 6183 -t test/topic -u <user> -P <password> &
mosquitto_pub -h <vm-ip> -p 6183 -t test/topic -m "hello" -u <user> -P <password>
```

## Copy the project to the VM (SCP)

From your local machine, run:

```
scp -P 2183 -r /home/draude/Documents/IC/mqtt-broker ema@andromeda.lasdpc.icmc.usp.br:~/mqtt-broker
```

## Docker Setup

1. Create the password file:

```
# Install mosquitto-clients if not present
sudo apt update
sudo apt install -y mosquitto-clients

# Inside the repo root
cd /home/draude/Documents/IC/mqtt-broker
mkdir -p mosquitto/data mosquitto/log

# Create password file with a user and password
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>
```

2. Start broker (host port 6183 -> container 1883):

```
docker compose up -d
```

3. Test publish/subscribe:

```
# In one terminal
mosquitto_sub -h localhost -p 6183 -t test/topic -u <user> -P <password>

# In another terminal
mosquitto_pub -h localhost -p 6183 -t test/topic -m "hello" -u <user> -P <password>
```

To change the exposed port, edit `docker-compose.yml` ports mapping (left side of `6183:1883`).

## Kubernetes Setup

Note: Most clusters restrict NodePort to 30000-32767. Since your external port is 6183, this setup binds the pod directly to the node using `hostPort: 6183`.

0. Install a local Kubernetes on the VM (MicroK8s recommended):

```
sudo snap install microk8s --classic
sudo usermod -aG microk8s $USER
sudo chown -f -R $USER ~/.kube || true
newgrp microk8s <<'EOF'
microk8s status --wait-ready
microk8s enable dns
microk8s enable hostpath-storage
EOF

# Use one of the following kubectl options:
# Option A (simplest): always call `microk8s.kubectl` instead of `kubectl`
# Option B: create kubeconfig for your user so plain `kubectl` works
#   mkdir -p ~/.kube && microk8s config > ~/.kube/config
# Option C: if you want the snap alias and do NOT have snap kubectl installed
#   sudo snap remove kubectl && sudo snap alias microk8s.kubectl kubectl

# Re-enter your shell or `exec $SHELL -l` so group changes apply
```

1. Create namespace and config (replace `kubectl` with `microk8s.kubectl` if you didn't set kubeconfig):

```
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml -n mqtt-broker
```

2. Create secret from your local password file:

```
# Option A: from existing password file
kubectl -n mqtt-broker create secret generic mosquitto-auth \
  --from-file=passwordfile=mosquitto/passwordfile

# Option B: use the provided manifest (edit `k8s/secret.yaml`)
# kubectl apply -f k8s/secret.yaml -n mqtt-broker
```

3. Deploy and service (Service is ClusterIP; pod binds hostPort 6183):

```
kubectl apply -f k8s/deployment.yaml -n mqtt-broker
kubectl apply -f k8s/service.yaml -n mqtt-broker
kubectl -n mqtt-broker get pods,svc

# Troubleshooting: if `kubectl` still points to the wrong cluster/context
# Use: microk8s.kubectl -n mqtt-broker get pods,svc

Important:
- Ensure the password file exists before creating the Secret:

```
# If needed, create it on the VM
sudo apt update && sudo apt install -y mosquitto-clients
cd ~/mqtt-broker
mkdir -p mosquitto
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>
```

- If you previously started Docker compose mapping `6183:1883`, stop it before applying the Kubernetes Deployment (hostPort 6183 must be free):

```
cd ~/mqtt-broker
docker compose down
```
```

4. External access options:

- Direct via hostPort: connect to `<vm-ip>:6183` (opened by your professor).
- Port-forward (quick test):

```
kubectl -n mqtt-broker port-forward svc/mosquitto 1883:1883
```

5. Test from client:

```
mosquitto_sub -h <vm-ip> -p 6183 -t test/topic -u <user> -P <password>
mosquitto_pub -h <vm-ip> -p 6183 -t test/topic -m "hello" -u <user> -P <password>
```

## VM Setup (commands to run inside the VM)

SSH into the VM:

```
ssh ema@andromeda.lasdpc.icmc.usp.br -p 2183
```

Docker option:

```
# Go to project folder you copied via scp
cd ~/mqtt-broker

# Ensure data/log folders exist
mkdir -p mosquitto/data mosquitto/log

# If you haven't created the password file locally, you can create it here too
# Replace <user> and <password>
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>

# Start broker exposing external port 6183
docker compose up -d

# Verify logs
docker logs -f mosquitto

# Test locally from VM
mosquitto_sub -h localhost -p 6183 -t test/topic -u <user> -P <password> &
mosquitto_pub -h localhost -p 6183 -t test/topic -m "hello" -u <user> -P <password>
```

Kubernetes option:

```
# Go to project folder
cd ~/mqtt-broker

# Namespace and config
microk8s.kubectl apply -f k8s/namespace.yaml
microk8s.kubectl apply -f k8s/configmap.yaml -n mqtt-broker

# Create secret from password file
microk8s.kubectl -n mqtt-broker create secret generic mosquitto-auth \
  --from-file=passwordfile=mosquitto/passwordfile --dry-run=client -o yaml | \
  microk8s.kubectl apply -f -

# Deploy and Service (ClusterIP); Pod binds hostPort 6183
microk8s.kubectl apply -f k8s/deployment.yaml -n mqtt-broker
microk8s.kubectl apply -f k8s/service.yaml -n mqtt-broker

# Check resources
microk8s.kubectl -n mqtt-broker get pods,svc

# Test from another machine using VM's external IP and port 6183
# Example (replace <vm-ip>)
mosquitto_sub -h <vm-ip> -p 6183 -t test/topic -u <user> -P <password> &
mosquitto_pub -h <vm-ip> -p 6183 -t test/topic -m "hello" -u <user> -P <password>
```

### Troubleshooting

- Permission denied writing `mosquitto/passwordfile` in your home: avoid running as `root` in `/home/<user>` on environments with NFS root-squash. Create the file as your normal user instead:

```
exit  # if inside a root shell
cd ~/mqtt-broker
mkdir -p mosquitto
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>
```

- If you accidentally created files as root, fix ownership:

```
sudo chown -R $USER:$USER ~/mqtt-broker
```

- Insufficient permissions to access MicroK8s:

```
sudo usermod -aG microk8s $USER
sudo chown -R $USER:$USER ~/.kube || true
newgrp microk8s
microk8s status --wait-ready
```

- kubectl alias conflict:

```
# Prefer using microk8s.kubectl
# Or write kubeconfig so plain kubectl works:
mkdir -p ~/.kube && microk8s config > ~/.kube/config
# Or remove snap kubectl, then alias:
# sudo snap remove kubectl && sudo snap alias microk8s.kubectl kubectl
```

- Secret creation: file not found:

```
cd ~/mqtt-broker
mkdir -p mosquitto
mosquitto_passwd -b -c mosquitto/passwordfile <user> <password>
```

- Service nodePort outside valid range (do NOT use NodePort=6183):

```
microk8s.kubectl -n mqtt-broker delete svc mosquitto || true
microk8s.kubectl apply -f k8s/service.yaml -n mqtt-broker  # ClusterIP
```

- Deployment decoding error (apiVersion/labels):

```
sed -n '1,20p' k8s/deployment.yaml | sed -n '1,20p'
# Ensure it starts with: apiVersion: apps/v1
# And labels are under: metadata: labels:
```

- Port 6183 already in use (Docker or other process):

```
cd ~/mqtt-broker
docker compose down || true
microk8s.kubectl -n mqtt-broker rollout restart deploy/mosquitto
ss -ltnp | grep 6183 || sudo ss -ltnp | grep 6183
```

## Notes

- Authentication: `allow_anonymous false` is set, requiring valid user/password.
- Persistence: Enabled and data is stored in `/mosquitto/data`.
- Logging: Directed to stdout; access via `docker logs mosquitto` or `kubectl logs`.
- Adjust resource limits, replicas, and probes as needed for production.
