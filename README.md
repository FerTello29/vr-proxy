# vr-proxy

Proxy inverso de Vercel para la práctica 3.3 (solo REST).

1. Sustituya `vr-fertello.duckdns.org` por su dominio en `vercel.json`.
2. Vercel → Add New → Project → Import este repositorio → Framework Preset **Other** → Deploy.
3. Pruebe:

```bash
curl -i https://vr-proxy-kappa.vercel.app/api/health
```

```bash
curl -i -X OPTIONS https://vr-proxy-kappa.vercel.app/api/intentos -H "Origin: https://USUARIO.github.io" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: authorization,content-type"
```

Se espera 2xx y `access-control-allow-origin: https://USUARIO.github.io` exacto.

`vercel.demo-http.json` es solo para la demostración del paso 11.2 (GET /api/health por HTTP a la IP
antes de activar TLS). Para usarlo, renómbrelo temporalmente a `vercel.json`; **nunca** envíe tokens por ese
tramo y vuelva a la configuración HTTPS final. No se configura CORS ni caché aquí (lo hace FastAPI con `Cache-Control: no-store`).
