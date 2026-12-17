## Intentd

Open source for Kubernetes and the software around it. For the operators you write, the apps you run, and the delivery that gets them there. Each project stands on its own; together they cover an **operator**'s life (what it does, how its objects are built, how its schemas change, how it is tested) and what an **app** needs around it: delivery to GitOps, a step run once per release, and an environment to develop and prove it in.

#### Run it

| Project | What it is | Version |
| --- | --- | --- |
| [**waas**](https://github.com/intentd/waas) | Software delivery for GitOps that **lives in Git**. The platform defines what each service delivers and how; its repository only authorises delivery. Plan, build, promote or import images, then record the result in GitOps for Argo CD or Flux to reconcile. | [![waas](https://img.shields.io/github/v/tag/intentd/waas?label=)](https://github.com/intentd/waas/tags) |
| [**Inrun**](https://github.com/intentd/inrun) | Give **any kind** the behaviour of an operator, built-in or yours, without writing a controller: a ConfigMap can own a Deployment, a Secret can own a custom resource, any object can be checked before it is admitted. Declare what should happen, or answer from a service or Go; Inrun owns the informers, queues, retries, status and cleanup. | [![Inrun](https://img.shields.io/github/v/tag/intentd/inrun?label=)](https://github.com/intentd/inrun/tags) |
| [**jig**](https://github.com/intentd/jig) | A Kubernetes environment and the checks that prove it correct, in one file: services written as in Docker Compose, data services from their operators, Helm charts and manifests. Develop in it with `jig up`, or run it, check it and tear it down, with a report every time. | [![jig](https://img.shields.io/github/v/tag/intentd/jig?label=)](https://github.com/intentd/jig/tags) |
| [**once**](https://github.com/intentd/once) | Run it once, however many replicas start: a migration or a seed, run by one replica per release while the others wait. An init container and a Lease; nothing to install. | [![once](https://img.shields.io/github/v/tag/intentd/once?label=)](https://github.com/intentd/once/tags) |
| [**KOME**](https://github.com/intentd/kome) | The Kubernetes Object Migration Engine: Alembic for Kubernetes objects. Move stored custom resources between schemas with up, down and clean, rehearsed first. | [![KOME](https://img.shields.io/github/v/tag/intentd/kome?label=)](https://github.com/intentd/kome/tags) |

#### Build with it

Go libraries.

| Project | What it is | Version |
| --- | --- | --- |
| [**KEL**](https://github.com/intentd/kel) | The Kubernetes Expression Library: functions that know Kubernetes, for Go templates and CEL. Health verdicts, rollouts, conditions, crash loops, and the spec side: probes, resources, images and selectors. | [![KEL](https://img.shields.io/github/v/tag/intentd/kel?label=)](https://github.com/intentd/kel/tags) |
| [**kubewright**](https://github.com/intentd/kubewright) | The child-resource code every operator writes, written once: idempotent verbs to build, apply and owner-safely delete, with presets for the settings every team repeats. | [![kubewright](https://img.shields.io/github/v/tag/intentd/kubewright?label=)](https://github.com/intentd/kubewright/tags) |
| [**tools**](https://github.com/intentd/tools) | The shared building blocks: Kubernetes client and fake, conditions, the resolver for templates and CEL, assertions, cluster helpers. | pinned by commit |

### How they fit

Inrun builds on the others: its templates speak KEL, its children are written with kubewright, its migrations run through KOME, and its end-to-end tests run through jig. None of them depends on Inrun, so each can be used without it.

waas sits alongside them: it handles delivery to GitOps, while Argo CD or Flux reconciles the cluster. It doesn't depend on the operator tooling, and the operator tooling doesn't depend on it.

None installs a CRD of its own. Inrun, KOME and jig each work from a file you keep in your repository: a Blueprint, a `kome.yaml`, a `jig.yaml`. KOME's record lives as annotations on your own objects, and KEL, kubewright and tools are Go libraries. `once` needs even less: a small Role in your app's namespace, and its claims are ordinary Leases. Stop using any of them and there is nothing of theirs left in the cluster to migrate away from.

`jig` proves the others in a real cluster: Inrun's end-to-end tests and once's examples run through it.

All are written in Go.

### Who

Built by [Alex](https://github.com/ialexeze). Issues and pull requests are welcome on each project.