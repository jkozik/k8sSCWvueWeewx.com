# k8sSCWvueWeewx.com
WeeWX-based version of sancapweather.com (Saratoga templates fed by WeeWX instead of Cumulus).
Evolution of k8sSCWvue.com (deployment `scwvuecom`, left untouched). Ported from the Docker
prototype at http://192.168.100.128:8087.

- Image: jkozik/scwvueweewx.com:v1.1 (PHP 8.4.28, already patched for PHP2Shell, so no CVE ConfigMap)
- Deployment/Service: scwvueweewx (2 replicas, anti-affinity, NodePort port 80, readiness /wxstatus.php)
- HTTPRoute: scwvueweewx-route -> new.sancapweather.com via weather-gateway (envoy-gateway-system, NodePort 30458)
- PV/PVC: scwvueweewx-persistent-storage (ReadOnlyMany, mounted readOnly at /var/www/html/mount)
  NFS 192.168.100.153:/home/nfs/weather-stations/sancapvueweewx/public_html
  (written by the ftp-sancapvueweewx deployment in the ftp-weather project)

## Deploy
```bash
kubectl apply -f scwvueweewx-pv.yml -f scwvueweewx-pvc.yml
kubectl get pv,pvc -l app=scwvueweewx          # wait for Bound
kubectl apply -f scwvueweewx-svc.yml -f scwvueweewx-deploy.yml
kubectl rollout status deploy/scwvueweewx
kubectl apply -f scwvueweewx-httproute.yaml
```

## Verify
```bash
kubectl get deploy,svc,pod,httproute,pv,pvc -l app=scwvueweewx
kubectl exec deploy/scwvueweewx -- ls /var/www/html/mount      # clientraw.txt, WEEWXtags.php, NOAA, webcam, *.png
curl -H "Host: new.sancapweather.com" http://<node-ip>:30458/ | head
```

## Cloudflare tunnel
Public hostname `new.sancapweather.com` -> `http://<node-ip>:30458`.

## Planned hostname cutover
1. Cloudflare: add `oldcumulus.sancapweather.com`; in `../k8sSCWvue.com/scwvuecom-httproute.yaml`
   replace `sancapweather.com`/`www.sancapweather.com` with `oldcumulus.sancapweather.com`.
2. In `scwvueweewx-httproute.yaml` add `sancapweather.com` and `www.sancapweather.com`
   (keep or drop `new.`). Apply both routes together so the apex is never served by two routes.
3. Later: retire scwvuecom (and the Docker instance on 192.168.100.128:8087).
