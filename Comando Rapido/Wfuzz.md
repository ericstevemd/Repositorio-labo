# Wfuzz — subdominios con cabecera Host

Enumeración de subdominios con wfuzz usando la cabecera Host.

## Subdominios (wfuzz con cabecera Host)

```
wfuzz -c \
  -w /home/kali/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
  -H "Host: FUZZ.<dominio>" \
  --hl 363 \
  http://<dominio>/
```

- `-c` → colorear la salida.
- `FUZZ` → marcador que se sustituye por cada palabra del diccionario.
- `--hl` / `--hh` / `--hw` → descartan respuestas con ese número de líneas, bytes o palabras (evita falsos positivos).
