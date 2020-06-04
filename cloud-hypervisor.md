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
    - `/test-clh-k8s-crio`: Run K8s test for crio (test cases written by kata team)
      - TODO
    - `/test-clh-k8s-containerd` : Run K8s test for containerd (test cases written by kata team)
      - TODO
    - `/test-clh-k8e-e2e` Run small subset of full k8s end-to-end`.*(\n|^|\s)/(re)?test(-clh(-k8s(-e2e)?)?)?(\n|$|\s)+.*`
      - `/test-clh-k8e-e2e-crio`: Run only for crio
        - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-minimal/
      - `/test-clh-k8e-e2e-containerd`: Run only for contaienrd 
        - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-minimal/

    
### K8s end-to-end
Because it takes a lot of time it does not use the `/test` prefix
- `/e2e-clh` : Run full end-to-end `.*(\n|^|\s)/(re)?e2e(\n|$|\s)+.*`
  - `/e2e-clh-crio` : Run full end-to-end for crio + k8s  `.*(\n|^|\s)/(re)?e2e(-clh(-crio)?)?(\n|$|\s)+.*`
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-crio-full/
  - `/e2e-clh-containerd` : Run full end-to-end for crio + k8s  `.*(\n|^|\s)/(re)?e2e(-clh(-containerd)?)?(\n|$|\s)+.*`
    - http://jenkins.katacontainers.io/job/kata-containers-tests-ubuntu-PR-cloud-hypeprvisor-k8s-e2e-containerd-full/

### Adding a job 
1. http://jenkins.katacontainers.io/view/all/newJob
1. Enter an item name: `kata-containers-<repo>-<distro>-PR-cloud-hypeprvisor-<use-case>`
1. Optional: You can use `Copy from` and base your in another, then just tweak.
1. Setup trigger comment `configure` -> `Build Triggers` -> `Advanced...` -> `Trigger phrase`
1. If PR change the name how is reported to GitHub `configure` -> `Build Triggers` -> `Trigger setup...` -> `Commit Status Context`
1. Setup env in `config` -> `Build` . Make sure to setup export `CI_JOB="CLOUD-HYPERVISOR-<JOB_TYPE>"`
1. Replicate job for all repos :(.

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
