# CeWL — diccionario propio desde una web

Genera una lista de palabras a partir del contenido de una página web.

## Diccionario propio con CeWL

```
cewl -d 2 -m 7 --lowercase --with-numbers -w cewl_words.txt http://<dominio>:<puerto>
```

- `-d 2` → profundidad de rastreo.
- `-m 7` → longitud mínima.
- `--lowercase` → todo en minúsculas.
- `--with-numbers` → incluye palabras con números.
