# Enum4linux-ng — enumeración automática de SMB

Enumeración sin credenciales (usuarios, shares, grupos y política de contraseña) con enum4linux-ng.

## 1. Enumeración automática (enum4linux-ng)

```
enum4linux-ng -A <IP> -oA results
```

- `-A` → enumeración agresiva: usuarios, shares, grupos, políticas de contraseña y versión del SO.
- `-oA results` → guarda la salida con ese prefijo en `results.txt`, `results.html` y `results.json` (la extensión la añade él solo, no hace falta escribirla).
- No hace falta credenciales, pero si las tienes se pueden añadir: `-u <usuario> -p '<contraseña>'`.
