# Informe de Pentesting — TMR (tmr.integritysolutions.com.ec)

- **Fecha:** 2026-12-04
- **Alcance:** `https://tmr.integritysolutions.com.ec/auth/login` + backend `api.tmr.integritysolutions.com.ec` + host `147.93.181.146` (máquina)
- **Autorización:** confirmada por el cliente antes de iniciar
- **Metodología:** Política 2 (recon → enumeración → explotación → post-explotación → informe)

---

## 1. Resumen ejecutivo

La aplicación web TMR (Angular + API .NET/Kestrel) tiene una **postura defensiva sólida en la capa de autenticación**: rate limiting, sin enumeración de usuarios, CORS restringido, tokens de reset validados y cobertura 401 en todos los endpoints probados.

El riesgo crítico está en el **servidor contenedor (Contabo VPS) que expone servicios internos a Internet**: Redis sin autenticación (lectura/escritura completa), 6 instancias de PostgreSQL, SMTP con relay aparente, y dos UIs de administración de bases de datos (Drizzle Studio y CloudBeaver). Un atacante externo puede manipular datos de la aplicación y usar el servidor como punto de entrada.

| # | Hallazgo | Riesgo |
|---|----------|--------|
| 1 | Redis :6385 abierto sin autenticación (lectura/escritura + CONFIG) | **Crítico** |
| 2 | SMTP :1025 acepta destinatarios externos sin autenticación (relay abierto aparente) | **Alto** |
| 3 | PostgreSQL expuesto en 6 puertos (:3333 :5333 :5433 :5442 :7878 :9999) | **Alto** |
| 4 | UIs de admin de BD expuestas: Drizzle Studio Gateway :32769, CloudBeaver :32772 (versión divulgada en `/status`) | **Alto** |
| 5 | Redis :9998 expuesto con `NOAUTH` (fuerza bruta posible) | **Medio** |
| 6 | API NestJS expuesta directamente en :32775 (fuera del proxy) | **Medio** |
| 7 | SSH :22 con autenticación por contraseña habilitada para `root` | **Medio** |
| 8 | Frontend sin cabeceras CSP/X-Frame-Options; HSTS sin `includeSubDomains`; tokens en localStorage/sessionStorage | **Bajo** |
| 9 | Squid 3.5.20 en :80, Docker Swarm :7946, Traefik con certificado por defecto en :443 (SNI) | **Info** |

---

## 2. Fase 1 — Reconocimiento de puertos

**Herramientas:** `host`, `curl`, `nmap -sS -p- --min-rate 1500 -T4`, `nmap -sV -sC`

- IP: `147.93.181.146` (rDNS `vmi2738078.contaboserver.net`, Contabo)
- 58 611 puertos cerrados, 6 908 filtrados, **16 abiertos**:

```
22/tcp    OpenSSH 8.9p1 Ubuntu (publickey,password)
80/tcp    Squid http proxy 3.5.20 (svr.iroute.local:3128) → 308 a HTTPS
443/tcp   Traefik (cert por defecto "TRAEFIK DEFAULT CERT" sin SNI) + nginx/1.31.10 vía SNI
1025/tcp  ESMTP (contenedor a48105392ffe, sin AUTH anunciado)
3333,5333,5433,5442,7878,9999/tcp  PostgreSQL (protocolo 3.0/3.2)
6385/tcp  Redis 7.4.12 (SIN AUTENTICACIÓN)
9998/tcp  Redis (NOAUTH — pide contraseña)
7946/tcp  Docker Swarm (memberlist)
32769/tcp Drizzle Studio Gateway (HTTP)
32772/tcp CloudBeaver CE 25.3.1 (HTTP)
32775/tcp API NestJS ({"error":"Not found"})
```

Fingerprint de la app: Angular SPA (`app-root`), título "TMR - Gestión de Actividades", backend .NET **Kestrel** en `api.tmr.integritysolutions.com.ec/api`.

---

## 3. Fase 2 — Enumeración

### 3.1 Web/API
- Rutas del SPA extraídas de `main-O34GGELO.js` y 59 chunks: `/auth/login`, `/auth/forgot-password`, `/auth/register`, `/dashboard`, `/configuracion/usuarios`, `/time-report/*`, `/permisos/*`, etc.
- API real bajo `/api` (las rutas sin prefijo caen en el middleware global → 401 "Token inválido").
- Sin source maps (`.js.map` → 404).
- Subdominios vía crt.sh: `api.tmr`, `app.timereport`, más infraestructura Dokploy (`*.dokploy.integritysolutions.com.ec`) — fuera del alcance directo.

### 3.2 Servicios expuestos
- Redis 6385: `PING` → `PONG`, `INFO server` completo, `CONFIG GET dir` → `/data`, `protected-mode no`.
- PostgreSQL ×6: todos exigen contraseña (prueba ligera con 5 credenciales comunes → fallo en todos).
- CloudBeaver `/status` → `{"product.name":"CloudBeaver CE Server","product.version":"25.3.1.202512220952"}` sin autenticación.
- SMTP: anuncia PIPELINING/8BITMIME/SMTPUTF8, sin mecanismo AUTH.

### 3.3 Login (API)
- Respuesta uniforme `401 INVALID_CREDENTIALS` para usuarios existentes e inexistentes (no hay enumeración).
- Timing: ~450–600 ms sin diferencia significativa.
- Rate limiting: **429** tras ~5 intentos por ventana (sin `Retry-After`, body vacío). Rotando `X-Forwarded-For` no se logró bypassear (429 igual).
- CORS: refleja solo el origen legítimo `https://tmr.integritysolutions.com.ec` con `allow-credentials: true`; origen malicioso → sin `Access-Control-Allow-Origin`.

---

## 4. Fase 3 — Explotación

### 4.1 CRÍTICO — Redis sin autenticación (:6385)
```bash
redis-cli -h 147.93.181.146 -p 6385 PING        # +PONG
redis-cli -h 147.93.181.146 -p 6385 INFO server  # versión7.4.12, uptime, etc.
redis-cli -h 147.93.181.146 -p 6385 CONFIG GET dir # /data (CONFIG habilitado)
redis-cli -h 147.93.181.146 -p 6385 DBSIZE       #2 claves
redis-cli -h 147.93.181.146 -p 6385 SET pentest:proof:tmr "authorized-test-2026-12-04"  # OK (escritura)
redis-cli -h 147.93.181.146 -p 6385 DEL pentest:proof:tmr  # clave de prueba eliminada
```
- Claves visibles: `denylist:user:874` (valor timestamp), `arq:queue:ats-readiness`.
- `CLIENT LIST` revela clientes internos `10.0.1.33` → `10.0.1.85:6379` usando `redis-py5.3.1` (topología interna).
- **Impacto:** lectura/escritura total de datos de la app (denylist de usuarios, colas), manipulación de estado, y con `CONFIG SET dir/dbfilename` potencial escritura en disco del contenedor → posible RCE (no ejecutado por ser destructivo).
- **Estado:** probado y confirmado (clave de prueba creada y eliminada).

### 4.2 ALTO — SMTP relay abierto aparente (:1025)
```bash
{ echo 'EHLO test.local'; echo 'MAIL FROM:<pentest@test.local>';
  echo 'RCPT TO:<correoprueba12345@gmail.com>'; echo 'QUIT'; } | nc 147.93.181.146 1025
# → 250 Accepted (MAIL FROM) / 250 Accepted (RCPT TO externo) sin autenticación
```
- No se envió `DATA` (no se envió correo). **Impacto:** spam/phishing desde la IP del cliente, daño a reputación.

### 4.3 Web app — intentos fallidos (correctamente mitigados)
- SQLi clásica en login (`' OR '1'='1`, `admin'--`, comilla simple) → siempre `INVALID_CREDENTIALS`, sin fugas de error.
- Inyección NoSQL (`{"$ne":""}`) → `INVALID_CREDENTIALS`.
- `POST /api/auth/register` sin token → 401 (registro cerrado).
- `POST /api/auth/reset-password` con token basura → `400 "El enlace de recuperación es inválido o ha expirado"` (token validado).
- `POST /api/auth/forgot-password` → mensaje genérico (sin enumeración), devuelve `expirationTime` (menor).
- `POST /api/auth/refresh-token` con token basura → `401 TOKEN_INVALID`.
- 11 endpoints API sin token (`/dashboard`, `/proyectos`, `/configuracion/usuarios`, `/permisos`, `/time-report/actividades`…) → 401 con cobertura uniforme.

---

## 5. Fase 4 — Post-explotación

- **Redis (fase de acceso ya lograda):** desde el Redis comprometido se confirmó topología interna (`10.0.1.0/24`), acceso a `CONFIG` y capacidad de escritura. Ruta de escalada no ejecutada (destructiva): `CONFIG SET dir /var/spool/cron/...` o carga de módulo para RCE dentro del contenedor.
- **PostgreSQL:** sin credenciales comunes; permanece como superficie de fuerza bruta.
- **SSH:** `publickey,password` habilitado para `root` — superficie de fuerza bruta (no se agotó por disciplina de prueba).
- No se obtuvo acceso a la aplicación TMR como usuario autenticado (rate limiting + sin credenciales).

---

## 6. Recomendaciones (por hallazgo)

1. **Redis6385:** exigir `requirepass`/ACL, bindear a `127.0.0.1` o red interna, bloquear en el cortafuegos del host. Revisar que `protected-mode` esté en `yes`.
2. **SMTP1025:** exigir AUTH antes de aceptar `RCPT TO` a dominios externos; restringir el puerto al IP del proveedor de correo; si es un contenedor Mailpit/MailHog interno, no publicarlo.
3. **PostgreSQL ×6:** cerrar al exterior; acceso solo vía VPN/SSH tunnel. Mantener contraseñas fuertes (las comunes fallaron ✓).
4. **Drizzle Studio / CloudBeaver:** no exponer UIs de BD a Internet; restringir por IP/VPN y exigir autenticación fuerte; actualizar CloudBeaver.
5. **:32775 / :32769 / :32772 / :1025 / :9998:** publicar solo los puertos necesarios (443); usar Traefik como única puerta de entrada.
6. **SSH:** desactivar `PasswordAuthentication` y `PermitRootLogin` para Internet.
7. **Frontend:** añadir CSP y `X-Frame-Options: DENY`; HSTS con `includeSubDomains; preload`; considerar cookies `HttpOnly` para tokens en lugar de localStorage/sessionStorage.
8. **General:** segmentar cada servicio en red interna y exponer únicamente el proxy inverso (patrón de Contabo+Traefik ya presente, mal aprovechado).

---

## 7. Controles observados (positivos)

- Rate limiting real en login (429 por ventana, sin bypass con X-Forwarded-For).
- Sin enumeración de usuarios ni diferencias de timing.
- CORS correcto (solo origen propio con credenciales).
- Tokens de reset/refresh validados; registro cerrado.
- Cobertura 401 global en la API; sin source maps; sin SQLi/NoSQLi aparente.
- HSTS, `X-Frame-Options: DENY`, CSP `default-src 'none'` y `X-Content-Type-Options` en la API.
- TLS1.0/1.1 rechazados; certificado Let's Encrypt válido (vigente hasta2027-01-21).

---

## 8. Herramientas usadas

`host`, `curl`, `nmap` (ping/service/version scripts), `nc`, `redis-cli`, `psql` (libpq), `openssl s_client`, `ssh` (introspección de métodos), `grep`/análisis estático de bundles JS (SPA), crt.sh (enumeración de certificados).

## 9. Lecciones aprendidas

- Un login bien defendido traslada el riesgo al **perímetro del servidor**: revisar siempre puertos expuestos antes de profundizar en la app.
- La SPA entregaba la API real bajo `/api` en subdominio distinto — el `apiUrl` no estaba como string literal, se dedujo probando prefijos.
- `redis-cli` sin splits de palabras no funciona en zsh: usar comandos directos.
- El401 "Token inválido" global engaña: las rutas públicas reales llevan prefijo `/api`.
- Añadido a `Comando Rapido/Redis.md` (nuevo).
