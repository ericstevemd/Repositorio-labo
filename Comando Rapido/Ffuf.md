# Ffuf — ficheros ocultos

Búsqueda de ficheros ocultos en servicios web con ffuf.

## Ficheros ocultos (ffuf)

```
ffuf -u http://<IP>/FUZZ -w /home/kali/SecLists/Discovery/Web-Content/raft-large-files-lowercase.txt -c -r -t 150 -ic -fw 20
```

- `-ic` → ignora certificados SSL inválidos.
- `-fw 20` → filtra respuestas de 20 palabras (páginas de error genéricas).
- `-r` → sigue las redirecciones.
