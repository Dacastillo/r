# Scripts de utilidad del repositorio

## w_i.sh — Iniciar sincronización con Git

Script para actualizar el repositorio desde el remoto.

```bash
bash scripts/w_i.sh
```

**Implementación interna:**
```bash
#!/bin/bash
git fetch
git pull
```

## w_o.sh — Confirmar y subir cambios

Script para confirmar cambios locales y subirlos al repositorio remoto.

```bash
bash scripts/w_o.sh
```

**Implementación interna:**
```bash
#!/bin/bash
git add .
git commit -m "Hecho con Script"
git push
```

> **Nota:** El mensaje de commit "Hecho con Script" es genérico. Se recomienda personalizar el mensaje antes de confirmar:
> ```bash
> git add .
> git commit -m "Descripción específica de los cambios"
> git push
> ```

## Flujo de trabajo recomendado

```bash
# Antes de empezar a trabajar
bash scripts/w_i.sh

# Después de hacer cambios
git add archivos_modificados
git commit -m "Descripción clara y concisa"
git push

# O usar el script (con mensaje personalizado)
bash scripts/w_o.sh
```
