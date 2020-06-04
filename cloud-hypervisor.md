## Summary 

### How to trigger jobs 
- `/test-clh` : Run all clh jobs, except k8s `.*(\n|^|\s)/(re)?test(-clh)?(\n|$|\s)+.*`
- `/test-clh-minimal`: Run quick set of test `*(\n|^|\s)/(re)?test(-clh(-minimal)?)?(\n|$|\s)+.*`
  - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-minimal/
  - http://jenkins.katacontainers.io/job/kata-containers-agent-ubuntu-PR-cloud-hypeprvisor-minimal/
  - http://jenkins.katacontainers.io/job/kata-containers-proxy-ubuntu-PR-cloud-hypeprvisor-minimal/
  - http://jenkins.katacontainers.io/job/kata-containers-runtime-ubuntu-PR-cloud-hypeprvisor-minimal/
  - http://jenkins.katacontainers.io/job/kata-containers-shim-ubuntu-PR-cloud-hypeprvisor-minimal/
- `/test-clh-docker`: Run docker `.*(\n|^|\s)/(re)?test(-clh(-docker)?)?(\n|$|\s)+.*`
  - a
- `/test-clh-k8s`: Run all K8s jobs
  - a
- `/test-clh-crio`: Run K8s test for crio
  - a
- `/test-clh-containerd` : Run K8s test for containerd
  - a
- `/e2e-clh` : Run full end-to-end `.*(\n|^|\s)/(re)?e2e(\n|$|\s)+.*`
  - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-full/
    - `.*(\n|^|\s)/(re)?e2e(-crio(-clh)?)?(\n|$|\s)+.*`

1. Add job
1. Setup trigger comment configure -> Build Triggers -> Advanced... -> Trigger phrase
1. If PR change the name how is reported to github configure -> Build Triggers -> Trigger setup... -> `Commit Status Context`

### Distros
#### Ubuntu
[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/badge/icon?subject=Minimal)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/badge/icon?subject=docker)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/badge/icon?subject=k8s-e2e-crio)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/badge/icon?subject=k8s-e2e-containerd)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/)

## Minimal (K8s,containerd, cli-test) [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-minimal-ubuntu-master/buildTimeTrend)

## Docker integration [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-clh-docker-ubuntu-master/buildTimeTrend)

## Kubernetes `end-to-end` containerd [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-containerd/buildTimeTrend)

## Kubernetes `end-to-end` crio [![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/badge/icon)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-tests-cloud-hypervisor-k8s-e2e-crio/buildTimeTrend)

#### Fedora
## Podman [![Build Status](jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/badge/icon?subject=Podman)](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/)

[![Build Status](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/buildTimeGraph/png)](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/)

- [Build time and success stats](http://jenkins.katacontainers.io/job/kata-containers-runtime-podman-clh-fedora-31-master/buildTimeTrend)

## Missing testing:
- K8s + crio (WIP @likebreath)
- Vfio test (WIP @cmaf)
- ShimV2
- Rust Agent
