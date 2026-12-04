# Evil-WinRM — acceso por WinRM

Conexión a máquinas Windows por WinRM con evil-winrm, incluida subida y bajada de archivos.

## 10. Acceso por WinRM

```
evil-winrm -i <IP_o_dominio> -u <usuario> -p '<contraseña>'
```

Dentro de la sesión:

```
upload archivo.exe      # sube a la máquina remota
download archivo.txt    # baja el archivo
```

**Desde Evil-WinRM:**

```
upload /home/kali/ruta/archivo.exe
download C:\Users\<usuario>\archivo.txt
```

## 10. Acceso como administrador

Con contraseña:

```
evil-winrm -i <IP_o_dominio> -u Administrador -p '<contraseña>'
```
