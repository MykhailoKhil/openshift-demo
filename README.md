# openshift-demo

Everything from the OpenShift learning steps, written as code.

| Path | What it creates |
| --- | --- |
| `k8s/web.yaml` | Apache httpd, its page from a ConfigMap, HTTPS route |
| `k8s/postgresql.yaml` | PostgreSQL with a 1 GiB persistent volume |
| `k8s/hello-node.yaml` | Node.js CRUD app: S2I build, deployment with probes and limits, HTTPS route, autoscaler |
| `k8s/kustomization.yaml` | Lists the files above so `oc apply -k k8s` applies them all |
| `secrets.sh` | Creates the database Secret (kept out of Git) |
| `pipeline/pipeline.yaml` | Tekton pipeline: clone, apply manifests, build, roll out |
| `pipeline/pipelinerun.yaml` | Starts one run of the pipeline |

## First-time setup

```bash
oc login ...                        # copy the login command from the web console
./secrets.sh                        # once per project
oc apply -k k8s                     # the whole environment from Git
oc start-build hello-node --follow  # first build of the app
oc rollout restart deployment/hello-node  # pods made before the first build cannot find the image
```

## Run the pipeline

```bash
oc apply -f pipeline/pipeline.yaml
oc create -f pipeline/pipelinerun.yaml   # edit git-url first
oc get pipelinerun -w
```

Watch it under Pipelines in the web console. The repo must be public, because the pipeline clones it without credentials.

## Changing things

Edit a YAML file, commit, push, start a new PipelineRun. Git is the source of truth: a change made by hand with `oc` is overwritten on the next run.

## OpenShift Local: operators and GitOps

Installing operators needs cluster-admin, so this part runs on OpenShift Local, not the Developer Sandbox.

| Path | What it does |
| --- | --- |
| `operators/01-openshift-pipelines.yaml` | Installs OpenShift Pipelines (Tekton) |
| `operators/02-openshift-gitops.yaml` | Installs OpenShift GitOps (Argo CD) |
| `operators/03-grafana-operator.yaml` | Installs the Grafana operator for one namespace |
| `operators/04-grafana-instance.yaml` | A Grafana instance and a dashboard, as custom resources |
| `overlays/local/` | The `k8s/` manifests adapted to the project `openshift-demo` |
| `gitops/` | The target project and the Argo CD Application |

```bash
crc config set memory 16384        # the operators need more than the default RAM
crc start
eval $(crc oc-env) && oc login -u kubeadmin https://api.crc.testing:6443   # password: crc console --credentials

# Operators
oc apply -f operators/01-openshift-pipelines.yaml -f operators/02-openshift-gitops.yaml -f operators/03-grafana-operator.yaml
oc get csv -A -w                    # wait until all three show PHASE Succeeded
oc apply -f operators/04-grafana-instance.yaml
oc get route -n grafana-demo        # open it, log in as admin / change-me

# GitOps
oc apply -f gitops/namespace.yaml
oc project openshift-demo && bash secrets.sh
oc apply -f gitops/application.yaml # Argo CD now deploys overlays/local from Git
oc start-build hello-node --follow  # Argo CD creates the BuildConfig but never starts a build
oc rollout restart deployment/hello-node
oc get route openshift-gitops-server -n openshift-gitops   # Argo CD UI, log in with OpenShift
```

If the Grafana subscription never installs, check that the community catalog is enabled: `oc get catalogsource -n openshift-marketplace`.
