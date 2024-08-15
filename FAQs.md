# Frequently Asked Questions

## Received `Error: unable to get local issuer certificate` when do `npm run start`

In `ui5.yaml` file set `ignoreCertError` to `true`.
```yaml
server:
  customMiddleware:
    - name: fiori-tools-proxy
      configuration:
        ignoreCertError: true # If set to true, certificate errors will be ignored. E.g. self-signed certificates will be accepted
```