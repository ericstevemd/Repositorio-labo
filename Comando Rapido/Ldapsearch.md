# Ldapsearch — enumeración LDAP anónima

Enumeración anónima del directorio con ldapsearch: contextos, cuentas y grupos del dominio.

## 8. Enumeración LDAP anónima

Ver el dominio y sus contextos:

```
ldapsearch -x -H ldap://<IP> -s 'base' namingcontexts
```

Salida típica: `namingContexts: DC=dominio,DC=thl`.

Consultas a nivel de árbol:

```
ldapsearch -x -H ldap://<IP> -b "DC=dominio,DC=thl" '(objectClass=*)'
```

Filtrar solo las cuentas de personas (usuarios):

```
ldapsearch -x -H ldap://<IP> -b "dc=dominio,dc=loc" "(objectClass=person)"
```

Listar todos los grupos del dominio:

```
ldapsearch -x -H ldap://<IP> -b "dc=dominio,dc=loc" "(objectClass=group)" cn member
```

Buscar un grupo concreto (por ejemplo `rduke`) y ver sus miembros:

```
ldapsearch -x -H ldap://<IP> -b "dc=dominio,dc=loc" "(cn=rduke)" cn member
```

- El filtro va entre comillas: `(objectClass=group)` = todos los grupos, `(cn=rduke)` = solo el grupo llamado rduke.
- `cn member` al final pide solo esos atributos (nombre y miembros), así la salida es mucho más limpia.
- Para ver en qué grupos está un usuario: `"(memberOf=CN=rduke,OU=Groups,DC=dominio,DC=loc)"` (la DN completa del grupo la da el comando anterior).

> **Interpretar la salida**: `result: 0 Success` solo significa que la consulta se ejecutó bien, **no** que exista el objeto. Si ves `numResponses: N` pero todas las líneas son `ref:` (referencias a otras particiones) y ninguna entrada `# dn: ...`, es que **no ha encontrado nada**. En ese caso lista los grupos reales con `(objectClass=group)` o busca por subcadena: `"(cn=*rduke*)"`.

> Si devuelve `LdapErr: DSID-0C0909AF ... a successful bind must be completed`, el servidor exige autenticación previa: hay que pasar credenciales con `-D usuario@dominio -W`.
