# Smbclient — listar y acceder a recursos SMB

Recursos compartidos por SMB con smbclient: listado anónimo, acceso a un recurso y transferencia de archivos.

## 2. Listar recursos compartidos sin credenciales

```
smbclient -L //<IP> -N
```

- `-N` → sin contraseña (acceso anónimo).

Recursos habituales en un controlador de dominio: `ADMIN$`, `C$`, `IPC$`, `NETLOGON`, `SYSVOL`. Un nombre raro (por ejemplo `drogas`) casi siempre es la vía de entrada.

## 3. Entrar a un recurso compartido

```
smbclient //<IP>/<recurso> -N
```

Dentro del `smb:`:

```
ls
get archivo.txt
put archivo.exe
mget *
exit
```

**Desde smbclient:**

```
get archivo.txt
put archivo.exe
```
