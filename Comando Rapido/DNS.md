# DNS — consultas con dig, nslookup y host

Consultas DNS básicas desde la terminal.

## 5. Consultas DNS básicas

Cuando el `nmap` muestra el puerto 53 (`ISC BIND`, como en **Interceptor**) o la sala menciona un dominio:

```
dig <dominio>                 # respuesta completa
dig <dominio> +short          # solo la IP
dig <dominio> @<IP_DNS>       # contra el servidor DNS de la máquina
nslookup <dominio>            # versión simple (también en Windows)
host <dominio>                # una línea por registro
```

- Registro interesante: `dig <dominio> ANY +short` (todos los registros que el servidor quiera listar).
- Zonas invertidas: `dig -x <IP>` (qué nombre corresponde a esa IP).
