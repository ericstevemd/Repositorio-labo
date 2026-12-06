# Comando Rápido — índice por herramienta

Un archivo por herramienta. Busca la categoría y abre la herramienta directamente.

## Reconocimiento y escaneo

| Herramienta | Uso |
| --- | --- |
| `Nmap.md` | Escaneo de puertos, versiones y scripts |
| `Whatweb.md` | Identificar servidor, CMS y versiones |
| `DNS.md` | `dig`, `nslookup`, `host` |
| `Enum4linux-ng.md` | Enumeración automática Linux/AD |

## Enumeración web

| Herramienta | Uso |
| --- | --- |
| `Linux (bash).md` | `/etc/hosts` (acceder a dominios locales) |
| `Gobuster.md` | Directorios y archivos |
| `Ffuf.md` | Fuzzing rápido de rutas |
| `Wfuzz.md` | Fuzzing con filtro por tamaño/peso |
| `Curl.md` | Peticiones, cabeceras, parámetros, SSRF, bucles de API |
| `CeWL.md` | Wordlist a partir de la web objetivo |
| `Wordlists.md` | Rutas de diccionarios (SecLists, dirb, rockyou) |
| `Wpscan.md` | Usuarios y contraseñas de WordPress |
| `Searchsploit.md` | Buscar exploits (CVE/plugin) |
| `SQLmap.md` | Inyección SQL y volcado de bases de datos |

## Fuerza bruta y crackeo

| Herramienta | Uso |
| --- | --- |
| `Hydra.md` | Fuerza bruta SSH y formularios web |
| `John the Ripper.md` | Crackear hashes (`*2john`, `--show`) |
| `Hashcat.md` | Crackear hashes con GPU (modos 5600, 18200…) |
| `Kerbrute.md` | Enumerar usuarios Kerberos (AS-REP) |

## SMB y Active Directory

| Herramienta | Uso |
| --- | --- |
| `Smbclient.md` | Listar y entrar a shares (`ls`, `get`, `put`) |
| `Netexec.md` | Enumeración con credenciales (SMB/LDAP) |
| `Rpcclient.md` | RID cycling, info sin credenciales |
| `Ldapsearch.md` | Consultas LDAP |
| `Impacket.md` | GetNPUsers, GetUserSPNs, secretsdump, psexec, wmiexec… |
| `Responder.md` | Capturar hashes NTLMv2 en la red |
| `PowerShell ActiveDirectory.md` | Cmdlets AD desde PowerShell |
| `PowerView.md` | Enumeración AD con PowerView |
| `Mimikatz.md` | Volcar credenciales (sekurlsa, lsadump) |

## Windows

| Herramienta | Uso |
| --- | --- |
| `Windows (cmd).md` | Enumeración y privilegios del token |
| `Net.md` | `net user`, `net group`, `net use`, cambiar contraseñas |
| `Reg.md` | Leer/editar el registro (`reg query`, `reg save`) |
| `Wmic.md` | Servicios, procesos y tareas con wmic |
| `Sc.md` | Servicios (`sc query`, `sc create`) |
| `Icacls.md` | Permisos de archivos |
| `Certutil.md` | Transferir/descargar archivos |
| `Evil-WinRM.md` | Shell WinRM con subida/bajada |
| `Xfreerdp.md` | Escritorio remoto (RDP) |
| `JuicyPotato.md` | Privilegio SeImpersonatePrivilege |
| `PetitPotam.md` | Coerción NTLM (PetitPotam/PetitPotato) |

## Shells y payloads

| Herramienta | Uso |
| --- | --- |
| `Netcat.md` | Escucha (`nc -lvnp`) |
| `Reverse shells.md` | Payloads bash/python/URL-encoded + shell interactiva |
| `Reverse shell Node.js.md` | Payloads para apps Node.js/Express |
| `Msfvenom.md` | Generar payloads (exe, servicio, etc.) |
| `Penelope.md` | Handler de reverse shells con post-explotación |

## Conexión y transferencia

| Herramienta | Uso |
| --- | --- |
| `SSH.md` | Conexión y copia con scp |
| `FTP.md` | Acceso anónimo y transferencias |
| `Telnet.md` | Banners y servicios manuales |
| `Wget.md` | Descargar archivos desde la víctima |
| `Python.md` | `pty`, servidor HTTP local |
| `Zip y tar.md` | Comprimir/descomprimir + wildcard injection |

## Escalada de privilegios Linux

| Herramienta | Uso |
| --- | --- |
| `Sudo y su.md` | `sudo -l`, GTFOBins, PATH hijack, reutilización de `su` |
| `NFS.md` | Shares, `/etc/exports`, montaje y escalada `no_root_squash` |
| `PrivEsc Linux Kernel.md` | Exploit de kernel (Dirty COW, overlayfs…) + abuso de sudo y SUID |
| `Find.md` | Binarios SUID y recogida de banderas |
| `Cron.md` | Cron writable y scripts SUID |
| `Pspy.md` | Ver procesos en segundo plano |
| `Mysql.md` | Consultas y escape a shell |
| `Fail2ban-client.md` | Abuso de fail2ban-client |

## Esteganografía

| Herramienta | Uso |
| --- | --- |
| `Steghide.md` | Ocultar/extraer con contraseña |
| `Stegcracker.md` | Romper la contraseña de un stego |
