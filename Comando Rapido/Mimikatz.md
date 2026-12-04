# Mimikatz — volcado de credenciales

Volcado de hashes locales (SAM) y de credenciales en memoria (LSASS) con mimikatz; los ficheros `SAM`/`SYSTEM` se vuelcan con `reg save` (ver `Reg.md`).

## 3. Volcar el SAM y el SYSTEM (hashes locales)

Extraemos los hashes con mimikatz (los dos ficheros deben estar en la máquina local, no en la remota). Primero habilitamos los privilegios de depuración, sin eso mimikatz no puede hacer casi nada:

```
privilege::debug
```

- `privilege::debug` → activa `SeDebugPrivilege` en el token del proceso actual. **Requiere estar como administrador** (o SYSTEM); si sale `ERROR code 5` es que no tienes suficientes privilegios.
- Es el primer paso típico de mimikatz; sin él, comandos como `lsadump`, `sekurlsa` o `token::elevation` fallarían.
- Con los ficheros ya volcados, `lsadump::sam` los lee en local y no lo exige, pero es costumbre ejecutarlo igualmente (y hará falta para cualquier comando sobre el sistema vivo).

A continuación volcamos el SAM:

```
lsadump::sam /sam:"C:\Users\Administrator\Desktop\SAM" /system:"C:\Users\Administrator\Desktop\SYSTEM"
```

- `lsadump::sam` → descifra el SAM con las claves del SYSTEM y lista `usuario:RID:lmhash:nthash`.
- El hash NT (NTLM) **no necesita crackearse**: se puede usar directamente con Pass-the-Hash (`evil-winrm --hashes`, `xfreerdp /pth`).

Para bajar los ficheros a Kali: `download SAM` y `download SYSTEM` (desde mimikatz o desde evil-winrm).

## 4. Volcar credenciales con mimikatz (sekurlsa / lsadump)

Alternativa al volcado del SAM: en vez de sacar ficheros del registro, mimikatz lee directamente la memoria del proceso **LSASS**, que guarda las credenciales de las sesiones que se han logueado en la máquina. Requiere administrador.

```
privilege::debug
token::elevate
sekurlsa::logonpasswords
```

- `privilege::debug` → habilita `SeDebugPrivilege` para que mimikatz pueda leer y manipular la memoria de otros procesos. Es lo que hace falta para los volcados de LSASS (visto en la sección anterior).
- `token::elevate` → robamos el token de **SYSTEM** y seguimos ejecutándonos como la cuenta local más alta de Windows; así LSASS no nos cierra la puerta por privilegios de más nivel.
- `sekurlsa::logonpasswords` → lee las estructuras de credenciales de la memoria LSASS.

Resultado esperado: un volcado de **todas las sesiones de usuario** (actuales y recientes), incluidos nombres de usuario, dominios, hashes NTLM/SHA1 y cualquier contraseña de texto plano que LSASS haya guardado (típicamente de sesiones RDP, autologin o servicios con credenciales en claro con WDigest).

- Los hashes NTLM obtenidos sirven directamente para Pass-the-Hash, igual que los del SAM.
- Para forzar que salgan contraseñas en texto plano sin depender de la configuración de WDigest: `sekurlsa::wdigest` con `+` antes de la lista, o bien `sekurlsa::logonpasswords` tras modificar el registro `UseLogonCredential`.

Caché LSA de dominio (MSCacheV2), los hashes de inicio de sesión **fuera de línea** de un equipo unido a dominio:

```
lsadump::cache
```

- `lsadump::cache` → lee la caché LSA en disco (MSCacheV2). Esto nos da los secretos de inicio de sesión del usuario de dominio guardados para la autenticación sin conexión al DC.
- No hace falta contactar con el controlador de dominio: si el usuario se logueó en esta máquina, su hash está aquí (para crackearlo o para pasarlo a NTLMv1/v2). Para descifrarla necesita las claves bootkey, para eso se le puede pasar `/system` con el volcado de `HKLM\SYSTEM` (ver `Reg.md`).
