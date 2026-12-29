
## [wik-webservice-v0.8.0](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.7...wik-webservice-v0.8.0) - 2026-12-29

### Chores

* **wik-webservice:** release v0.7.7 [skip ci]

### Features

* **wik-webservice:** support existing secrets


## [wik-webservice-v0.7.7](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.6...wik-webservice-v0.7.7) - 2026-07-07

### Bug Fixes

* **wik-webservice:** omit replicas in deployment if HPA is enabled

### Chores

* **wik-webservice:** release v0.7.6 [skip ci]


## [wik-webservice-v0.7.6](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.5...wik-webservice-v0.7.6) - 2026-06-08

### Bug Fixes

* **wik-webservice:** add option securityDefaults

### Chores

* **wik-webservice:** release v0.7.5 [skip ci]


## [wik-webservice-v0.7.5](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.4...wik-webservice-v0.7.5) - 2026-05-29

### Bug Fixes

* **wik-webservice:** does not check httproute.tls condition when httproute.enabled is false

### Chores

* **wik-webservice:** release v0.7.4 [skip ci]


## [wik-webservice-v0.7.4](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.3...wik-webservice-v0.7.4) - 2026-05-29

### Bug Fixes

* **wik-webservice:** add opt-in option webservice.httproute.addGatewayParentRef

### Chores

* **wik-webservice:** release v0.7.3 [skip ci]

### Documentation

* auto-generate chart documentation


## [wik-webservice-v0.7.3](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.2...wik-webservice-v0.7.3) - 2026-05-29

### Bug Fixes

* **wik-webservice:** Listener instead of ListenerSet

### Chores

* **wik-webservice:** release v0.7.2 [skip ci]


## [wik-webservice-v0.7.2](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.1...wik-webservice-v0.7.2) - 2026-05-29

### Bug Fixes

* **wik-webservice:** typo that unit test didn't cactch..

### Chores

* **wik-webservice:** release v0.7.1 [skip ci]


## [wik-webservice-v0.7.1](https://github.com/wikodit/charts/compare/wik-webservice-v0.7.0...wik-webservice-v0.7.1) - 2026-05-29

### Bug Fixes

* **wik-webservice:** parentRefs for route order

### Chores

* **wik-webservice:** release v0.7.0 [skip ci]


## [wik-webservice-v0.7.0](https://github.com/wikodit/charts/compare/wik-webservice-v0.6.1...wik-webservice-v0.7.0) - 2026-05-29

### Chores

* **wik-webservice:** release v0.6.1 [skip ci]

### Documentation

* auto-generate chart documentation

### Features

* **wik-webservice:** improve support for ListenerSet


## [wik-webservice-v0.6.1](https://github.com/wikodit/charts/compare/wik-webservice-v0.6.0...wik-webservice-v0.6.1) - 2026-05-28

### Bug Fixes

* **wik-webservice:** for httproute, reuse same default tls name as ingress one

### Chores

* **wik-webservice:** release v0.6.0 [skip ci]

### Documentation

* auto-generate chart documentation


## [wik-webservice-v0.6.0](https://github.com/wikodit/charts/compare/wik-webservice-v0.5.0...wik-webservice-v0.6.0) - 2026-05-26

### Bug Fixes

* wrong templates dynamic values on NOTES.txt

### Chores

* **wik-webservice:** release v0.5.0 [skip ci]

### Documentation

* auto-generate chart documentation

### Features

* **wik-webservice:** compatibility with Gateway API


## [wik-webservice-v0.5.0](https://github.com/wikodit/charts/compare/wik-webservice-v0.4.0...wik-webservice-v0.5.0) - 2026-01-06

### Bug Fixes

* use preferred affinity instead of required for CI testing
* correct probe ports in full-values.yaml for nginx-unprivileged
* add /tmp emptyDir volume for nginx CI testing
* use configurable port in ingress and update CI values
* use nginx-unprivileged image for CI testing
* correct storage configuration in volumes
* remove deprecated requirements.yaml file
* change ServiceAccount defaults for better security
* rename image pull secret from -docker to -registry

### CI/CD

* fix release action
* fix tests

### Code Refactoring

* rename docker-secret to registry-secret

### Documentation

* auto-generate chart documentation
* add image security best practices
* document security and resource defaults
* auto-generate chart documentation
* **wik-webservice:** improve NOTES.txt with dynamic feature sections

### Features

* add explicit host protection settings
* add Pod Security Standards support
* add runtimeClassName support
* add ephemeral storage limits by default
* add enableServiceLinks configuration
* add seccompProfile RuntimeDefault by default
* add startupProbe support
* add HorizontalPodAutoscaler support
* add ServiceMonitor support for Prometheus
* add TopologySpreadConstraints support
* add NetworkPolicy support
* add PodDisruptionBudget support
* add ServiceAccount configuration
* add default resource requests and limits
* add secure PodSecurityContext defaults
* add secure containerSecurityContext defaults
* add release badges to chart README templates


## wik-webservice-v0.4.0 - 2025-12-31

### Bug Fixes

* resolve Helm chart linting errors
* **wik-webservice:** v0.3.0
* **wik-webservice:** v0.2.1

### CI/CD

* linting & testing

### Documentation

* auto-generate chart documentation

### Features

* standardize all charts to v2 and add documentation templates
* **wik-webservice:** v0.4.0
* **wik-webservice:** v0.3.2
* **wik-webservice:** v0.3.1
* **wik-webservice:** v0.2.2
* **wik-webservice:** v0.2.0
* **wik-webservice:** v0.1.0
* **wik-webservice:** v0.0.5

