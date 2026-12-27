# Subterra proxy outposts

Authentik stores provider assignments and outpost settings in PostgreSQL.
Flux manages each app's HTTPRoute and Envoy SecurityPolicy. Keep external
authorization enabled on the app route. The separate callback route handles
`/outpost.goauthentik.io` without invoking authorization again.

| Outpost | Providers | Service in infra | Gateway |
| --- | --- | --- | --- |
| internal | paperless | ak-outpost-internal | envoy-internal |
| authentik Embedded Outpost | Mailu, Materialious, echo-server | ak-outpost-authentik-embedded-outpost | envoy-external |

## Restoring the configuration

Use the existing Kubernetes integration for both proxy outposts. Set the
Authentik host to `https://authentik.glants.xyz` with TLS verification.
The shared settings below prevent the generated callback routes from
competing with app routes for DNS ownership.

```yaml
kubernetes_namespace: infra
kubernetes_service_type: ClusterIP
kubernetes_httproute_annotations:
  external-dns.alpha.kubernetes.io/controller: none
```

For the managed internal outpost use these additional settings.

```yaml
kubernetes_disabled_components: [ingress]
kubernetes_httproute_parent_refs:
  - name: envoy-internal
    namespace: networking
    sectionName: https
```

For the embedded outpost use these additional settings.

```yaml
kubernetes_disabled_components: [deployment, secret, ingress]
kubernetes_httproute_parent_refs:
  - name: envoy-external
    namespace: networking
    sectionName: https
```

The dedicated Materialious listener accepts only routes from the media
namespace. Keep its explicit callback in `../../media/materialious/app/auth.yaml`
and its HTTPRoute ReferenceGrant. The other callbacks use Authentik-managed
HTTPRoutes in infra.

After changing a provider, verify both the gateway assignment and the
callback. Each application's `/outpost.goauthentik.io/ping` should return
204 on its designated gateway. Paperless should return 404 on external Envoy.
