# Gobuster — directorios y archivos

Enumeración de directorios y archivos con gobuster, incluida la detección de WordPress.

## 1. Directorios y archivos (gobuster)

```
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -t 50
```

Con extensión de archivos concretos:

```
gobuster dir -u http://<IP>/wordpress -w /usr/share/wordlists/dirb/common.txt -t 50 -x php,txt,html
```

- `-u` → URL objetivo.
- `-w` → diccionario.
- `-t` → hilos.
- `-x` → extensiones a probar.

Con una wordlist más grande y muchas extensiones (búsqueda exhaustiva):

```
gobuster dir -u http://<IP> -w /home/kali/SecLists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x asp,aspx,txt,html,php,bak,old,config,json,xml
```

- El diccionario `DirBuster-2007_directory-list-2.3-medium.txt` es mucho más grande que `common.txt`, tarda bastante más pero cubre muchas más rutas.
- Las extensiones `bak`, `old` y `config` suelen revelar copias de seguridad o ficheros de configuración filtrados.

También se pueden enumerar APIs con diccionarios específicos de SecLists:

```
gobuster dir -u http://<IP>:12345 -w /home/kali/SecLists/Discovery/Web-Content/api/api-endpoints-res.txt
```

## 2. Detectar WordPress

- La instalación puede estar en la raíz o en un subdirectorio (`/wordpress`).
- Buscar `wp-login.php` o `wp-admin` con gobuster:

```
gobuster dir -u http://<IP>/wordpress -w /usr/share/wordlists/dirb/common.txt -t 50 -x php,txt,html
```
