# Searchsploit — exploits de plugins

Búsqueda de exploits con searchsploit a partir de plugins desactualizados.

## Plugins desactualizados

En el código fuente de la página aparece la versión del plugin (por ejemplo `wpDiscuz 7.0.4` o *Bit File Manager*). Con esa versión buscamos un exploit:

```
searchsploit <nombre-del-plugin>
searchsploit -m <ID>
```

El exploit suele requerir la ruta de WordPress y la URL de una publicación:

```
python3 49967.py -u http://<IP>/ -p /2024/04/23/hola-mundo/
```

Si el plugin permite **subir archivos** (file manager), subimos directamente una webshell `.php`.
