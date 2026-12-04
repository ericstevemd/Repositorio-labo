# Hashcat — crackeo de hashes

Crackeo de hashes con hashcat y sus modos numéricos.

## Hash NetNTLMv2

```
hashcat -m 5600 netntlmv2.hash /usr/share/wordlists/rockyou.txt
```

- hashcat → modo **`5600`**; john → formato **`netntlmv2`**.

## Hash AS-REP

```
hashcat -m 18200 asrep.hash /usr/share/wordlists/rockyou.txt
```

- hashcat → modo **`18200`**; john → formato **`krb5asrep`**.
