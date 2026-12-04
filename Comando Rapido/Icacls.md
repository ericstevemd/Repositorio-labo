# Icacls — permisos de archivos en Windows

Revisión de permisos de ficheros y directorios con icacls.

## 5. Servicios: cuentas, estado y rutas débiles

Servicios con rutas débiles:

```
icacls <archivo.bat>
```

Otra vía: el directorio del servicio es **escritable por el usuario** (`icacls` lo confirma con `(W)`), así que sobrescribimos el binario directamente.

## 5. Revisión de permisos de archivos

Comprobamos quién puede modificar un archivo antes de atacarlo:

```
icacls cleanup.bat
```
