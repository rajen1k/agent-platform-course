
###### The initial home lab setup went smoothly, though a few minor issues appeared regarding the resource allocation of the local VM running the platform and Langfuse migrations during startup.

---
### Lab 1.0 -tools
`
```
--- needed by the Production install ---
docker      ok   Docker version 29.10.1, build c48360f
kind        ok   kind v0.33.0 go1.26.7 linux/amd64
kubectl     ok   Client Version: v1.37.4
git         ok   git version 2.53.0
jq          ok   jq-1.8.1
curl        ok   curl 8.18.0 (x86_64-pc-linux-gnu) libcurl/8.18.0 OpenSSL/3.5.5 zlib/1.3.1 brotli/1.2.0 zstd/1.5.7 libidn2/2.3.8 libpsl/0.21.2 libssh2/1.11.1 nghttp2/1.68.0 librtmp/2.3 mit-krb5/1.22.1 OpenLDAP/2.6.10
--- needed for the labs ---
go          ok   go version go1.27.5 linux/amd64
kubectl-ate ok   /home/rajen/.local/bin/kubectl-ate
kagent      ok   {"build_date":"2026-11-12","git_commit":"558e3d7","kagent_version":"1.0.1"}
--- optional ---
task        absent (optional)
helm        ok   v4.3.3+gcd79a89
target: kind v0.33.0 | kubectl v1.37.x | go >= 1.27.5 | kubectl-ate v1.0.1 | kagent v1.0.1 | task v3.54.0
port     8080 on 127.0.0.1 is in use (fine if your Platform cluster is already running)

```

### L1.1-kind-cluster

![screenshot](images/Day1-Argo.png)

### L1.2-kagent-install

```
--- namespaces ---
NAME         STATUS   AGE
kagent       Active   27h
ate-system   Active   27h
--- pods kagent ---
NAME                                   READY   STATUS      RESTARTS      AGE
kagent-controller-597b987dc8-hbjgd     1/1     Running     0             26h
kagent-default-7965d96fb5-q6qc6        1/1     Running     0             26h
kagent-oauth2-proxy-5bd989f6fb-fjmwx   1/1     Running     0             26h
kagent-pg-1                            1/1     Running     1 (27h ago)   27h
kagent-pg-setup-xgwl7                  0/1     Completed   0             27h
kagent-tools-5b7c6fbcc5-drnfg          1/1     Running     0             26h
kagent-ui-5999c9c797-slxk8             1/1     Running     0             26h
--- pods ate-system ---
NAME                                       READY   STATUS      RESTARTS      AGE
ate-api-server-6f4f64fb98-gvn7t            2/2     Running     2 (27h ago)   27h
ate-api-server-6f4f64fb98-ngmpm            2/2     Running     0             27h
ate-controller-88d8cf4b9-6zljf             1/1     Running     0             27h
ate-idp-server-9fc74464c-cnp77             1/1     Running     1 (27h ago)   27h
ate-idp-server-9fc74464c-n7qmk             1/1     Running     1 (27h ago)   27h
atelet-cp5vk                               2/2     Running     2 (27h ago)   27h
atenet-egress-7f9686cdd6-6jxbq             1/1     Running     0             27h
atenet-router-556c5ff957-pkqqs             1/1     Running     0             27h
k8s-credential-provider-866b5f6bb6-h5php   1/1     Running     1 (27h ago)   27h
rustfs-545745bdf6-9r5bj                    1/1     Running     0             27h
rustfs-bucket-init-qnp2z                   0/1     Completed   1 (27h ago)   27h
substrate-bootstrap-rgzbg                  0/1     Completed   0             27h
substrate-pg-1                             1/1     Running     1 (27h ago)   27h
substrate-pg-setup-vn8jh                   0/1     Completed   0             27h
--- CRDs api.kagent.dev ---
agents.api.kagent.dev                          Namespaced   v1alpha3(storage)           2026-12-10T16:47:09Z
agenttemplates.api.kagent.dev                  Namespaced   v1alpha3(storage)           2026-12-10T16:47:09Z
egresspolicies.api.kagent.dev                  Namespaced   v1alpha3(storage)           2026-12-10T16:47:11Z
harnesses.api.kagent.dev                       Namespaced   v1alpha3(storage)           2026-12-10T16:47:09Z
modelconfigs.api.kagent.dev                    Namespaced   v1alpha3(storage)           2026-12-10T16:47:09Z
modelproviderconfigs.api.kagent.dev            Namespaced   v1alpha3(storage)           2026-12-10T16:47:09Z
remotemcpservers.api.kagent.dev                Namespaced   v1alpha3(storage)           2026-12-10T16:47:10Z
sandboxtemplates.api.kagent.dev                Namespaced   v1alpha3(storage)           2026-12-10T16:47:10Z
--- WorkerPool ---
NAMESPACE   NAME             DESIRED   REPLICAS   READY   SANDBOXCONFIG    RESOLVED   AGE
kagent      kagent-default   1         1          1       gvisor-default   True       26h
--- Harnesses ---
NAME             AGE
claude-default   26h
codex-default    26h
kagent-default   26h
--- ModelConfig ---
NAME                   PROVIDER   MODEL
default-model-config   OpenAI     gpt-5.4-mini
gateway-openai         OpenAI     gpt-4.1-mini
--- default-model-config ---
gpt-5.4-mini  chatCompletions
```

### L1.3-agentgateway

```
NAME                                                   CLASS          ADDRESS   PROGRAMMED   AGE
gateway.gateway.networking.k8s.io/agentgateway-proxy   agentgateway             True         26h
gateway.gateway.networking.k8s.io/platform-ingress     agentgateway             True         26h

NAME                                                               HOSTNAMES                    AGE
httproute.gateway.networking.k8s.io/agentgateway-ui-oauth2-proxy   ["agentgateway.localhost"]   26h
httproute.gateway.networking.k8s.io/model                                                       26h

NAME                                       ACCEPTED   AGE
agentgatewaybackend.agentgateway.dev/llm   True       26h
```


### L1.4-hello-agent

![screenshot](images/Day1Langfuse.png)

### L1.5-suspend-resume

![screenshot](images/Day1Agent1.png)



### What would you store in the DurableDir and what would you keep in memory?

DurableDir store :
-  Uploaded and downloaded files
-  Context files and logs

Memory: 
 -  Caches and buffers
 -  Network connections
 -  Metadata restored from PostgreSQL (ex. configurations)
 
