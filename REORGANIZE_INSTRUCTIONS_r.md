# Instrucciones de reorganización y documentación — `Dacastillo/r`

> **Destinatario:** Gestor de código autónomo (Claude Code, Copilot Workspace o similar)
> **Repositorio objetivo:** https://github.com/Dacastillo/r
> **Rama de trabajo:** crear rama `refactor/docs-and-structure` antes de hacer cualquier cambio; abrir PR hacia `master` al finalizar
> **Idioma de documentación:** español (mismo que el repo), con términos técnicos en inglés donde corresponda

---

## 0. Diagnóstico del estado actual

Leer todos los archivos del repositorio antes de ejecutar cualquier tarea. Registrar internamente lo siguiente:

| Elemento | Estado observado | Problema principal |
|---|---|---|
| `README.md` | Existe, mínimo | No describe proyectos, herramientas, ni cómo reproducir nada |
| `Abinitio/` | Carpeta de cálculos DFT/ab initio | Sin README; desconocemos qué códigos usa (GPAW, QE, ORCA, ABINIT…) |
| `Lammps/` | Carpeta de dinámica molecular | Sin README; sin separación entre inputs, outputs y scripts de análisis |
| `Latex/` | Documentos TeX de investigación | Sin README; ¿son borradores de papers, notas, reportes? |
| `Mathematica/` | Notebooks Wolfram Language | Sin README; posiblemente cálculos simbólicos de óptica cuántica |
| `Matlab/` | Scripts MATLAB | Sin README; posiblemente simulaciones numéricas |
| `Python/` | Scripts Python | Sin README; abarca análisis de datos, quantum computing, post-procesado |
| `SuperComp/` | Scripts de HPC | Sin README; no documenta el cluster ni el gestor de colas (SLURM/PBS) |
| `q` | Archivo sin extensión en raíz | Desconocido — leer y clasificar |
| `w_i.sh`, `w_o.sh` | Scripts en raíz | Sin documentación; probablemente watchers de compilación LaTeX |
| `.gitignore` | Probablemente ausente o mínimo | Datos de simulación y archivos auxiliares posiblemente versionados |

**Problema estructural central:** el repo está organizado por *herramienta* (Python, MATLAB, LAMMPS…), no por *proyecto de investigación*. Esto dificulta entender qué simulaciones pertenecen a qué paper o estudio. La estrategia recomendada es una **reorganización híbrida**: mantener las carpetas de herramienta como módulos, pero añadir una capa de navegación por proyecto mediante documentación cruzada y un índice maestro en `projects/README.md`.

---

## 1. Tarea previa obligatoria: auditoría completa del contenido

Antes de mover un solo archivo, ejecutar los siguientes comandos y guardar el resultado en `audit_log.txt` (no commitear este archivo):

```bash
# Árbol completo de archivos con tamaños
find . -not -path './.git/*' -type f | sort > audit_log.txt
du -sh */ >> audit_log.txt

# Extensiones presentes y su frecuencia
find . -not -path './.git/*' -type f | sed 's/.*\.//' | sort | uniq -c | sort -rn >> audit_log.txt

# Contenido del archivo misterioso 'q'
echo "=== ARCHIVO q ===" >> audit_log.txt
cat q >> audit_log.txt

# Propósito de los scripts de raíz
echo "=== w_i.sh ===" >> audit_log.txt && cat w_i.sh >> audit_log.txt
echo "=== w_o.sh ===" >> audit_log.txt && cat w_o.sh >> audit_log.txt

# Cabeceras de scripts Python (inferir propósito)
for f in $(find Python/ -name "*.py" 2>/dev/null); do
  echo "=== $f ===" >> audit_log.txt
  head -25 "$f" >> audit_log.txt
done

# Estructura y primeras líneas de inputs LAMMPS
for f in $(find Lammps/ -name "*.in" 2>/dev/null); do
  echo "=== $f ===" >> audit_log.txt
  head -40 "$f" >> audit_log.txt
done

# Títulos de notebooks Mathematica (metadatos internos)
grep -r "\"Title\"\|\"FileName\"\|NotebookFileName" Mathematica/ >> audit_log.txt 2>/dev/null

# Primera línea de comentario de scripts MATLAB
for f in $(find Matlab/ -name "*.m" 2>/dev/null); do
  echo "=== $f ===" >> audit_log.txt
  head -8 "$f" >> audit_log.txt
done

# Archivos en Abinitio (identificar código DFT)
find Abinitio/ -type f >> audit_log.txt 2>/dev/null

# Scripts de SuperComp (identificar gestor de colas)
for f in $(find SuperComp/ -type f 2>/dev/null); do
  echo "=== $f ===" >> audit_log.txt
  cat "$f" >> audit_log.txt
done

# Archivos grandes que podrían ser problemáticos para git
echo "=== ARCHIVOS > 5MB ===" >> audit_log.txt
find . -not -path './.git/*' -size +5M -exec ls -lh {} \; >> audit_log.txt
```

Leer `audit_log.txt` completo antes de continuar. Todas las secciones siguientes dependen de lo que se encuentre aquí.

---

## 2. Reorganización de estructura

### 2.1 Nueva estructura de directorios propuesta

La estructura objetivo es la siguiente. Crear todos los directorios vacíos con `mkdir -p`:

```
r/
├── projects/                    ← NUEVA: índice de proyectos de investigación
│   └── README.md
├── abinitio/                    ← renombrado (minúsculas, convención Unix)
│   ├── README.md
│   ├── gpaw/                    ← si hay scripts de GPAW (crear solo si aplica)
│   ├── quantum-espresso/        ← si hay inputs pw.x/ph.x (crear solo si aplica)
│   ├── orca/                    ← si hay inputs .inp de ORCA (crear solo si aplica)
│   └── [otros-codigos]/
├── lammps/                      ← renombrado
│   ├── README.md
│   ├── inputs/                  ← archivos .in de configuración de simulación
│   ├── potentials/              ← archivos de potencial (.eam, .tersoff, .sw, etc.)
│   ├── data/                    ← estructuras iniciales (.data, .xyz, .lammps)
│   └── analysis/                ← scripts de post-procesado (leer dumps)
├── latex/                       ← renombrado
│   ├── README.md
│   └── [subcarpetas-por-documento]/
├── mathematica/                 ← renombrado
│   ├── README.md
│   └── [notebooks .nb por tema]
├── matlab/                      ← renombrado
│   ├── README.md
│   └── [scripts .m por tema]
├── python/                      ← renombrado
│   ├── README.md
│   ├── analysis/                ← post-procesado de MD y DFT
│   ├── quantum/                 ← óptica/información cuántica
│   └── utils/                   ← funciones auxiliares compartidas
├── hpc/                         ← renombrado desde SuperComp
│   ├── README.md
│   └── [scripts .sh/.slurm/.pbs]
├── scripts/                     ← scripts de utilidad del repo
│   ├── README.md
│   ├── w_i.sh
│   ├── w_o.sh
│   └── [q renombrado]
└── assets/                      ← recursos compartidos entre proyectos
    ├── figures/
    ├── bibliography/
    └── data/
```

> **Sobre el renombrado de carpetas con mayúsculas:** en Linux, `git mv Abinitio abinitio` puede requerir dos pasos para evitar conflictos:
> ```bash
> git mv Abinitio abinitio_tmp
> git mv abinitio_tmp abinitio
> ```
> Aplicar este patrón para: `Lammps`, `Latex`, `Mathematica`, `Matlab`, `Python`, `SuperComp`.

### 2.2 Clasificar y mover el archivo `q`

Leer el contenido del archivo `q`. Según lo encontrado, renombrarlo y moverlo:

| Contenido encontrado | Acción |
|---|---|
| Líneas `#!/bin/bash` o comandos shell | `git mv q scripts/q.sh` |
| Código Python | `git mv q python/utils/scratch.py` |
| Texto plano / notas | `git mv q projects/notas.md` (convertir a Markdown) |
| Directivas `#SBATCH` o `#PBS` | `git mv q hpc/q.sh` |
| Lista de comandos git | `git mv q scripts/git-helpers.sh` |

### 2.3 Reorganización interna de `lammps/`

Dentro de la carpeta `lammps/`, identificar los tipos de archivo y moverlos a las subcarpetas correspondientes:

```bash
# Inputs de simulación
for f in $(find lammps/ -maxdepth 2 -name "*.in"); do git mv "$f" lammps/inputs/; done

# Potenciales interatómicos (buscar por extensión y nombre)
for ext in eam tersoff sw reax lj meam; do
  find lammps/ -maxdepth 2 -name "*.$ext" -exec git mv {} lammps/potentials/ \;
done
# También buscar por nombre (algunos no tienen extensión estándar)
find lammps/ -maxdepth 2 \( -name "*.forcefield" -o -name "*.params" \) \
  -exec git mv {} lammps/potentials/ \;

# Estructuras iniciales
for ext in data xyz lammps; do
  find lammps/ -maxdepth 2 -name "*.$ext" -exec git mv {} lammps/data/ \;
done

# Scripts de análisis (Python o MATLAB dentro de la carpeta LAMMPS)
find lammps/ -maxdepth 2 -name "*.py" -exec git mv {} lammps/analysis/ \;
find lammps/ -maxdepth 2 -name "*.m"  -exec git mv {} lammps/analysis/ \;
```

> **Precaución:** si dentro de `Lammps/` ya hay subcarpetas por sistema (p.ej. `graphene/`, `hBN/`, `heterostructure/`), **mantener esa estructura** y solo añadir el `README.md`. No aplanar lo que ya esté bien organizado por proyecto.

> Después de mover, verificar que ningún archivo `.in` referencia potenciales o data files por path relativo que ya no sea válido:
> ```bash
> grep -r "read_data\|pair_coeff\|include" lammps/inputs/
> ```
> Actualizar todos los paths encontrados en el mismo commit.

### 2.4 Reorganización interna de `abinitio/`

Identificar el o los códigos DFT presentes:

```bash
# GPAW (scripts Python con calculadora GPAW)
grep -rl "from gpaw\|import gpaw\|GPAW(" abinitio/

# Quantum Espresso (inputs pw.x: contienen namelists Fortran)
grep -rl "&control\|&system\|&electrons\|pw\.x\|K_POINTS" abinitio/

# ORCA (inputs con bloques % y palabras clave de método)
grep -rl "! \|%pal\|%maxcore\|\*xyz\|\*int\|! B3LYP\|! PBE" abinitio/

# ABINIT
grep -rl "acell\|rprim\|natom\|ntypat\|ecut " abinitio/

# VASP
find abinitio/ -name "INCAR" -o -name "POSCAR" -o -name "KPOINTS" -o -name "POTCAR"
```

Crear una subcarpeta por cada código encontrado y mover con `git mv`.

### 2.5 Reorganización interna de `python/`

Clasificar los scripts Python por función usando grep sobre sus imports:

```bash
# → python/quantum/ (información y óptica cuántica)
grep -rl "qiskit\|qutip\|pennylane\|cirq\|strawberry" python/

# → python/analysis/ (post-procesado de MD)
grep -rl "ovito\|MDAnalysis\|lammps\|dump\|thermo_style" python/

# → python/analysis/ (post-procesado de DFT)
grep -rl "ase\|pymatgen\|abipy\|gpaw\|espresso\|aiida" python/

# → python/utils/ (funciones genéricas: los que no caen en las categorías anteriores)
# Determinar manualmente tras leer los archivos restantes
```

### 2.6 Reorganización interna de `hpc/`

Identificar el gestor de colas:

```bash
grep -rl "#SBATCH" hpc/   # → SLURM
grep -rl "#PBS"    hpc/   # → PBS/Torque
grep -rl "#\$ -"   hpc/   # → SGE/UGE
```

Si hay más de un gestor, crear subcarpetas `hpc/slurm/` y `hpc/pbs/`. En los scripts, verificar y documentar:
- Nombre del clúster objetivo (buscar en `#SBATCH --partition=` o `#PBS -q`)
- Módulos cargados (`module load ...`)
- Tiempos de wall, nodos y cores solicitados

---

## 3. Documentación — READMEs

### 3.1 `README.md` raíz (reemplazar el actual)

```markdown
# Código de Investigación — Daniel Castillo-Castro

Repositorio de programación científica para investigación en
**simulación computacional de nanomateriales**, **óptica cuántica** e
**información cuántica**.

El repo está organizado por herramienta de simulación.
Para una vista por proyecto de investigación, ver [`projects/README.md`](projects/README.md).

## Herramientas y carpetas

| Carpeta | Herramienta | Uso principal |
|---------|-------------|---------------|
| [`abinitio/`](abinitio/) | GPAW · Quantum Espresso · ORCA | Cálculos DFT de estructura electrónica |
| [`lammps/`](lammps/) | LAMMPS | Dinámica molecular clásica y reactiva |
| [`latex/`](latex/) | LaTeX | Documentos de investigación y reportes |
| [`mathematica/`](mathematica/) | Wolfram Language | Cálculo simbólico, óptica cuántica |
| [`matlab/`](matlab/) | MATLAB | Simulaciones numéricas y visualización |
| [`python/`](python/) | Python | Análisis de datos, quantum computing, post-procesado |
| [`hpc/`](hpc/) | SLURM / PBS | Scripts de envío a clúster de supercómputo |

## Inicio rápido

\`\`\`bash
git clone https://github.com/Dacastillo/r.git
cd r

# Instalar dependencias Python
pip install -r requirements.txt

# Ver índice de proyectos activos
cat projects/README.md
\`\`\`

## Lenguajes

TeX · Python · Wolfram Language · MATLAB · Shell · HTML

## Autor

Daniel Castillo-Castro · [dacastillo.github.io](http://dacastillo.github.io) · Santiago, Chile
```

### 3.2 `projects/README.md` — Índice maestro por proyecto

Este es el archivo de mayor valor del repo. Construirlo leyendo todos los archivos e infiriendo a qué estudio/paper pertenece cada uno. Plantilla:

```markdown
# Índice de proyectos de investigación

Mapa entre proyectos científicos y los archivos concretos en cada herramienta.

---

## Proyecto: [COMPLETAR — inferir del contenido de los archivos]

**Estado:** [En curso / Publicado / Archivado]
**Área:** [DFT / MD / Quantum / Electrochemistry / …]
**Descripción breve:** [1–2 oraciones]
**Publicación:** [DOI o "en preparación"]

| Herramienta | Archivo(s) | Propósito |
|-------------|-----------|-----------|
| LAMMPS | `lammps/inputs/[archivo].in` | Simulación de [sistema] |
| Python | `python/analysis/[script].py` | Post-procesado de trayectorias |
| LaTeX | `latex/[carpeta]/main.tex` | Redacción del paper |
| HPC | `hpc/[script].sh` | Envío al clúster |

---

## Proyecto: [COMPLETAR]

…

---

## Archivos sin proyecto asignado

Scripts y notebooks que aún no están vinculados a un proyecto activo:

| Archivo | Descripción inferida |
|---------|---------------------|
| [COMPLETAR] | [descripción] |
```

### 3.3 `abinitio/README.md`

```markdown
# Cálculos Ab Initio (DFT)

## Códigos utilizados

- **[COMPLETAR: GPAW / Quantum Espresso / ORCA / ABINIT]**

## Estructura

\`\`\`
abinitio/
├── gpaw/              # Calculadora GPAW (Python)
├── quantum-espresso/  # Inputs pw.x, ph.x, pp.x
├── orca/              # Inputs .inp de ORCA
└── [otros]/
\`\`\`

## Sistemas estudiados

[COMPLETAR: materiales, geometrías (monolayer, bulk, slab), periodicidad]

## Parámetros de convergencia típicos

[COMPLETAR: energía de corte, k-points (Monkhorst-Pack), funcional XC, tolerancias SCF]

## Dependencias

\`\`\`bash
# GPAW
pip install gpaw
gpaw install-data /ruta/a/datos/gpaw

# ASE (manejo de estructuras)
pip install ase

# pymatgen (análisis de outputs)
pip install pymatgen
\`\`\`

## Cómo ejecutar un cálculo típico

\`\`\`bash
# GPAW
python abinitio/gpaw/[script].py

# Quantum Espresso
mpirun -np 8 pw.x < abinitio/quantum-espresso/[input].in > [output].out

# En clúster
sbatch hpc/[job_dft].sh
\`\`\`
```

### 3.4 `lammps/README.md`

```markdown
# Simulaciones de Dinámica Molecular — LAMMPS

## Sistemas simulados

[COMPLETAR: inferir de los archivos .in — p.ej. grafeno/hBN bajo deformación,
heterostructuras vdW, nanoclusters metálicos, electrolitos, etc.]

## Estructura

\`\`\`
lammps/
├── inputs/      # Archivos .in de configuración de simulación
├── potentials/  # Potenciales interatómicos
├── data/        # Estructuras iniciales (.data, .xyz)
└── analysis/    # Scripts de post-procesado de dumps
\`\`\`

## Potenciales utilizados

| Archivo | Tipo | Sistema | Referencia bibliográfica |
|---------|------|---------|--------------------------|
| [COMPLETAR] | | | |

## Cómo ejecutar

\`\`\`bash
# Serial
lammps -in inputs/[simulacion].in

# Paralelo (MPI)
mpirun -np 8 lammps -in inputs/[simulacion].in

# En clúster
sbatch hpc/lammps_job.sh
\`\`\`

## Post-procesado

\`\`\`bash
# Análisis de trayectoria con OVITO (Python API)
python lammps/analysis/[script].py

# Cálculo de propiedades estructurales
python python/analysis/[script].py --dump lammps/[dump_file]
\`\`\`

## Versión de LAMMPS requerida

[COMPLETAR: inferir de los comandos usados en los .in — p.ej. si usa
`pair_style allegro` necesita LAMMPS ≥ 2023; si usa `fix nvt` es compatible
con cualquier versión moderna]
```

### 3.5 `python/README.md`

```markdown
# Scripts Python

## Organización

\`\`\`
python/
├── analysis/   # Post-procesado de simulaciones MD y DFT
├── quantum/    # Información y óptica cuántica (Qiskit, QuTiP, etc.)
└── utils/      # Funciones auxiliares compartidas entre scripts
\`\`\`

## Instalación de dependencias

\`\`\`bash
# Crear entorno
conda create -n research python=3.11
conda activate research

# Instalar
pip install -r requirements.txt
\`\`\`

## Descripción de scripts

[COMPLETAR tras auditoría — tabla con nombre → propósito → inputs → outputs]

| Script | Propósito | Inputs necesarios | Outputs generados |
|--------|-----------|-------------------|-------------------|
| [COMPLETAR] | | | |

## Dependencias por módulo

- `analysis/` requiere: `numpy`, `scipy`, `matplotlib`, `ase`, `ovito` o `MDAnalysis`
- `quantum/` requiere: `qiskit`, `qutip`, `numpy`
- `utils/` requiere: solo librería estándar + `numpy`
```

### 3.6 `mathematica/README.md`

```markdown
# Notebooks Wolfram Mathematica

## Descripción general

[COMPLETAR: inferir de los títulos y celdas de los .nb]

Contenido probable basado en la línea de investigación:
- Álgebra de operadores cuánticos (conmutadores, anti-conmutadores)
- Funciones de cuasiprobabilidad (Wigner, Husimi)
- Cálculo de estados coherentes, comprimidos (squeezed)
- Perturbación de sistemas cuánticos abiertos (ecuación de Lindblad)

## Versión de Mathematica requerida

[COMPLETAR: buscar en los .nb el campo `"RuleDelayed"` en los metadatos
o inferir por el uso de `Association` (≥v10), `Dataset` (≥v10),
`ResourceFunction` (≥v12)]

## Alternativa open-source

Algunos notebooks pueden ejecutarse en **Wolfram Engine** (gratuito):
\`\`\`bash
wolframscript -file notebook.wl
\`\`\`
O reimplementarse con **SymPy** para cálculo simbólico en Python.

## Lista de notebooks

| Archivo | Tema | Descripción |
|---------|------|-------------|
| [COMPLETAR] | | |
```

### 3.7 `matlab/README.md`

```markdown
# Scripts MATLAB

## Descripción

[COMPLETAR: inferir de los comentarios en los .m]

## Versión y toolboxes requeridos

[COMPLETAR: identificar toolboxes buscando funciones de toolbox en los scripts,
p.ej. `fft` → Signal Processing, `fmincon` → Optimization, `eig` → básico]

## Lista de scripts

| Script | Propósito | Inputs | Outputs |
|--------|-----------|--------|---------|
| [COMPLETAR] | | | |

## Alternativa open-source

Scripts numéricos básicos son compatibles con **GNU Octave**.
Para verificar compatibilidad:
\`\`\`bash
octave --norc [script].m
\`\`\`
```

### 3.8 `hpc/README.md`

```markdown
# Scripts de Supercómputo (HPC)

## Clúster objetivo

[COMPLETAR: nombre del clúster e institución — inferir de comentarios en los scripts
o de las particiones solicitadas (`#SBATCH --partition=`)]

## Gestor de colas: [SLURM / PBS — COMPLETAR]

## Scripts disponibles

| Script | Trabajo que lanza | Nodos | Cores/nodo | Memoria | Tiempo máx |
|--------|-------------------|-------|------------|---------|------------|
| [COMPLETAR] | | | | | |

## Módulos de entorno requeridos

\`\`\`bash
# Copiar de los `module load` encontrados en los scripts:
module load [COMPLETAR]
\`\`\`

## Workflow típico

\`\`\`bash
# 1. Preparar inputs en local
# 2. Copiar al clúster
rsync -avz lammps/inputs/ usuario@cluster:/ruta/trabajo/

# 3. Enviar trabajo
sbatch hpc/[script].sh         # SLURM
# o
qsub hpc/[script].pbs          # PBS

# 4. Monitorear
squeue -u $USER                 # SLURM
qstat -u $USER                  # PBS

# 5. Recuperar resultados
rsync -avz usuario@cluster:/ruta/trabajo/outputs/ lammps/outputs/
\`\`\`
```

### 3.9 `latex/README.md`

```markdown
# Documentos LaTeX

## Contenido

[COMPLETAR: ¿borradores de papers? ¿reportes de grupo? ¿tesis?
Inferir de `\title{}`, `\documentclass{}`, `\journal{}` en los .tex]

## Lista de documentos

| Carpeta | Tipo | Título/Descripción | Estado |
|---------|------|--------------------|--------|
| [COMPLETAR] | Paper / Reporte / Nota | | En curso / Enviado / Publicado |

## Compilación

\`\`\`bash
cd latex/[nombre-documento]/
latexmk -pdf main.tex        # compilación estándar
latexmk -xelatex main.tex    # si usa fuentes del sistema
latexmk -C                   # limpiar auxiliares
\`\`\`

## Clases y plantillas utilizadas

[COMPLETAR: inferir de `\documentclass{}` en los .tex]
- `revtex4-2` → APS (PRL, PRB, PRA…)
- `elsarticle` → Elsevier
- `article` → genérico
```

### 3.10 `scripts/README.md`

Leer `w_i.sh` y `w_o.sh` antes de completar:

```markdown
# Scripts de utilidad del repositorio

## w_i.sh — Iniciar compilación LaTeX continua

Lanza una compilación automática que se re-ejecuta al guardar el .tex.

\`\`\`bash
bash scripts/w_i.sh [archivo.tex]
\`\`\`

Implementación interna: [COMPLETAR tras leer — probablemente
`latexmk -pvc -pdf` o un loop con `inotifywait`]

## w_o.sh — Detener compilación continua

\`\`\`bash
bash scripts/w_o.sh
\`\`\`

Implementación interna: [COMPLETAR — probablemente `pkill latexmk`
o elimina el archivo PID generado por w_i.sh]

## [nombre del archivo q renombrado]

[COMPLETAR tras clasificar el archivo q]

\`\`\`bash
bash scripts/[nombre].sh [argumentos]
\`\`\`
```

---

## 4. Limpieza y configuración

### 4.1 Crear `.gitignore` comprehensivo

Si no existe o está incompleto, crear o reemplazar con:

```gitignore
# ─── LaTeX ───────────────────────────────────────────────────────────────────
*.aux *.log *.out *.toc *.lof *.lot
*.fls *.fdb_latexmk *.synctex.gz
*.bbl *.blg *.bcf *.run.xml
*.nav *.snm *.vrb *.dvi *.ps
# Descomentar para no versionar PDFs compilados:
# *.pdf

# ─── Python ──────────────────────────────────────────────────────────────────
__pycache__/
*.py[cod]
*.pyo
.ipynb_checkpoints/
*.egg-info/
dist/ build/
.venv/ env/

# ─── LAMMPS — outputs regenerables ───────────────────────────────────────────
# Dumps de trayectoria (pueden ser decenas de GB)
*.dump *.dump.gz dump.*
# Logs (regenerables desde el input)
log.lammps log.*
# Archivos de restart
*.restart restart.*

# ─── Ab initio / DFT ─────────────────────────────────────────────────────────
# GPAW
*.gpw
# Quantum Espresso (wavefunctions, datos de cálculo)
*.wfc* *.hub *.igk* *.save/
crash.file
# ORCA
*.gbw *.prop *.densities *.uno *.unso

# ─── MATLAB ──────────────────────────────────────────────────────────────────
*.asv
*.mex*

# ─── Mathematica ─────────────────────────────────────────────────────────────
# Los .nb SÍ se versionan (son archivos fuente)
*.mx   # solo excluir cachés compilados

# ─── Datos de simulación grandes ─────────────────────────────────────────────
# Revisar caso por caso antes de ignorar:
# *.nc *.h5 *.hdf5     # resultados de trayectoria
# *.npy *.npz          # arrays numpy grandes

# ─── Sistema operativo y editores ────────────────────────────────────────────
.DS_Store
Thumbs.db
*~ *.swp
.vscode/ .idea/
audit_log.txt
```

> **Advertencia:** antes de añadir extensiones, verificar que no haya fuentes de ese tipo ya versionadas:
> ```bash
> git ls-files | grep "\.h5\|\.npy\|\.dump"
> ```

### 4.2 Detectar y gestionar archivos grandes

```bash
# Archivos > 10 MB
find . -not -path './.git/*' -size +10M -exec ls -lh {} \;

# Archivos > 50 MB (candidatos a quitar del repo)
find . -not -path './.git/*' -size +50M -exec ls -lh {} \;
```

Para cada archivo grande encontrado, decidir con el dueño del repo:
- **Datos reproducibles** (dumps, wavefunctions): quitar con `git rm --cached` y añadir al `.gitignore`; documentar en el README correspondiente dónde se pueden obtener o regenerar
- **Datos de referencia únicos**: considerar **Git LFS** (`git lfs track "*.gpw"`) o depósito en Zenodo/OSF
- **Estructuras de entrada pequeñas** (`.xyz`, `.data` de pocos KB): mantener versionados

### 4.3 Crear `requirements.txt`

```bash
# Si el entorno de trabajo tiene las dependencias instaladas:
pip freeze > requirements.txt

# Si no, construir manualmente con este mínimo:
cat > requirements.txt << 'EOF'
# Cálculo científico general
numpy>=1.24
scipy>=1.11
matplotlib>=3.7
pandas>=2.0

# Estructuras atómicas y simulación
ase>=3.22
pymatgen>=2024.1

# Quantum computing (ajustar a lo que haya en python/quantum/)
qiskit>=1.0
qutip>=4.7

# Análisis de MD (descomentar si se usa)
# ovito>=3.9
# MDAnalysis>=2.6

# Otros (COMPLETAR tras auditoría de imports)
EOF
```

### 4.4 Normalizar nombres de archivos

```bash
# Detectar nombres con espacios
find . -not -path './.git/*' -name "* *"

# Detectar nombres con caracteres especiales (tildes, ñ, etc.)
find . -not -path './.git/*' | grep -P '[áéíóúñÁÉÍÓÚÑ¿¡]'
```

Para cada archivo encontrado, renombrar con `git mv`:
- Espacios → guiones bajos: `nombre con espacios.py` → `nombre_con_espacios.py`
- Tildes eliminadas: `análisis.py` → `analisis.py`

---

## 5. Mejoras opcionales

### 5.1 GitHub Actions — Lint de Python

```yaml
# .github/workflows/lint.yml
name: Lint Python
on:
  push:
    paths: ['python/**/*.py']
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install flake8
      - run: flake8 python/ --max-line-length=100
```

### 5.2 GitHub Actions — Compilación automática de LaTeX

```yaml
# .github/workflows/latex.yml
name: Compile LaTeX
on:
  push:
    paths: ['latex/**/*.tex']
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: xu-cheng/latex-action@v3
        with:
          root_file: latex/[documento-principal]/main.tex
          work_in_root_file_dir: true
      - uses: actions/upload-artifact@v4
        with:
          name: compiled-pdf
          path: "**/*.pdf"
```

### 5.3 Añadir `CITATION.cff` para citación del código

```yaml
# CITATION.cff
cff-version: 1.2.0
message: "Si usas este código en tu investigación, cita como se indica."
authors:
  - family-names: Castillo-Castro
    given-names: Daniel
title: "Research code — nanomaterials and quantum computing"
url: "https://github.com/Dacastillo/r"
license: MIT
# doi: [COMPLETAR si se deposita en Zenodo]
```

### 5.4 Topics recomendados para el repo en GitHub

Añadir en Settings → Topics:
`computational-physics`, `molecular-dynamics`, `lammps`, `density-functional-theory`,
`quantum-optics`, `quantum-information`, `nanomaterials`, `python`, `matlab`,
`wolfram-mathematica`, `hpc`, `scientific-computing`, `2d-materials`

### 5.5 Licencia

Crear `LICENSE` con **MIT** (recomendado para código de investigación):
```
MIT License — Copyright (c) [AÑO] Daniel Castillo-Castro
```

---

## 6. Orden de ejecución recomendado

| Paso | Tarea | Sección |
|------|-------|---------|
| 1 | Crear rama `refactor/docs-and-structure` | — |
| 2 | Ejecutar auditoría completa y leer `audit_log.txt` | §1 |
| 3 | Crear `.gitignore` | §4.1 |
| 4 | Detectar y gestionar archivos grandes | §4.2 |
| 5 | Renombrar carpetas principales (minúsculas) con `git mv` | §2.1 |
| 6 | Reorganizar internamente `lammps/` | §2.3 |
| 7 | Reorganizar internamente `abinitio/` | §2.4 |
| 8 | Reorganizar internamente `python/` | §2.5 |
| 9 | Reorganizar `hpc/` | §2.6 |
| 10 | Clasificar y mover el archivo `q` | §2.2 |
| 11 | Mover scripts de raíz a `scripts/` | §2.1 |
| 12 | Normalizar nombres de archivos | §4.4 |
| 13 | Verificar que no haya rutas rotas | §7 (restricciones) |
| 14 | Generar `requirements.txt` | §4.3 |
| 15 | Generar todos los READMEs completando campos `[COMPLETAR]` | §3 |
| 16 | Generar `projects/README.md` (requiere haber leído todo) | §3.2 |
| 17 | Commit: `refactor: reorganize structure and add full documentation` | — |
| 18 | Abrir PR hacia `master` | — |

---

## 7. Restricciones y advertencias críticas

- **No modificar el contenido científico** de ningún script, notebook, input de simulación ni archivo `.tex`. Solo estructura, nombres y documentación.
- **No eliminar nada** sin confirmación explícita. Usar siempre `git mv`, nunca `rm`.
- **Paths relativos en LAMMPS:** los archivos `.in` contienen comandos como `read_data ../data/estructura.data` o `pair_coeff * * ../potentials/archivo.tersoff`. Antes de mover cualquier archivo, buscar todas sus referencias: `grep -r "nombre_archivo" lammps/`. Actualizar todos los paths en el mismo commit que el `git mv`.
- **Imports en Python:** si algún script hace `sys.path.append('../utils')` o similar, actualizar la ruta tras mover el archivo.
- **Notebooks Mathematica:** buscar `Get["../ruta/"]` o `Needs["paquete`"]` que puedan depender de rutas relativas. `grep -r 'Get\[\"' mathematica/`.
- **No reescribir el historial** de git sobre `master`. Los 104 commits deben preservarse.
- **No hacer `--force-push`** sobre `master` bajo ninguna circunstancia.
- Si alguna decisión de reorganización es ambigua (p.ej. un script Python que sirve tanto de análisis MD como de utilidad general), documentarlo en `projects/README.md` y dejar el archivo en la ubicación más natural; no duplicar.

---

## 8. Criterio de éxito

El trabajo está completo cuando:

- [ ] La raíz del repo contiene únicamente: `README.md`, `LICENSE`, `CITATION.cff`, `.gitignore`, `requirements.txt`, `.github/`, y las carpetas reorganizadas
- [ ] `projects/README.md` mapea los proyectos activos a sus archivos concretos
- [ ] Cada carpeta de primer nivel tiene su `README.md` con contenido real (sin `[COMPLETAR]` sin resolver)
- [ ] No hay archivos de datos grandes (>50 MB) versionados sin justificación
- [ ] `requirements.txt` cubre todas las dependencias Python
- [ ] Todos los scripts `.sh` tienen comentarios de uso en su cabecera
- [ ] Ningún script ni input falla por rutas rotas tras la reorganización
- [ ] El PR está abierto con descripción clara de todos los cambios realizados
