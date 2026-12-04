# John the Ripper — crackeo de hashes

Crackeo de hashes con John the Ripper y conversores `*2john`.

## Crackeo de hashes con John the Ripper

**Archivos ZIP:**

```
zip2john documentos.zip > zip.hash
john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash
```

**Documento Office cifrado** (el hash se extrae con `office2john`):

```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

**Hash suelto con formato indicado** (MD5, por ejemplo de una cookie):

```
john --format=raw-md5 hashes.txt
```

**Hash NetNTLMv2** (capturado con Responder, formato `<usuario>::<DOMINIO>:<challenge>:<hash>`):

```
john --format=netntlmv2 netntlmv2.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

- La respuesta sale al final del hash: `...: contraseña_en_claro`.
- Antes de rockyou prueba candidatos baratos: contraseñas que ya tengas de otros ficheros o variantes del nombre del usuario (`Scann3r!`, `svc_scanner`...).

**Hash AS-REP** (de `GetNPUsers`, empieza por `$krb5asrep$`):

```
john --format=krb5asrep asrep.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

**Clave privada SSH (`ssh2john`)** (como en **GOIKO**):

```
ssh2john id_rsa > hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

- Convierte una clave privada SSH en un hash que John entiende; si la clave está protegida por passphrase, este es el camino para crackearla.

**Vault KeePass (`.kdbx`)** (como en **Monitor silencioso**):

```
keepass2john vault.kdbx > hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

- `keepass2john` convierte el vault a un hash que John entiende (sale como `KeePass [AES/Argon2 256/256]`).
- Si el `keepass2john` de la distro falla con KDBX4, usar el del repo jumbo de John: `~/john/run/keepass2john`.
- La master password descubre las entradas del vault, que suelen contener contraseñas de otros usuarios (p. ej. la de `root`).

**Ver la contraseña descubierta:**

```
john --show hash.txt
```

## Recuperar la contraseña de John si la pierde

```
john --wordlist=/usr/share/wordlists/rockyou.txt --rules hash.txt
```
