# Linux (bash) — comandos de terminal

Comandos de shell: leer ficheros sin `cat`, base64, historial, estado del sistema, variables de entorno, `/etc/hosts` y nano.

## 1. Punto de partida: enumeración

```
id
hostname
uname -a
cat /etc/os-release
```

## 7. Leer un fichero sin `cat`

En paneles web que bloquean `cat` (*Command disabled...*) o cuando el fichero es un binario:

```
less archivo        # con scroll y buscador (/ para buscar)
tac archivo         # el contenido del revés
head -n 20 archivo  # primeras líneas
tail -n 20 archivo  # últimas líneas
grep "" archivo     # vuelca todo el contenido
strings binario     # extrae las cadenas legibles
```

- Ejemplo real: **Try Hack Me - Pickle Rick** bloqueaba `cat` y la flag salió con `less`/`head`/`strings`.
- `strings` sirve también para cazar flags/URLs dentro de binarios o firmware.

## 8. Codificar y descodificar (base64)

Cookies, cabeceras y JWT vienen en base64 (**Domino**, **Vaucher**):

```
echo -n 'texto' | base64 -w0        # codificar (sin salto de línea final)
echo 'dGV4dA==' | base64 -d         # descodificar
```

- `-n` evita el salto final y `-w0` evita que lo parta en líneas de 76 caracteres (importante al re-codificar tokens).
- El segmento del medio de un **JWT** es base64*url* (sin `=`): si `base64 -d` falla, rellena con `=` hasta completar múltiplo de 4.

## 9. Historial de comandos (nuestro y de la víctima)

```
history                 # historial de la sesión actual
cat ~/.bash_history     # historial guardado en disco
```

- En la víctima, el `.bash_history` de otros usuarios es un filón si es legible: en **BOLA**, el de `steven` revelaba credenciales.

## 10. Estado del sistema

```
df -h       # espacio en disco (¿hay sitio para subir binarios?)
free -m     # memoria
uptime      # carga y tiempo encendido
```

## 12. Variables de entorno en Linux

Necesario en **Restablecer** para reutilizar el ticket Kerberos de Administrator:

```
export KRB5CCNAME=Administrator@cifs_HAYSTACK.THM.CORP@THM.CORP.ccache
echo $KRB5CCNAME        # leer su valor
unset KRB5CCNAME        # borrarla
```

- `export` define la variable **solo en la sesión actual** y la exporta a los procesos hijos (por eso el `impacket-wmiexec -k -no-pass` siguiente la encuentra).
- Sin `export` (poniendo solo `KRB5CCNAME=...`) la variable queda local al intérprete y las herramientas de Impacket no la ven.
- Se puede poner delante de un comando sin exportarla: `KRB5CCNAME=archivo.ccache impacket-wmiexec ...`.

## 13. Editar ficheros de texto con nano

```
nano /etc/hosts
```

- `Ctrl+O` guarda, `Ctrl+X` sale, `Ctrl+W` busca.
- En **Restablecer** se añadió `10.65.138.18 haystack.thm.corp` para que Kerberos resolviera el nombre del DC. La forma rápida de añadir la línea sin abrir el editor es `echo '<IP> <dominio>' >> /etc/hosts` (ver `Linux (bash).md`, más arriba).

Forma rápida de añadir la línea sin abrir el editor:

```
echo '<IP> <dominio>' >> /etc/hosts
```
