# rcds cli design

## `rcds build`

builds images for all challenges. optional push? intended for use in MR ci to make sure challenges build.

## `rcds deploy`

deploys challenges to cluster. optional --build. renders templates for challenge k8s resources, updates ingress, updates dns(? manage in-cluster?)

## `rcds validate`

checks and validates settings in all all config files (cds.yaml, challenge.yamls).
