# Netexec (nxc) — comprobar credenciales y enumerar

Prueba de credenciales y enumeración con netexec/crackmapexec (nxc/cme).

## 4. Comprobar credenciales (netexec / nxc)

```
nxc smb <IP> -u '<usuario>' -p '<contraseña>' --continue-on-success
```

- `--continue-on-success` → sigue probando aunque una clave funcione.
- `Null:Auth:True` → el acceso anónimo está permitido.
- `STATUS_LOGON_FAILURE` → credenciales mal: **las contraseñas distinguen mayúsculas**.

Comprobación también contra RDP (en Forward la respuesta fue **`Pwn3d!`**: el usuario tiene permisos de escritorio remoto):

```
nxc rdp <IP> -u '<usuario>' -p '<contraseña>'
```

Enumeración automática con credenciales:

```
nxc smb <IP> -u '<usuario>' -p '<contraseña>' --shares
nxc smb <IP> -u '<usuario>' -p '<contraseña>' --users
nxc ldap <IP> -u '<usuario>' -p '<contraseña>' --users      # usuarios vía LDAP (más campos)
```

Ejemplo real (dominio `ctf.local`, con credenciales de un usuario de servicio que ya tenemos):

```
nxc smb 10.65.172.243 -d ctf.local -u 'svc.scanner' -p '1summerlove!' --users
```

- `-d ctf.local` → dominio al que se autentica. Sin él, nxc se autentica como máquina de trabajo local (`WORKGROUP`) y la cuenta de dominio no sirve: en controladores de dominio siempre hay que pasar `-d`.
- `--users` → lista los usuarios del dominio usando unas credenciales ya válidas (el paso típico tras robar una cuenta de servicio: ves el resto de usuarios y sigues con ellos).
- Se pueden apilar opciones: `--users --shares --pass-pol` saca todo de una sola pasada.
- **Cuidado con los espacios dentro de las comillas**: `-u 'svc.scanner '` (con espacio final) autentica como `svc.scanner ` y devuelve `STATUS_LOGON_FAILURE`.

Política de contraseñas (sin credenciales, acceso anónimo):

```
crackmapexec smb <IP> --pass-pol
nxc smb <IP> --pass-pol
```

- `crackmapexec` (cme) y `nxc` (netexec) son lo mismo: cme cambió el nombre a netexec, así que `nxc` es la versión actual.
- `--pass-pol` → muestra longitud mínima, complejidad, historial, lockout y edad de las contraseñas.
- Se puede combinar con credenciales: `nxc smb <IP> -u '<usuario>' -p '<contraseña>' --pass-pol`.

Fuerza bruta / spraying SMB con listas:

```
crackmapexec smb <IP> -u users.txt -p passwords.txt
nxc smb <IP> -u users.txt -p passwords.txt
```

- `-u users.txt` → archivo con usuarios (uno por línea).
- `-p passwords.txt` → archivo con contraseñas (uno por línea).
- Prueba **cada contraseña contra cada usuario** (matriz completa); si tienes muchas contraseñas, mejor una sola contra varios usuarios para no levantar el bloqueo por lockout (`--pass-pol` te dice cada cuántos fallos bloquea).
- Resultado: `[+]` en verde = credenciales válidas, `[-]` = falló.
