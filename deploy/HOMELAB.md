# Heat Forecast on homelab k3s

Heat Forecast is a second explicitly published app alongside the portfolio. Argo CD owns the workload. The existing Cloudflare Tunnel sends requests for the Heat Forecast hostname to Traefik, which forwards them to the Heat Forecast ClusterIP Service on port 8000.

## Prepare the release

1. Confirm the GHCR package is private because the image contains the coroner source files. The release workflow runs for app and image changes on `main` and can also be started from **Actions → Publish and promote Heat Forecast → Run workflow** on `main`.
2. The workflow builds the image, signs the digest with GitHub OIDC and Cosign, verifies the exact workflow identity, and writes the verified digest to the homelab overlay on `main`. GitHub must allow the workflow token to push the promotion commit. If branch protection blocks that push, use an approved promotion PR workflow before enabling automatic releases. The verification gate applies to this workflow. Cluster-side signature enforcement requires a separate admission policy.
3. Create the `heat-forecast` namespace on the `homelab-k3s` context. Use the age recipient trusted by the existing Argo CD SOPS plugin to encrypt the two Kubernetes Secrets below. Use `sops --encrypt --age "$HEAT_FORECAST_AGE_RECIPIENT" --encrypted-regex '^(data|stringData)$'` with YAML input and output. Store the resulting `*.sops.yaml` files under `overlays/homelab/secrets/`. Each Secret must explicitly set `metadata.namespace: heat-forecast` because the plugin appends decrypted files after Kustomize renders. Commit only the encrypted files.

   | Name | Type | Required key |
   | --- | --- | --- |
   | `heat-forecast-registry` | `kubernetes.io/dockerconfigjson` | `data[".dockerconfigjson"]` with pull-only GHCR credentials |
   | `heat-forecast-refresh` | `Opaque` | `stringData.REFRESH_TOKEN` generated with `openssl rand -hex 32` |

4. Confirm Argo CD can read the GitHub repo via SSH. Apply `deploy/argocd/heat-forecast.yaml` after the first successful image promotion. Argo CD automatically syncs `heat-forecast-homelab` from `main`. Wait for Synced and Healthy. The first pod generates output from the repository datasets. Verify the cluster has outbound DNS and HTTPS access for Open-Meteo and the map pipeline.

## Verify the origin and cut over DNS

From the lab network, use the real hostname in the Host header when requesting `http://10.77.0.40/health`. Require both HTTP 200 and JSON `status: ok`. Check `/`, `/api/forecast`, `/api/weather`, and `/map` the same way. Verify an unmatched hostname does not serve Heat Forecast. Check the dashboard with older source data to confirm it shows the source date without the stale-day copy.

1. Verify that both `findheatmap.online` and `www.findheatmap.online` route to Heat Forecast when sent directly to Traefik using their respective Host headers.
2. In **Cloudflare → Networking → Tunnels**, open the shared homelab tunnel that serves the portfolio and confirm it is Healthy. The old EC2 tunnel can stay down. The existing k3s connector already has the token for the shared tunnel, and adding a second domain in the same account requires no new token.
3. On the shared tunnel, open **Routes → Add route → Published application**. Create one route with the subdomain blank and domain `findheatmap.online`. Create a second route with subdomain `www` and the same domain. Leave Path blank for both. For each route use `http://traefik.kube-system.svc.cluster.local:80` as the service URL, and set **Additional application settings → HTTP settings → HTTP Host Header** to the matching full hostname.
4. Under **findheatmap.online → DNS → Records**, save the old target and edit both existing CNAMEs. Set `@` and `www` to `<HOMELAB-TUNNEL-UUID>.cfargotunnel.com` with **Proxied** enabled. If saving a route reports a conflicting DNS record, remove only that hostname's legacy record during cutover, save the route, then verify the new proxied CNAME. Cloudflare flattens the apex CNAME automatically.
5. Check `https://findheatmap.online/health` and `https://www.findheatmap.online/health` for `status: ok`. Open both dashboards and confirm the existing portfolio hostname still serves the portfolio. To roll back, revert only the two Heat Forecast routes and DNS records. The former EC2 origin may still be unavailable.

If the **shared homelab tunnel itself** is down, check the existing connector first with `kubectl --context homelab-k3s -n cloudflare rollout status deployment/cloudflared` and inspect its logs for connection or authentication errors. If Cloudflare invalidated the connector token, retrieve or rotate the token for the shared homelab tunnel, update the Secret through the connector's existing deployment process, and restart its pods. Token rotation affects every connector for that tunnel, including the portfolio.

## Refresh and storage

The scheduler runs daily at 06:00 Pacific. Check the completion status in deployment logs and the generated timestamp in `/health`. For a manual refresh, run `kubectl --context homelab-k3s -n heat-forecast port-forward svc/heat-forecast 8000:8000` and send a bearer-authenticated POST to `http://localhost:8000/api/refresh` using the refresh token from your secret store.

For a source update, replace the previously selected file in its dataset family, and merge to `main`. The release workflow publishes and promotes the signed image, and Argo CD syncs the new digest. Trigger a manual refresh to regenerate output immediately. The loader chooses the newest file within each family, so keep one intended file per family in the build. Restart the pod during initial verification and confirm it reuses its forecast outputs. Back up the `heat-forecast-state` PVC, which is tied to its k3s node. Reverting the pinned digest and syncing rolls back the image. Refresh again after a rollback that changes the source files.
