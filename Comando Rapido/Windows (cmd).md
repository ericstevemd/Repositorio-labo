# Windows (cmd) — comandos de la consola

Enumeración inicial, privilegios interesantes y comandos básicos de la consola de Windows.

## 1. Enumeración inicial

```
whoami
whoami /all        # grupos Y privilegios del token
whoami /groups
whoami /priv
hostname
systeminfo         # SO, arquitectura, dominio y patches
ipconfig /all      # interfaces, DNS y si hay dominio
set                # variables de entorno del usuario actual
net user
net user <usuario> /domain
net group "Domain Admins" /domain
net localgroup                   # grupos locales del equipo
net localgroup administrators   # quién es admin local
quser                            # sesiones abiertas (quién está conectado)
tasklist                         # procesos en ejecución
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall"   # software instalado
```

Información del sistema y del dominio — ¿dónde he aterrizado?:

- `hostname` → nombre del equipo.
- `systeminfo` → SO, arquitectura, patches, si forma parte de un dominio y cuál (`Domain:`) o grupo de trabajo. Funciona como usuario normal, pero en equipos lentos tarda bastante.
- `ipconfig /all` → interfaces, dirección IP y servidor DNS (si el DNS apunta a un controlador de dominio, el equipo probablemente está unido a él).
- `set` → variables de entorno: de ahí salen `USERNAME`, `USERDOMAIN` (dominio o WORKGROUP), `USERPROFILE` y `COMPUTERNAME`.
- `net localgroup` → grupos locales; `net localgroup administrators` → miembros del grupo de administradores locales (quién tiene admin en este equipo).
- `quser` → quién tiene sesión abierta y en qué estado (`Active` = conectado, `Disc` = desconectado pero la sesión sigue viva).
- `tasklist` → procesos en ejecución; interesante para ver procesos de otros usuarios o servicios inusuales.
- `reg query ...Uninstall` → software instalado en el equipo: se anota nombre y versión para buscar vulnerabilidades conocidas (VLC, 7-Zip, etc. viejos).

Privilegios que abren la puerta a la escalada (los más interesantes de mirar con `whoami /all`):

- `SeImpersonatePrivilege` → un proceso puede hacerse pasar por el contexto de seguridad de otro usuario **después de autenticar**. Es el que usan los ataques "potato" (JuicyPotato, SweetPotato...).
- `SeAssignPrimaryTokenPrivilege` → permite asignar el token principal de otro usuario a un proceso nuevo. Se usa **junto a** `SeImpersonatePrivilege`.
- `SeBackupPrivilege` → lee cualquier archivo ignorando sus permisos. Sirve para volcar `SAM` y `SYSTEM` (y crackear las contraseñas localmente).
- `SeRestorePrivilege` → escribe en cualquier archivo o clave de registro ignorando permisos: sobrescribir ficheros críticos o claves para ganar SYSTEM.
- `SeDebugPrivilege` → adjuntar un depurador a cualquier proceso: volcar la memoria de **LSASS** (credenciales) o inyectar código en procesos privilegiados.
- `SeMachineAccountPrivilege` → crear cuentas de equipo en el dominio.

## runas

Con esas credenciales ejecutamos un comando elevado:

```
runas /user:privesc\notadmin cmd.exe
```

## 11. Leer ficheros y moverse por directorios en Windows

Desde `cmd` o PowerShell (no hay `cat`/`ls` de Linux) — usado en **Restablecer** para leer `user.txt` y `root.txt`:

```
type archivo.txt                              # equivalente a cat
type "C:\Users\administrator\Desktop\root.txt" # con ruta y espacios: entre comillas
dir                                           # equivalente a ls
cd C:\Users
cd Desktop
```

Ejemplo real:

```powershell
C:\Users\Administrator\Desktop>type root.txt
THM{RE_SET_AND_DELEGATE}
```

- Con espacios en la ruta hay que envolverla entre comillas dobles, si no `type` interpreta cada palabra como un argumento distinto.
- El equivalente en la shell de **evil-winrm** es el mismo `type`, porque ejecuta comandos de Windows.
