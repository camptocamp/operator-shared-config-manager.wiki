Currently, we put secrets from sops in the `SharedConfigSource` objects, but we want to remove sops!

Here we will inspect the possible solutions.

## Current situation (simplified version)

In the project:
```yaml
apiVersion: camptocamp.com/v3
kind: SharedConfigSourceInt
spec:
  name: zen-carson-2-9
  content:
    template_engines:
      - data:
          ACCESS_KEY: <secret>
```
=> in mutualized
```yaml
apiVersion: v1
kind: ConfigMap
data:
  config.yaml: |
    sources:
      zen-carson-2-9:
        template_engines:
          - data:
              ACCESS_KEY: <secret>
```

## Project secret

Create a secret in the project namespace, the operator will read it to be able to create the destination config map.

❌ Consequence: The operator can read all the secrets of the platform, the RBAC don't allow limiting that:
https://github.com/kubernetes/kubernetes/issues/56582.

## Direct access to key vaults

Make the possibility to the operator to read the secret from the project key vaults.

❌ The operator will be able to access to all the key vaults!

## Create external secret

Put the secrets in the mutualized key vault and update to operator to create an external secret with a template.

✅ The operator didn't see any secret.

❌ All the secrets will be in the mutualized key vault.

TODO:

 - [ ] Create the template (can be a little complex)
 - [ ] Use a secret instead of a ConfigMap


### Concretely

In the project (gmf-demo-int) (use Python templating, d'ont allows to have `{{` for security reason):
```yaml
apiVersion: camptocamp.com/v3
kind: SharedConfigSourceInt
spec:
  name: zen-carson-2-9
  content:
    template_engines:
      - data:
          ACCESS_KEY: {access_key}
  external_secret:
    access_key: <name postfix in keyvault>  
```
=> in mutualized
```yaml
apiVersion: v1
kind: ExternalSecret
spec:
  data:
    - remoteRef:
        key: shared_config_gmf_demo_int_<name postfix in keyvault>
      secretKey: gmf_demo_int_access_key
  secretStoreRef: 
    kind: SecretStore
    name: gmf-mutualizeint
  target:
    name: <a name>
    template:
      data:
        config.yaml: |
          sources:
            zen-carson-2-9:
              template_engines:
                - data:
                    ACCESS_KEY: {{ .gmf_demo_int_access_key }}
```

## Reflector

Using [Reflector](https://ramzichbl.github.io/kubernetes-reflector/) to copy secrets between namespaces.

❌ Consequence: reflector can read all the secrets of the platform.
