# rcds cli design

## `rcds build`

builds images for all challenges. optional push? intended for use in MR ci to make sure challenges build.

## `rcds deploy`

deploys challenges to cluster. optional --build. renders templates for challenge k8s resources, updates ingress, updates dns(? manage in-cluster?)

## `rcds validate`

checks and validates settings in all all config files (cds.yaml, challenge.yamls).

# `challenge.yaml` fields

Having a single e.g. database container for multiple "frontend" containers is not easy in a single pod, so maybe allow for splitting across single pods?
- Automatically create services for all pods? We do anyways for TCP traffic

```yaml
name: string
author: person
description: also string

flag:
  file:
  text:
  regex:
  verifier: # program to verify flag validity (not shell scripts cause security, Haskell/OCaml? :P)

provide:
  - file1
  - file2

# each individual pod is gonna allow only 1 container for now
pods:
  - name:
    build: # in the style of docker-compose
    public: # required
    replicas:
    ports: # only 1 for now, links to a service?
    env: # as with docker-compose
```

