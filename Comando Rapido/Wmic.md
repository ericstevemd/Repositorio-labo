# Wmic — servicios en Windows

Enumeración de servicios y rutas débiles con wmic.

## 5. Servicios: cuentas, estado y rutas débiles

Listado de servicios y **la cuenta con la que corren**:

```
wmic service get Name,StartName
Get-WmiObject Win32_Service | select Name, StartName      # equivalente en PowerShell
```

- `StartName` → cuenta del servicio: `LocalSystem` = SYSTEM, `.\usuario` = cuenta local (si esa cuenta tiene contraseña conocida → escalada).

Servicios con rutas débiles:

```
wmic service get name,pathname,startname | findstr /i "<nombre>"
```

Si la ruta del ejecutable **no está entre comillas** y contiene espacios, Windows ejecuta el primer binario que encuentre: basta con dejar ahí nuestro propio `.exe`. Ejemplo con `C:\Program Files\Al servicio\service.exe` → crear `C:\Program.exe`.

## 3. Servicios Windows y rutas débiles

Listamos los servicios instalados y filtramos por nombre para localizar el ejecutable y la cuenta con la que corre:

```
wmic service get name,pathname,startname | findstr /i "svcadmin"
```

Si la ruta del ejecutable no va entre comillas y contiene espacios, Windows ejecuta el primer binario que encuentre, lo que permite sustituirlo por un ejecutable propio.
