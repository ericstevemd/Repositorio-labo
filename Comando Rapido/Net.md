# Net — ayuda, dominio y transferencia en Windows

Ayuda de los comandos `net`, usuarios y grupos de dominio, cambio de contraseñas y unidad redirigida de RDP.

## 2. Windows — ayuda de los comandos net

```
net help
```

Lista todos los comandos `net` disponibles (`net user`, `net group`, `net share`, `net view`, `net localgroup`...).

Para ver la sintaxis de uno concreto:

```
net help user
net help group
```

**Cambiar la contraseña de un usuario de dominio** (`net rpc`, desde Linux) — usado en **Restablecer** para recorrer la cadena `SHAWNA_BRAY → CRUZ_HALL → DARLA_WINTERS`:

```
net rpc password "<usuario>" "<nueva_password>" -U "<DOMINIO>"/"<usuario_actual>"%'<password_actual>' -S "<DOMINIO>"
```

Ejemplo real:

```
net rpc password "SHAWNA_BRAY" "newP@ssw0rd2022" -U "THM.CORP"/"TABATHA_BRITT"%'marlboro(1985)' -S "THM.CORP"
```

- Cada eslabón de la cadena usa la credencial que acabas de cambiar en el paso anterior.
- Es el equivalente por línea de comandos a lo que hace `ForceChangePassword` en BloodHound.

## 11. Información del dominio desde Windows

```
net user /domain                    # listado de usuarios del dominio
net user <usuario> /domain          # datos de una cuenta y sus grupos
net group /domain                   # listado de grupos del dominio
net group "<grupo>" /domain         # miembros de un grupo
net group "Domain Admins" /domain
whoami /groups                      # grupos del usuario actual
whoami /priv                        # privilegios del token
```

Ejemplo real:

```
net user daniel.turner /domain
```

- Con credenciales de dominio, sin ellas solo funciona `net user` (local).
- La salida de `net user <usuario> /domain` muestra los grupos a los que pertenece: de ahí se sacan candidatos a privilegiados.

## 9. Cambiar la contraseña de un usuario

```
net user <usuario> <nuevacontraseña>
net user <usuario> <nuevacontraseña> /domain
```

> Si devuelve *La contraseña no cumple con los requisitos de la directiva*, prueba con una más larga que tenga mayúsculas, minúsculas y números.

**Desde la unidad redirigida de RDP** (`TSCLIENT` es la carpeta que compartimos con `/drive`):

```
net use
copy \\TSCLIENT\_share\svc.exe C:\Windows\THMSVC\svc.exe
```

**Unidad redirigida de RDP** (la carpeta compartida con `/drive` aparece como `TSCLIENT`):

```
net use
copy \\TSCLIENT\_share\archivo.exe C:\Windows\RUTA\archivo.exe
```
