## Summary 

### Distros
#### Ubuntu
[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/badge/icon?subject=Minimal)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/badge/icon?subject=docker)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-k8s-containerd-ubuntu-master//badge/icon?subject=k8s-containerd)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-k8s-containerd-ubuntu-master/)


[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/badge/icon?subject=k8s-e2e-crio)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/badge/icon?subject=k8s-e2e-containerd)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/)

[![Build Status](http://jenkins.katacontainers.io/job/metrics/job/clh-master/badge/icon?subject=metrics)](http://jenkins.katacontainers.io/job/metrics/job/clh-master/)



#### Fedora

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/badge/icon?subject=podman)](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/)

## Minimal (K8s,containerd, cli-test) [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/buildTimeTrend)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/buildTimeTrend)

## Docker integration [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/buildTimeTrend)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/buildTimeTrend)

## Kubernetes/Containerd
[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-k8s-containerd-ubuntu-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-k8s-containerd-ubuntu-master/buildTimeTrend)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-containerd/buildTimeTrend)

## Kubernetes `end-to-end` containerd [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/buildTimeTrend)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/buildTimeTrend)

## Kubernetes `end-to-end` crio [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/buildTimeTrend)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/buildTimeTrend)

## Metrics [![Build Status](http://jenkins.katacontainers.io/job/metrics/job/clh-master/badge/icon?subject=metrics)](http://jenkins.katacontainers.io/job/metrics/job/clh-master/)


![metrics](http://jenkins.katacontainers.io/job/metrics/job/clh-master//buildTimeGraph/png)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-metrics-ubuntu-clh-master//buildTimeTrend)

## Podman [![Build Status](jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/badge/icon?subject=Podman)](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-master/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/buildTimeTrend)

## How to trigger jobs 
- `/test-clh` : Run all clh jobs, except full end-to-end k8s 

  - `/test-clh-minimal`: Run quick set of test
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-minimal/
    - http://jenkins.katacontainers.io/job/kata-containers-agent-ubuntu-PR-cloud-hypeprvisor-minimal/
    - http://jenkins.katacontainers.io/job/kata-containers-proxy-ubuntu-PR-cloud-hypeprvisor-minimal/
    - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-minimal/
    - http://jenkins.katacontainers.io/job/kata-containers-shim-ubuntu-PR-cloud-hypeprvisor-minimal/
  - `/test-clh-docker`: Run docker
    - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-1804-PR-cloud-hypeprvisor-docker/
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-1804-PR-cloud-hypeprvisor-docker/
  - `/test-clh-k8s`: Run all K8s jobs
    - `/test-clh-k8s-crio`: Run K8s test for crio (test cases written by kata team)
      - TODO
    - `/test-clh-k8s-containerd` : Run K8s test for containerd (test cases written by kata team)
      - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-containerd/
      - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-containerd/
    - `/test-clh-k8s-e2e` Run small subset of full k8s end-to-end
      - `/test-clh-k8s-e2e-crio`: Run only for crio
        - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-minimal/
        - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-minimal
      - `/test-clh-k8s-e2e-containerd`: Run only for contaienrd 
        - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-minimal/
        - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-minimal/
  - `/test-clh-podman`: Run podman CI
    - http://jenkins.katacontainers.io/job/kata-containers-tests-podman-clh-fedora-31-PR/
    - http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-PR/
  - `/test-clh-metrics`: Run metrics CI
    - http://jenkins.katacontainers.io/job/kata-metrics-runtime-ubuntu-clh-18-04-PR/
    - http://jenkins.katacontainers.io/job/kata-metrics-tests-ubuntu-clh-18-04-PR/
    
### Full K8s end-to-end
Because it takes a lot of time it does not use the `/test` prefix
- `/e2e-clh` : Run full end-to-end
  - `/e2e-clh-crio` : Run full end-to-end for crio + k8s
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-full/
    - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-full/
  - `/e2e-clh-containerd` : Run full end-to-end for containerd + k8s
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-full/
    - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-full/

## Missing testing:
- K8s + crio (WIP @likebreath)
- Vfio test (WIP @cmaf)
- ShimV2
- Rust Agent

### Adding a job 
1. http://jenkins.katacontainers.io/view/all/newJob
1. Enter an item name: `kata-containers-<repo>-<distro>-PR-cloud-hypeprvisor-<use-case>`
1. Optional: You can use `Copy from` and base your in another, then just tweak.
1. Setup trigger comment `configure` -> `Build Triggers` -> `Advanced...` -> `Trigger phrase`
1. If PR change the name how is reported to GitHub `configure` -> `Build Triggers` -> `Trigger setup...` -> `Commit Status Context`
1. Setup env in `config` -> `Build` . Make sure to setup export `CI_JOB="CLOUD-HYPERVISOR-<JOB_TYPE>"`
```
#!/bin/bash

set -e
set -x

curl -OL https://raw.githubusercontent.com/kata-containers/tests/master/.ci/ci_entry_point.sh
export CI_JOB="MY_JOB"
bash -x ci_entry_point.sh "${GIT_URL}"
```
7. Replicate job for all repos :(.
