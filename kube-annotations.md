On deployment:

```
rctf/challenge
rctf/category
rctf/description:|-
rctf/flag
rctf/points: "{...}"
rctf/files:|-
  https://some.s3.bucket/chal-name/file.py
  https://...
```

Operator will:
- Synthesize challenge url from ingress/svc