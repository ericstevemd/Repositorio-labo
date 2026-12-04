# FTP — acceso anónimo

Acceso FTP anónimo y descarga de ficheros desde el cliente.

## 3. FTP — acceso anónimo

```
ftp anonymous@<IP>
```

Dentro del `ftp>`:

```
ls
cd pub
ls
get archivo.tar.gz
bye
```

- Si el `nmap` muestra `Anonymous FTP login allowed`, probarlo siempre: en **Operation Coldstart** `pub/backup.tar.gz` contenía el código completo de la aplicación.
- Sin shell interactiva: `wget ftp://<IP>/pub/archivo.tar.gz`.

## 7. FTP anónimo

```
ftp anonymous@<IP>
```

Dentro del `ftp:`:

```
ls
get archivo.zip
prompt      # desactiva el modo interactivo
mget *      # baja todo
exit
```
