# Netcat — escucha y reverse shells

Escucha con netcat desde nuestro equipo; los payloads van en `Reverse shells.md`.

## 1. Escucha en nuestro equipo

```
nc -lvnp <PUERTO>
```

Con `rlwrap` para tener historial y flechas:

```
rlwrap nc -lvnp <PUERTO>
```

> Los payloads de reverse shell (bash, URL-encoded, busybox, mkfifo, python, `%0a`) están en `Reverse shells.md`.
