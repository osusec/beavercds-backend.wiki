On deployment:

```yaml
rcds/challenge:
rcds/category:
rcds/description: |-
rcds/flag: 
rcds/points: "{...}"
rcds/files: |-
  https://some.s3.bucket/chal-name/file.py
  https://...
```

Operator will:
- Synthesize challenge url from ingress/svc