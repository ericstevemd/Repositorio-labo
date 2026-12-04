# Rpcclient — enumeración de usuarios con RID cycling

Enumeración de usuarios de Active Directory con rpcclient sin credenciales.

## 9. Enumeración de usuarios con rpcclient (RID cycling)

Sesión interactiva sin credenciales:

```
rpcclient -U "" -N <IP>
```

Dentro del `rpcclient:` se puede ir probando RIDs a mano (`queryuser 500`, `queryuser 501`...), o recorrer un rango con un bucle:

```
for i in $(seq 500 2000); do echo "queryuser $i" | rpcclient -U "" -N <IP> 2>/dev/null | grep -i "User Name"; done
```

- Cada usuario de Active Directory tiene un RID; el primero de un dominio siempre es `500` (Administrator).
- `2>/dev/null` descarta los RIDs que no existen y el `grep -i "User Name"` deja solo los nombres válidos.
