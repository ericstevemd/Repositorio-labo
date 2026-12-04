# Find — SUID y localización de banderas

Búsqueda de binarios SUID y localización de banderas con `find`.

## 1. Punto de partida: enumeración

```
find / -perm -4000 -type f 2>/dev/null      # binarios con SUID
```

## 10. Recoger las banderas

```
cat user.txt
cat root.txt
find / -name "user.txt" -o -name "root.txt" 2>/dev/null
```
