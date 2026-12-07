# Informe de Pentest — buckcenter.edu.ec

**Fecha:** 2026-12-05
**Objetivo:** https://buckcenter.edu.ec/ (Buckingham English Center, Ecuador)
**IP:** 169.58.43.245 (vmi3452017.contaboserver.net — Contabo/DigitalOcean)
**Alcance:** sitio web + servicios expuestos en el host, con autorización del propietario
**Metodología:** Política 2 (recon → usuarios → explotación → post → informe)

---

## 1. Resumen ejecutivo

Se evaluó el sitio **Buckingham English Center** (WordPress + WooCommerce sobre LiteSpeed/cPanel). La superficie expuesta es amplia: además del sitio web, el servidor publica paneles cPanel/WHM/Webmail, servicios de correo directos y SSH con autenticación por contraseña.

**Niveles de riesgo encontrados:**

| # | Hallazgo | Riesgo |
|---|----------|--------|
| 1 | Host Header Injection en restablecimiento de contraseña (open redirect + reset poisoning potencial) | **Alto** |
| 2 | Fuerza brute sin rate limiting en wp-login.php + XML-RPC system.multicall | **Alto** |
| 3 | Enumeración de usuarios confirmada (webadmin) por 3 vías | **Medio** |
| 4 | Paneles cPanel/WHM/Webmail expuestos a Internet (2083/2087/2096 + 2077-2096) | **Medio** |
| 5 | SSH con autenticación por contraseña habilitada | **Medio** |
| 6 | Servicios de correo directos expuestos (POP3/IMAP/SMTP/TLS) | **Medio** |
| 7 | Directorio listing habilitado en /wp-content/uploads/ (2020-2026) | **Bajo** |
| 8 | Tema y plugins desactualizados (BeTheme 29.0.4, Elementor, WooCommerce, Jetpack…) | **Bajo** |
| 9 | Headers de seguridad ausentes (HSTS, CSP, X-Content-Type-Options, Referrer-Policy) | **Bajo** |
| 10 | wp-admin/install.php accesible (info) / .env .git en 403 (mitigado) | **Info** |

No se logró ejecución remota de código ni toma de control de cuenta (contraseñas no adivinadas con listas cortas; WAF gotmls activo).

---

## 2. Fase 1 — Reconocimiento de puertos y servicios

**Herramientas:** `nmap`, `dig`, `curl`, `whatweb`

- DNS: A → 169.58.43.245; NS → DigitalOcean; MX → Zoho (3 registros); **AXFR rechazado** (correcto).
- Escaneo completo `nmap -sS -sV -p- -T4`:

| Puerto | Servicio | Versión |
|--------|----------|---------|
| 22 | SSH | OpenSSH 9.6p1 Ubuntu-3ubuntu13.20 (24.04, parcheado) |
| 53 | DNS | PowerDNS Authoritative 5.1.7 (AXFR bloqueado) |
| 80/443 | HTTP | LiteSpeed httpd (HTTP→HTTPS 301 OK) |
| 25 (filtered), 465 | SMTP | Exim 4.100.3 (AUTH requerido en 465) |
| 110/993, 143/995 | POP3/IMAP | Dovecot (+ Sieve 4190) |
| 111 | rpcbind | RPC v2-4 |
| 2077-2096 | cPanel | cPanel/WHM/Webmail (2083 login, 2087 WHM, 2096 Webmail) |
| 7080 | LiteSpeed | WebAdmin Console **Disabled** (correcto) |

**Web fingerprint:** WordPress + WooCommerce + Elementor + Jetpack + BeTheme + LiteSpeed Cache + WAF gotmls (Anti-Malware/Brute-Force Firewall) + All-in-One WP Migration 7.114 + Contact Form 7 + FluentSMTP + Popup Maker. Correos visibles: ielts@, cambridge@, info@buckcenter.edu.ec.

**TLS:** `nmap --script ssl-enum-ciphers` + `sslyze` — solo TLS 1.2/1.3, cifrados grado **A** (incl. X25519MLKEM768). Sin hallazgos.

---

## 3. Fase 2 — Enumeración de usuarios

**Herramientas:** `curl`, `wpscan --enumerate u`, scripts Python propios

Usuarios identificados:

- **`webadmin`** — vía API oEmbed (`/wp-json/oembed/1.0/embed` → `author_url: /author/webadmin/`).
- Enumeración en `/wp-login.php?action=lostpassword`:
  - Usuario existente → **HTTP 302**
  - Usuario inexistente → **HTTP 200** con `Datos de acceso no válidos`
  - ⇒ **Oracle de enumeración de usuarios confirmado.**
- `?author=1` bloqueado por WAF gotmls (redirige a safe-load.gotmls.net reportando la IP del atacante).
- Correo (Exim 465): RCPT requiere AUTH previo → sin enumeración SMTP posible.
- Paneles cPanel (`login_only`) → 404, sin enumeración.

---

## 4. Fase 3 — Explotación / pruebas de ataque

**Herramientas:** `ffuf`, `gobuster`, `nikto`, `hydra`, `wpscan`, scripts Python (requests) propios

### 4.1 Fuerza brute — SIN rate limiting (hallazgo #2)

- 15 intentos seguidos de login (`wp-login.php`) → **todos HTTP 200**, sin 429, sin CAPTCHA, sin bloqueo, sin incremento real de tiempo (0.8s–4.7s).
- Pruebas con listas cortas (rockyou top-200 con hydra, wordlists propias temáticas) contra `webadmin` → **sin éxito** (contraseña fuerte o WAF limita parcialmente).

### 4.1b XML-RPC `system.multicall` — EXPLOTADO (PoC confirmado)

Script propio (`xploit2.py`, cliente `xmlrpc.client` de Python):

```
[single webadmin/mala]    FAULT 403 "Nombre de usuario o contraseña incorrectos."
[single usuario_inexist.] FAULT 403 (idéntico → sin enum por esta vía)
[multicall x50]   50 intentos en UN request  → 4.92s
[multicall x300]  300 intentos en UN request → 10.04s (30 intentos/seg)
```

- **Amplificación real:** 300 intentos de credencial en **1 solo request HTTP**, sin ningún rate limit ni bloqueo tras la prueba.
- En multicall los fallos vuelven como `{'faultCode': 403, ...}` en el array (no como Fault XML-RPC); una clave válida aparecería como struct sin fault → **método de detección fiable**.
- Los 300 intentos de prueba (`word1..word300`) → todos 403, **sin credencial válida**.
- Los 50 intentos en requests separados superaron el timeout de 240s (≈5s/intento) vs **4.92s del multicall** ⇒ amplificación **~50x** en velocidad y evasión de contadores por-request.
- `pingback.ping` vivo pero mitigado (fault 0 vacío) → sin SSRF/reflexión DDoS aprovechable.
- 80 métodos expuestos (`system.listMethods`), incluidos `wp.uploadFile`, `wp.newComment`, `wp.getUsers`, `metaWeblog.newMediaObject` → todos requieren credenciales válidas (no explotables sin ellas).

### 4.2 Host Header Injection en password reset (hallazgo #1)

```
POST /wp-login.php?action=lostpassword
Host: buckcenter.edu.ec.evil.com

→ HTTP/2 302
  location: https://buckcenter.edu.ec.evil.com/cgi-sys/suspendedpage.cgi?action=lostpassword
```

El servidor refleja el `Host` arbitrario en la respuesta de redirección. Mismo resultado con `Host: evil.com` y `X-Forwarded-Host`. **Impacto:** open redirect confirmado; si el correo de reset construye el enlace con el mismo Host, es **password-reset poisoning → Account Takeover** (no verificable sin bandeja de correo, pero el vector está abierto).

### 4.3 XML-RPC (hallazgo #2, soporte)

- `system.listMethods` completo expuesto (pingback, wp.*, system.multicall).
- `pingback.ping` → fault 0 (mitigado parcialmente, sin SSRF evidente).

### 4.4 Superficie web

- `ffuf` con common.txt (4752 rutas): `/cpanel`, `/webmail`, `/controlpanel` → 200; `/cgi-bin/` → 200.
- `.env`, `.git/HEAD`, `.svn/entries`, `.htaccess` → **403** (mitigado por WAF/reglas; `.randomnonexist123` → 404 ⇒ regla selectiva, no explotable).
- `/wp-content/uploads/` → **200 con listado de directorios** (autoindex con años 2020–2026).
- `/wp-admin/install.php` → 200 "Ya está instalado" (sin impacto).
- `/wp-json/ai1wm/v1/backups` → 401; `/wp-content/ai1wm-backups/` → 200 pero solo placeholder ("Kangaroos cannot jump here") — sin backups descargables.
- APIs REST protegidas: `wc/v3/products` (401), `wp/v2/users` (401), oEmbed proxy (401), CF7 (403), FluentSMTP (404).
- `wp-cron.php` → 200 (normal).
- Nikto: 12 items, solo headers faltantes y métodos OPTIONS/HEAD/GET/POST (sin TRACE/PUT/DELETE).

### 4.5 Intentos de explotación sin éxito

| Vector | Resultado |
|--------|-----------|
| Brute force WP (`webadmin`, ~45 contraseñas) | Fallido |
| Brute force XML-RPC (10 comunes) | Fallido |
| Brute cPanel `login_only` | Endpoint 404 |
| SSRF vía oEmbed proxy / pingback | Bloqueado (401 / fault 0) |
| Descarga de backups AI1WM | Bloqueado (401 / placeholder) |
| Zone transfer DNS AXFR | Rechazado |
| Explotación directa de paneles | Login pages solo, sin credenciales |

---

## 5. Fase 4 — Post-explotación

**No aplicable:** no se obtuvo acceso autenticado. Si se hubiera obtenido acceso WP, el siguiente paso habría sido subir plugin/modo editor → shell y escalar en el host (usuario del pool cPanel), verificando `sudo -l`, SUID y contenedores.

---

## 6. Fase 5 — Hallazgos detallados y recomendaciones

### H1 — Host Header Injection en restablecimiento de contraseña — ALTO
- **Evidencia:** 302 con `Location: https://<host-atacante>/cgi-sys/suspendedpage.cgi...` reflejando Host arbitrario.
- **Riesgo:** open redirect (phishing) y password-reset poisoning → ATO.
- **Remediación:** fijar `WP_HOME`/`WP_SITEURL` en `wp-config.php`; ignorar cabeceras Host/X-Forwarded-Host en el endpoint de reset; usar dominio canónico para todos los enlaces de correo.

### H2 — Sin rate limiting en autenticación + XML-RPC multicall explotado — ALTO
- **Evidencia:** 15 intentos sin bloqueo en wp-login; **PoC multicall: 300 intentos en 1 request (10s, sin bloqueo)**, amplificación ~50x vs requests separados.
- **Riesgo:** brute-force y credential stuffing masivos casi indetectables (1 request = cientos de intentos).
- **Remediación:** Fail2ban/WAF (Limit Login Attempts), CAPTCHA, bloquear/deshabilitar `xmlrpc.php` (o limitar por IP), deshabilitar `system.multicall`.

### H3 — Enumeración de usuarios — MEDIO
- **Evidencia:** oEmbed expone `webadmin`; reset devuelve 302 vs 200.
- **Remediación:** ocultar `author_url` en oEmbed, respuestas idénticas en lostpassword, deshabilitar enumeración de autor.

### H4 — Paneles cPanel/WHM/Webmail expuestos — MEDIO
- **Evidencia:** 2077–2096 abiertos al mundo, accesibles desde cualquier IP.
- **Remediación:** restringir 2083/2087/2096/2077-2096 por firewall a IPs administrativas o vía VPN; activar 2FA en cPanel.

### H5 — SSH con password auth — MEDIO
- **Evidencia:** `Permission denied (publickey,password)`.
- **Remediación:** `PasswordAuthentication no` en `/etc/ssh/sshd_config`, solo claves + Fail2ban.

### H6 — Servicios de correo directos expuestos — MEDIO
- **Evidencia:** 110/143/465/993/995 + Exim 4.100.3 + rpcbind (111) visibles.
- **Remediación:** cerrar puertos no necesarios vía firewall (usar solo submission vía Zoho), deshabilitar rpcbind si no se usa.

### H7 — Directory listing en uploads — BAJO
- **Evidencia:** `/wp-content/uploads/` y años 2020-2026 listan archivos.
- **Remediación:** `options -Indexes` / autoindex off en LiteSpeed.

### H8 — Software desactualizado — BAJO
- BeTheme 29.0.4 (última 29.0.8), Elementor 4.4.2, WooCommerce 11.3.0, Jetpack 16.4, CF7 6.1.7, Popup Maker 1.25.0, FluentSMTP 2.4.1.
- **Remediación:** actualizar todo; revisar changelogs de seguridad.

### H9 — Headers de seguridad ausentes — BAJO
- Faltan: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.
- (Correcto: `X-Frame-Options: SAMEORIGIN` + `frame-ancestors 'self'` en wp-login, cookies `secure; HttpOnly`, HTTP→HTTPS 301.)
- **Remediación:** añadir cabeceras en LiteSpeed/vhost.

### H10 — Info
- `/wp-admin/install.php` accesible (informativo), `.env`/`.git` en 403 (mitigado — verificar que no haya bypass con codificación de URL).

---

## 7. Herramientas usadas (comandos clave)

```
nmap -sS -sV -p- -T4 --min-rate 1000 -Pn 169.58.43.245
nmap --script ssl-enum-ciphers -p 443 169.58.43.245
dig +short buckcenter.edu.ec A/MX/NS ; dig @IP buckcenter.edu.ec AXFR
curl -sI https://buckcenter.edu.ec/ ; curl robots.txt ; curl wp-sitemap.xml
whatweb https://buckcenter.edu.ec/
ffuf -u https://buckcenter.edu.ec/FUZZ -w SecLists/Discovery/Web-Content/common.txt
wpscan --url https://buckcenter.edu.ec/ --enumerate u
nikto -h https://buckcenter.edu.ec/ -Tuning 123
hydra -l webadmin -P rockyou_top200 buckcenter.edu.ec https-post-form "..."
sslyze (TLS) ; openssl s_client -connect IP:465 (banner Exim)
Scripts Python propios: wp_brute.py (login), xbrute.py (XML-RPC), xploit2.py (multicall PoC), prueba SMTP RCPT
curl POST lostpassword con Host/X-Forwarded-Host manipulados (H1)
curl POST wp-login x15 burst (H2, rate limit)
```

## 8. Lecciones aprendidas

- El **oracle 302/200 en lostpassword** es la forma más limpia de enumerar usuarios en WordPress sin tocar `?author=` (que hoy bloquea el WAF gotmls).
- **gotmls** reporta los intentos de enumeración al atacante con su IP en el query string del redirect — tenerlo en cuenta para OPSEC en pruebas futuras.
- **system.multicall** sigue siendo el mejor vector de brute-force amplificado en WP: comprobarlo siempre que `xmlrpc.php` responda.

---

*Informe generado automáticamente (Política 5). Pentest realizado con autorización del propietario.*
