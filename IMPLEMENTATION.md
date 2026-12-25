# Implementation: Kubernetes Network Isolation

A record of the lab from setup to results, on a Windows laptop. See `README.md` for the summary.

## 1. Install the tools
```
winget install Kubernetes.kind
winget install Kubernetes.kubectl
wsl --install
winget install Docker.DockerDesktop
```
Restart the laptop, open Docker Desktop and wait for **Engine running**.

![Docker engine running](01-docker-running.png)

### Problems faced and fixes
| Error | Cause | Fix |
|---|---|---|
| `kind` is not recognized | PowerShell had not picked up the new PATH | Reloaded PATH (below) |
| `docker` executable not found | Docker Desktop was not installed | Installed WSL and Docker Desktop |

```
$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
```

## 2. Create the cluster
```
kind create cluster --name hybrid-dc-lab
```
![Cluster container running](02-cluster-created.png)

## 3. Create the applications
```
kubectl create ns app-a
kubectl create ns app-b
kubectl -n app-a run db --image=nginx --labels=app=db
kubectl -n app-a expose pod db --port=80
kubectl -n app-b run web --image=nginx --labels=app=web
kubectl -n app-b expose pod web --port=80
kubectl -n app-a run api --image=busybox:1.36 --labels=app=api -- sleep 36000
kubectl -n app-a run other --image=busybox:1.36 --labels=app=other -- sleep 36000
kubectl wait --for=condition=Ready pod --all -A --timeout=180s
kubectl get pods -A
```
The four lab pods (`db`, `api`, `other`, `web`) showed `1/1 Running`.

![Pods running](04-pods-running.png)

## 4. Test before applying rules
```
kubectl -n app-a exec api -- wget -qO- -T 3 http://db
kubectl -n app-a exec api -- wget -qO- -T 3 http://web.app-b
kubectl -n app-a exec other -- wget -qO- -T 3 http://db
```
All three returned the nginx welcome page, so every tested connection was open.

## 5. Apply the network policies
```
kubectl apply -f policy.yaml
kubectl -n app-a get networkpolicy
```
Four policies were created: `default-deny`, `allow-dns`, `api-to-db` and `db-from-api`.

![Network policies](05-network-policies.png)

## 6. Test after applying rules
The same three commands were run again. `api` to `db` worked; the other two timed out.

## 7. Automate the test
A small PowerShell function prints ALLOWED or BLOCKED for each connection.

![Test function](03-test-function.png)

## 8. Before and after
The policies were deleted, tested, applied again and retested.

![Before and after results](results.png)

## Clean up
```
kind delete cluster --name hybrid-dc-lab
```
