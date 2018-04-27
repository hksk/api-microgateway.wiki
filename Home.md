Run:
api-microgateway -config_dir=/opt/api-microgateway/conf.d/

Config Example:
main.yml

```yaml
---
port: 80
bind: 0.0.0.0
```

conf.d/example.yml

```yml
--- 
endpoints: 
  - 
    endpoint: "POST:/login"
    backend: 
      - "POST:/user/validate_user:no"
      - "POST:/session/update_expiration"
  - 
    endpoint: "GET:/logout"
    backend: 
      - "GET:/session/check"
      - "GET:/session/destroy"
    host: example.net
host: localhost
```

**endpoint** : 

gateway URI

_format_: METHOD:URI

***
**backend**  : 

array of concatenated request, if one fail, the process stops and return the status

_format_: METHOD:URI:RESPONSE_NEED_PASS_TO_NEXT_REQUEST? (default yes)

***
**host**

just the server where the request go