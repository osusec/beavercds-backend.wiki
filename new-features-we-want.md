# new features

## general

- challenge difficulty + visualization
- points (static stuff)
  - also first blood
- flag regex/validation??


## rCDS/backend

- `rCDS test` for running CI stuffs (QC)
  - separate profile?
  - deploy tests & check for flag
    - actually run solve
    - kubernetes health checks?
    - not strictly required tho (not everything is testable)
    - top-level key in `challenge.yaml`
- external dns stuffs
  - subdomain records take precedence over wildcards
- rollback to previous deployment

## rCTF/frontend

- S3 support for file upload (at least for starters)
  - Azure doesn't support, GCP kinda does?
- webhooks for Events™
  - auto twitter posting (with custom formatting)
- rCDS hookup API (please not manually ""admin"" use)
- set up admin user at install time
  - gitlab strat? nothing specified -> generate long one & shove in k8s secret
- ADMIN CONSOLE
  - manually add challenges
  - introspect users/solves
  - CTFtime - auto upload result
  - hard to delete things!
    - unable to delete rCDS chals by design
  - hints/notes for challenges
- also just hints (+ webhook)
