# Subterra Cilium bootstrap

Use this manifest only when bringing up a new cluster. The live cluster uses
the parent HelmRelease. Keep the two chart versions aligned.

The bootstrap chart starts networking with Hubble disabled. Once Flux takes
over, Helm enables Hubble and generates or reuses the cluster's TLS Secrets.
Never commit a render containing a CA key or a TLS private key.

To regenerate from this directory, run the following in Bash.

```bash
set -eo pipefail
out=$(mktemp)
trap 'rm -f "$out"' EXIT
kustomize build --enable-helm --load-restrictor=LoadRestrictionsNone . > "$out"
if grep -Eq '^kind: Secret$|^  (tls|ca)\.key:' "$out"; then
  echo 'Unexpected credentials in bootstrap render' >&2
  exit 1
fi
cp "$out" manifest.yaml
```
