# Kerbrute — enumerar usuarios de dominio

Enumeración de usuarios de un dominio por Kerberos con kerbrute.

## 6. Enumerar usuarios de dominio (Kerberos)

```
kerbrute userenum -d <dominio>.thl --dc <IP> /home/kali/SecLists/Usernames/xato-net-10-million-usernames-dup.txt -o valid_users.txt
```

- `--dc` → controlador de dominio.
- `-o` → archivo con los usuarios válidos encontrados.
- Descarga de kerbrute (binarios para Linux/Windows/Mac): <https://github.com/ropnop/kerbrute/releases>
