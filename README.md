# Secure Hybrid Data Center: Network Isolation Lab

Tests the Kubernetes NetworkPolicy layer of my hybrid data center design (Cisco Virtual Internship Program 2026).

## Problem
By default, Kubernetes lets every pod talk to every other pod. If one pod is compromised, an attacker can use it to reach databases and other applications.

## Objective
Show that NetworkPolicies can limit this movement, so that only the required connection works.

## Setup
Local kind cluster on Docker Desktop. Namespace `app-a` has `db`, `api` and `other`; `app-b` has `web`.

| Pod | Namespace | Role |
|---|---|---|
| db | app-a | Stands in for a database (nginx on port 80) |
| api | app-a | Application allowed to use db |
| other | app-a | Pod that should not reach db |
| web | app-b | A second, separate application |

## Reproduce
Requirements: Docker Desktop, kind and kubectl. To see the "before" results, run the three `wget` tests before applying `policy.yaml`.

```
kind create cluster --name hybrid-dc-lab
kubectl create ns app-a
kubectl create ns app-b
kubectl -n app-a run db --image=nginx --labels=app=db
kubectl -n app-a expose pod db --port=80
kubectl -n app-b run web --image=nginx --labels=app=web
kubectl -n app-b expose pod web --port=80
kubectl -n app-a run api --image=busybox:1.36 --labels=app=api -- sleep 36000
kubectl -n app-a run other --image=busybox:1.36 --labels=app=other -- sleep 36000
kubectl wait --for=condition=Ready pod --all -A --timeout=180s
kubectl apply -f policy.yaml
kubectl -n app-a exec api -- wget -qO- -T 3 http://db
kubectl -n app-a exec api -- wget -qO- -T 3 http://web.app-b
kubectl -n app-a exec other -- wget -qO- -T 3 http://db
```

## Policies (applied to app-a)
- Default deny for ingress and egress
- Allow DNS to kube-system
- Allow only `api` to reach `db` on port 80

**Why each rule exists:** default deny blocks everything first. The DNS rule lets pods still resolve service names. The last two rules open one path: `api` needs permission to send, and `db` needs permission to receive.

## Results
| Test | Before | After |
|---|---|---|
| api to db | Allowed | Allowed |
| api to web (app-b) | Allowed | Blocked |
| other to db | Allowed | Blocked |

A timed-out request means the connection was blocked.

![Results](results.png)

## What I Learned
- NetworkPolicies are additive: after default deny, each allowed path must be stated.
- `api` could not reach `app-b` because the egress rules in `app-a` do not allow it.

## Scope
Only NetworkPolicy isolation was tested. The AWS components are design only, and `app-b` has no policy of its own.
