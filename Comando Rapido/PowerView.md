# PowerView — enumeración del dominio

Enumeración del dominio con PowerView (PowerSploit), sin necesitar el módulo RSAT.

## 13. Enumeración con PowerView

PowerView es otro módulo (PowerSploit), **distinto** del ActiveDirectory de `PowerShell ActiveDirectory.md`: hay que importarlo primero desde el script `PowerView.ps1`.

**Usuarios y grupos:**

```
Get-DomainUser                    # todos los usuarios del dominio
Get-DomainUser -Identity <usuario>          # datos de uno concreto
Get-DomainGroup                   # todos los grupos
Get-DomainGroup "*admin*"         # búsqueda con comodines (wildcard)
```

- `Get-DomainGroup "*admin*"` → busca grupos cuyo nombre contenga "admin": `Domain Admins`, `Enterprise Admins`, `Administrator`... — el objetivo típico.
- Funciona igual que `Get-ADGroup -Filter *` pero sin necesitar el módulo RSAT.

**Contar resultados sin contar a mano** (sirve con cualquiera de los comandos):

```
Get-DomainComputer | Measure-Object | Select Count    # nº de cuentas de computadora
Get-DomainGroup    | Measure-Object | Select Count    # nº de grupos
Get-DomainUser     | Measure-Object | Select Count    # nº de usuarios
Get-DomainGroup "*admin*" | Measure-Object | Select Count   # nº de grupos con "admin" en el nombre
```

**Computadoras:**

```
Get-DomainComputer
Get-NetComputer                   # nombre antiguo de Get-DomainComputer (PowerView viejo)
```

- Lista las máquinas del dominio (nombre, IP, SO). `Get-NetComputer` es lo mismo en versiones antiguas de PowerView: si uno no existe, prueba con el otro.

> `net user /domain` (en `Net.md`) y `Get-ADDefaultDomainPasswordPolicy` (en `PowerShell ActiveDirectory.md`) son la versión "sin herramientas extra": van en cmd y en el módulo oficial de RSAT, sin importar ningún script.
