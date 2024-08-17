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

## Disable object page

In `manifest.json` file, delete the section `pages`.
```yaml
"pages": {
      "ListReport|zsac_i_po_header": {
        "entitySet": "zsac_i_po_header",
        "component": {
          "name": "sap.suite.ui.generic.template.ListReport",
          "list": true,
          "settings": {
            "condensedTableLayout": true,
            "smartVariantManagement": true,
            "enableTableFilterInPageVariant": true,
            "filterSettings": {
              "dateSettings": {
                "useDateRange": true
              }
            }
          }
        },
        "pages": { }
          }
        }
      }
    }
```