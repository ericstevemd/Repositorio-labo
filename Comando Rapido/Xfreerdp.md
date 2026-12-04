# Xfreerdp — escritorio remoto (RDP)

Conexión a escritorio remoto con FreeRDP: parámetros, tabla explicativa y ejemplos reales.

## 8. Escritorio remoto (RDP)

```
xfreerdp /v:<IP> /u:<usuario> /p:'<contraseña>' /cert:ignore +clipboard /dynamic-resolution /drive:share,/share
```

Con `xfreerdp3` (FreeRDP 3.x) y un ejemplo real:

```
xfreerdp3 /v:10.220.10.20 /u:'Administrator' /p:'N3w34829DJdd?1' /cert:ignore +clipboard /dynamic-resolution
```

Explicación de cada parámetro:

| Parámetro | Qué hace |
|---|---|
| `xfreerdp3` | Binario de FreeRDP 3.x (la versión 2 se invocaba simplemente como `xfreerdp`). |
| `/v:10.220.10.20` | Dirección IP (o hostname) del servidor RDP al que conectarnos. |
| `/u:'Administrator'` | Usuario de la sesión RDP. Las comillas simples protegen caracteres especiales. |
| `/p:'N3w34829DJdd?1'` | Contraseña en claro. Ojo: queda en el historial del shell y en la lista de procesos (`ps aux`). Alternativa más segura: `/p` a secas, que pide la contraseña de forma interactiva. |
| `/cert:ignore` | Ignora la comprobación del certificado TLS del servidor (autofirmado en la mayoría de laboratorios). Equivale a aceptar el aviso de certificado no válido. |
| `+clipboard` | Habilita el portapapeles compartido: copiar y pegar entre kali y la máquina Windows (texto y, según versión, ficheros). Se desactiva con `-clipboard`. |
| `/dynamic-resolution` | La ventana se puede redimensionar y la resolución de la sesión remota se adapta en tiempo real, sin tener que fijarla con `/size` o `/f`. |
| `/drive:share,/share` | (Opcional) Comparte la carpeta local `/share` como unidad de red dentro de la sesión Windows. Muy útil para subir herramientas sin tener que montar un servidor HTTP. |

> Nota: sin `/p`, FreeRDP muestra un diálogo de credenciales o las pide por terminal, evitando que la contraseña quede en el historial.

Conexión con `xfreerdp`, ignorando el certificado, con portapapeles habilitado y una carpeta local compartida (`/share` queda montada como unidad en la víctima):

```
xfreerdp /v:IP_DEL_OBJETIVO /u:thmuser /p:'Password1!' /cert:ignore +clipboard /dynamic-resolution /drive:share,/share
```
