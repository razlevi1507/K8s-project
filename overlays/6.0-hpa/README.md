# Stage 6.0: Horizontal Pod Autoscaler

Extend the [HTTPS layer](../5.1-https/README.md) with
CPU-based autoscaling for the Todo List API.

Add resource requests and limits for the API and web UI containers, then create
a `todolist-api-hpa` HorizontalPodAutoscaler. Configure it with a minimum of 2
replicas, a maximum of 8, and a 50% average CPU-utilization target. Configure
scale-up to allow a 100% increase every 15 seconds and scale-down to allow a
50% decrease every 15 seconds after a 60-second stabilization window.

**Let the HPA own the replica count.** The API Deployment from 4.1 starts with `replicas: 1`.
From this stage on, the HPA decides how many API Pods run: it starts from its minimum and grows on
demand. So this overlay must remove `spec.replicas` from the API Deployment. Leaving the field out
of a patch isn't enough, because Kustomize patches merge and don't delete. If the field stays, every
`kubectl apply -k` resets the API to 1 Pod and the HPA immediately scales it back up, so Pods are
killed and recreated on each apply. Hint: a `patches:` entry with a `target:` (the API Deployment)
and an inline JSON patch, `op: remove`, `path: /spec/replicas`. The Helm chart does the same:
its API Deployment has no `replicas` field.

This stage requires Metrics Server to provide resource metrics. Include the
HTTPS, Gateway API, web UI, API, and data layers so the autoscaled
application can be deployed with:

```bash
kubectl apply -k .
```

## Test the autoscaler

Needs Metrics Server (`minikube addons enable metrics-server`).

**1. Configuration** (about a minute after `kubectl apply -k`):

```bash
kubectl -n todolist get hpa todolist-api-hpa        # MINPODS 2, MAXPODS 8, TARGETS cpu: N%/50% (not <unknown>)
kubectl -n todolist describe hpa todolist-api-hpa   # Conditions: AbleToScale True, ScalingActive True
kubectl -n todolist get deployment todolist-api     # 2/2 while idle
```

If `ScalingActive` is `False`, its reason says why: `missing request for cpu` (no CPU request
on the API container), `failed to get cpu utilization` (Metrics Server missing or not ready
yet), or a target that can't be found (wrong `scaleTargetRef`).

**2. Behavior under load** (about five minutes). [`test-api-load-job.yaml`](test-api-load-job.yaml)
runs 4 Pods with 16 threads each that call `GET /todos` for three minutes. Like the 4.1 test
Jobs, it is not in `kustomization.yaml`; start it with `kubectl create`:

```bash
kubectl -n todolist get hpa todolist-api-hpa -w                 # second terminal: watch REPLICAS
kubectl create -f overlays/6.0-hpa/test-api-load-job.yaml
kubectl -n todolist describe hpa todolist-api-hpa               # Events: New size: ...; cpu ... above target
kubectl -n todolist logs -l app=todolist,tier=test --tail 1     # requests/s each load Pod reached
kubectl delete jobs -n todolist -l app=todolist,tier=test
```

Pass: REPLICAS rises above 2 within about two minutes, and drops back to 2 within about two
minutes after the Job ends (60-second window, then halving every 15 seconds). If it doesn't
scale out, the load is too light for your machine: raise `parallelism` or `THREADS` in the Job.
The final-project script (`scripts/test-final-project.sh`) repeats the configuration check on
your Helm release.

**Question.** The load Job calls the API inside the cluster (`http://todolist-api:8080/todos`), not
through the Gateway. Would the same test work through the Gateway (`/api/v1/todos`)? Which address
would the Job Pods use (can they resolve `todolist.bennyro.local`?), what would the Gateway change
on the way, and would the HPA react the same way? Which other component would carry part of the load?





**Answers**

1. no, the load job can't call the API through the the gateway because of 3 reasons:
   A. the job is described to get a /todos path and not /api/v1/todos that the gateway expects to get.
   B. at stage 5, we defined that the gateway gets only HTTPS requests. therefore, we created our own self-signed TLS certificate 
      that the script doesn't trust, and because of that it can't get inside and get to the API.
   C. Cluster Pods cannot resolve todolist.razlevi1507.local because it is only defined in the host machine's hosts file,
      not in CoreDNS. The Job Pods would need to call the internal Envoy Gateway Service inside the cluster (in the envoy-gateway-system namespace)
	  and pass a Host: todolist.razlevi1507.local header.
	  
2. the job pods can't resolve the URL address mentioned. to get to the gateway they need
   need to use the inner DNS address of the service, and the path they will send in the request 
   is /api/v1/todos.
	  
3. there are 2 main things that the gateway does:
   A. TLS termination - the gateway gets an ecrypted request in HTTPS and
      translate it to a regular request to the API.
   B. path rewrite - the gateway takes the URL and cut it to /todos as we defined 
      at stage 5, that the API can only get requests with /todos URL.
	  
4. No, the HPA would likely react more slowly and scale out to fewer replicas. Because the Gateway adds an extra hop
   and does heavy work (TLS decryption and routing) on a single Pod without its own autoscaling, it can become a CPU bottleneck under heavy load.
   This throttles the request rate reaching the API Pods, keeping their CPU utilization lower than in the direct test.
   
5. The Envoy Gateway Pod (in the envoy-gateway-system namespace) would carry a significant part of the CPU load, as it handles TLS handshakes/decryption,
   HTTP routing, and path rewriting for every incoming request before forwarding traffic to the API.   