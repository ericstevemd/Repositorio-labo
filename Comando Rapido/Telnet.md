# Telnet — leer banners de servicios

Lectura de banners de servicios con telnet (banner grabbing), sin autenticar.

## 4. Telnet — leer banners de servicios

Conectarse a un puerto y leer lo que el servicio saluda (**banner grabbing**), sin autenticar. En **Net Sec Challenge** las flags estaban justo ahí:

```
telnet <IP> 22
```

Salida típica (SSH se anuncia al conectar):

```
SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.7
```

Para un servicio HTTP hay que pedirle algo a mano (escribir las líneas y cerrar con una línea en blanco):

```
telnet <IP> 80
GET / HTTP/1.1
Host: tryhackme.com
```

- La cabecera `Server:` de la respuesta es la que suele llevar datos interesantes (versión e incluso flags en CTF).
- Alternativa más cómoda: `curl -I http://<IP>/` (mismas cabeceras, solo cabecera HTTP).
- Salir de telnet: `Ctrl+]` y después `quit`.
