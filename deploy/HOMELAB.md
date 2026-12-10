# Heat Forecast on homelab k3s

Heat Forecast is a second explicitly published app alongside the portfolio. Argo CD owns the workload. The existing Cloudflare Tunnel sends requests for the Heat Forecast hostname to Traefik, which forwards them to the Heat Forecast ClusterIP Service on port 8000.

## Prepare the release

1. Run the **Publish Heat Forecast image** workflow for the release commit. Confirm the GHCR package is private because the image contains the coroner source files. Copy the published digest from the workflow summary into `overlays/homelab/kustomization.yaml`.
2. Replace `heat-forecast.example.invalid` in the ingress with the exact existing public hostname. Commit the digest and hostname to `main`.
3. Create the `heat-forecast` namespace on the `homelab-k3s` context. Use the age recipient trusted by the existing Argo CD SOPS plugin to encrypt the two Kubernetes Secrets below. Use `sops --encrypt --age "$HEAT_FORECAST_AGE_RECIPIENT" --encrypted-regex '^(data|stringData)$'` with YAML input and output. Store the resulting `*.sops.yaml` files under `overlays/homelab/secrets/`. Each Secret must explicitly set `metadata.namespace: heat-forecast` because the plugin appends decrypted files after Kustomize renders. Commit only the encrypted files.

   | Name | Type | Required key |
   | --- | --- | --- |
   | `heat-forecast-registry` | `kubernetes.io/dockerconfigjson` | `data[".dockerconfigjson"]` with pull-only GHCR credentials |
   | `heat-forecast-refresh` | `Opaque` | `stringData.REFRESH_TOKEN` generated with `openssl rand -hex 32` |

4. Confirm Argo CD can read the GitHub repo via SSH. Apply `deploy/argocd/heat-forecast.yaml` and sync `heat-forecast-homelab` in Argo CD. Wait for Synced and Healthy. The first pod generates output from the repository datasets. Verify the cluster has outbound DNS and HTTPS access for Open-Meteo and the map pipeline.

## Verify the origin and cut over DNS

From the lab network, use the real hostname in the Host header when requesting `http://10.77.0.40/health`. Require both HTTP 200 and JSON `status: ok`. Check `/`, `/api/forecast`, `/api/weather`, and `/map` the same way. Verify an unmatched hostname does not serve Heat Forecast. Check the dashboard with older source data to confirm it shows the source date without the stale-day copy.

Save the current Heat Forecast DNS record and any previous tunnel routing. In the Cloudflare account that owns both zones, add the exact Heat Forecast hostname to the existing homelab tunnel as a published application. Set the service URL to `http://traefik.kube-system.svc.cluster.local:80` and the HTTP Host Header to the exact Heat Forecast hostname. Set that hostname's proxied CNAME to the shared tunnel's `<UUID>.cfargotunnel.com`, replacing a conflicting legacy record for the same name as needed. Check the Heat Forecast and portfolio URLs independently over public HTTPS. To roll back, revert only the Heat Forecast route and DNS record. The former EC2 origin may still be unavailable.

## Refresh and storage

The scheduler runs daily at 06:00 Pacific. Check the completion status in deployment logs and the generated timestamp in `/health`. For a manual refresh, run `kubectl --context homelab-k3s -n heat-forecast port-forward svc/heat-forecast 8000:8000` and send a bearer-authenticated POST to `http://localhost:8000/api/refresh` using the refresh token from your secret store.

For a source update, replace the previously selected file in its dataset family, commit, publish a new image, and sync the new digest through Argo CD. Trigger a manual refresh to regenerate output immediately. The loader chooses the newest file within each family, so keep one intended file per family in the build. Restart the pod during initial verification and confirm it reuses its forecast outputs. Back up the `heat-forecast-state` PVC, which is tied to its k3s node. Reverting the pinned digest and syncing rolls back the image. Refresh again after a rollback that changes the source files.
