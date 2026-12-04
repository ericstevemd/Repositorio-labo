# PowerShell ActiveDirectory — enumeración del dominio

Enumeración de usuarios, grupos y máquinas del dominio con el módulo ActiveDirectory de PowerShell (RSAT).

## 12. Enumeración con PowerShell (módulo ActiveDirectory)

Preparar el módulo (RSAT):

```
Get-Module -ListAvailable ActiveDirectory    # ¿está instalado?
Import-Module ActiveDirectory                # cargarlo en la sesión actual
```

- Si `Get-Module -ListAvailable` no devuelve nada, el módulo no está: hay que instalarlo (`Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0`) o pedirlo al admin de la máquina.

**Usuarios:**

```
Get-ADUser -Filter *                          # todos los usuarios del dominio
Get-ADUser -Filter * | Select Name            # solo nombres
Get-ADUser -Identity Administrator -Properties LastLogonDate,MemberOf,Title,Description,PwdLastSet
```

- `-Filter *` → todos los objetos (equivalente a `net user /domain`, pero con más campos).
- `-Identity <samAccountName>` → un usuario concreto; `-Properties` añade atributos que por defecto no salen: `LastLogonDate` (¿cuándo se logueó?), `MemberOf` (grupos), `Title`/`Description` (a veces guardan contraseñas o pistas), `PwdLastSet` (edad de la contraseña).

**Grupos:**

```
Get-ADGroup -Filter *                # todos los grupos con sus datos
Get-ADGroup -Filter * | Select Name  # solo los nombres (listado limpio)
```

**Computadoras:**

```
Get-ADComputer -Filter * | Select Name, OperatingSystem
```

- Sacas todas las máquinas del dominio y su SO (para ver cuáles son Windows y cuáles servidores).

**Política de contraseñas del dominio:**

```
Get-ADDefaultDomainPasswordPolicy
```

- Equivalente a `nxc smb <IP> --pass-pol`: longitud mínima, complejidad, historial, lockout (cuántos fallos antes de bloquear) y edad.
