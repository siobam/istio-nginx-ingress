# ingress-nginx vs Istio gateway: a local side-by-side lab

This lab runs both ingress paths on Docker Desktop Kubernetes, routing the same host to the same backends, so you can compare them before migrating.

| Path | URL | Config |
|---|---|---|
| ingress-nginx (old) | `https://app.lab.localhost` | [10-nginx-ingress.yaml](10-nginx-ingress.yaml) |
| Istio + Gateway API (new) | `https://app.lab.localhost:8443` | [20-istio-gateway.yaml](20-istio-gateway.yaml) |

Backends: [00-demo-app.yaml](00-demo-app.yaml) runs two `traefik/whoami` pods that echo the request back. `*.localhost` resolves to 127.0.0.1.

## Run

Needs Docker Desktop with Kubernetes enabled, plus `kubectl`, `helm` 3.13+ and `openssl` on `PATH`. The scripts only use the `docker-desktop` context ([setup.ps1#L23](setup.ps1#L23)), so they can't touch other clusters in your kubeconfig.

```powershell
.\setup.ps1      # ingress-nginx 4.15.1, Gateway API v1.3.0, Istio 1.30.9, demo app
.\teardown.ps1   # add -RemoveGatewayApiCrds to also drop the Gateway API CRDs
```

## Same feature, both ways

| Feature | nginx | Istio |
|---|---|---|
| Entry point | controller + [`ingressClassName: nginx`](10-nginx-ingress.yaml#L18) | [`Gateway`](20-istio-gateway.yaml#L12-L38), class `istio` |
| TLS | [secret in the app namespace](10-nginx-ingress.yaml#L19-L21) | [secret in the gateway namespace](20-istio-gateway.yaml#L27-L32) ([created twice](setup.ps1#L90-L93)) |
| HTTP → HTTPS | [`ssl-redirect`](10-nginx-ingress.yaml#L11) | [`RequestRedirect` route](20-istio-gateway.yaml#L41-L57) |
| `/api/x` → `api` as `/x` | [regex + `rewrite-target`](10-nginx-ingress.yaml#L13), [path](10-nginx-ingress.yaml#L27) | [`PathPrefix` + `URLRewrite`](20-istio-gateway.yaml#L72-L80) |
| 300 s timeout | [`proxy-read-timeout`](10-nginx-ingress.yaml#L14) | [`timeouts.request`](20-istio-gateway.yaml#L81-L82) |
| Sticky sessions | [`affinity: cookie`](10-nginx-ingress.yaml#L15) | [`DestinationRule` `httpCookie`](20-istio-gateway.yaml#L90-L102) |
| Who may publish routes | anyone | [namespace label](00-demo-app.yaml#L9) + [`allowedRoutes`](20-istio-gateway.yaml#L33-L38) |

## Evidence

The output below was captured from a fresh `setup.ps1` run and trimmed to the relevant lines.

```text
> kubectl get gateway -A
NAMESPACE       NAME        CLASS   ADDRESS     PROGRAMMED
istio-ingress   public-gw   istio   localhost   True

> kubectl get svc  (both LoadBalancers on localhost)
ingress-nginx-controller   LoadBalancer   localhost   80:32185/TCP,443:30682/TCP
public-gw-istio            LoadBalancer   localhost   15021:30875/TCP,8080:31922/TCP,8443:32639/TCP

> curl.exe -k https://app.lab.localhost/api/hello          # nginx
  Name: api
  GET /hello HTTP/1.1                                      # prefix stripped
  X-Forwarded-Host: app.lab.localhost

> curl.exe -k https://app.lab.localhost:8443/api/hello     # istio
  Name: api
  GET /hello HTTP/1.1                                      # prefix stripped
  X-Envoy-Expected-Rq-Timeout-Ms: 300000                   # timeout applied

> curl.exe -I http://app.lab.localhost/                    # nginx
  HTTP/1.1 308 Permanent Redirect
  Location: https://app.lab.localhost

> curl.exe -I http://app.lab.localhost:8080/               # istio
  HTTP/1.1 301 Moved Permanently
  location: https://app.lab.localhost:8443/

> 5 requests through istio reusing the cookie jar
  web-7cc9cd4c6-tn2cg x5                                   # sticky
```

## Differences to check before migrating

- **Headers.** nginx sends `X-Forwarded-Host`, `X-Real-Ip` and `X-Forwarded-Port`. Istio doesn't, so check any app that reads them.
- **Redirect status.** nginx returns `308` and the Istio route `301`. If that matters, set [`statusCode`](20-istio-gateway.yaml#L57).
- **Ports.** Istio uses 8080/8443 here only because Docker Desktop gives every LoadBalancer the same `localhost`, so both gateways can't use 80/443. In a real cluster each gateway gets its own IP, and the cutover is a DNS change.
