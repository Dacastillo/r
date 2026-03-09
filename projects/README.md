# Índice de proyectos de investigación

Mapa entre proyectos científicos y los archivos concretos en cada herramienta.

---

## Proyecto: Óptica e Información Cuántica

**Estado:** En curso  
**Área:** Quantum Optics · Quantum Information  
**Descripción breve:** Cálculos de óptica cuántica usando QuTiP, incluyendo estados Bell, entropía condicional, discordia cuántica y ecuaciones maestras.  
**Publicación:** En preparación

| Herramienta | Archivo(s) | Propósito |
|-------------|-----------|-----------|
| Python | `python/master.py` | Cálculo de entropía condicional y discordia para estados Bell |
| Python | `python/super.py` | Ecuación maestra para sistema Jaynes-Cummings |
| Python | `python/vit/vit.py` | Simulación de cavidad óptica acoplada a oscilador |
| Python | `python/test*/T*/metodo.py` | Variantes de métodos numéricos para QED |
| Mathematica | `mathematica/coto.nb` | Construcción del Hamiltoniano Jaynes-Cummings |
| MATLAB | `matlab/MATLAB/QED.m` | Sistema de tres niveles con cavidad |
| LaTeX | `latex/MNOQ.tex` | Libro: Métodos Numéricos de Óptica e Información Cuántica |
| LaTeX | `latex/TAOQ.tex` | Libro: Tópicos Avanzados de Óptica e Información Cuántica |

---

## Proyecto: Dinámica Molecular de Nanomateriales

**Estado:** En curso  
**Área:** Molecular Dynamics · Nanomaterials  
**Descripción breve:** Simulaciones de dinámica molecular de carbono y materiales 2D usando LAMMPS con potenciales REBO, AIREBO y CEDIP.  
**Publicación:** En preparación

| Herramienta | Archivo(s) | Propósito |
|-------------|-----------|-----------|
| LAMMPS | `lammps/inputs/in.bulk` | Simulación bulk de carbono con potencial REBO |
| LAMMPS | `lammps/inputs/in.elastic` | Cálculo de constantes elásticas |
| LAMMPS | `lammps/inputs/in.melting` | Simulación de melting con potencial CEDIP |
| LAMMPS | `lammps/potentials/CH.airebo` | Potencial AIREBO para C-H |
| LAMMPS | `lammps/potentials/BNC.tersoff` | Potencial Tersoff para B-N-C |
| LAMMPS | `lammps/analysis/coordination.py` | Análisis de números de coordinación con OVITO |
| HPC | `hpc/ex1.sh` | Script SLURM para envío de trabajos |

---

## Proyecto: Electromagnetismo Computacional (Meep/MPB)

**Estado:** En curso  
**Área:** Computational Electromagnetics · Photonics  
**Descripción breve:** Simulaciones de cavidades electromagnéticas y cálculo de bandas fotónicas usando Meep (FDTD) y MPB (bandas).  
**Publicación:** En preparación

| Herramienta | Archivo(s) | Propósito |
|-------------|-----------|-----------|
| Meep | `abinitio/meep/freq=0.21/cav.ctl` | Control file para cavidad a freq=0.21 |
| Meep | `abinitio/meep/freq=0.46/cav.ctl` | Control file para cavidad a freq=0.46 |
| MPB | `abinitio/mpb2/1dim.ctl` | Cálculo de bandas 1D |
| MPB | `abinitio/mpb2/ndef.ctl` | Cálculo de bandas con defecto |
| Abinitio | `abinitio/run.sh` | Script de ejecución batch para MPB |

---

## Proyecto: Aplicaciones MATLAB de Procesamiento de Imágenes

**Estado:** Archivado  
**Área:** Image Processing · GUI Development  
**Descripción breve:** Aplicaciones GUI de MATLAB para procesamiento y análisis de imágenes.

| Herramienta | Archivo(s) | Propósito |
|-------------|-----------|-----------|
| MATLAB | `matlab/Capriles/Image_App.mlapp` | App de procesamiento de imágenes |
| MATLAB | `matlab/Capriles/ClassIMG.m` | Clase para manejo de imágenes |
| MATLAB | `matlab/MATLAB/` | Variantes de la aplicación |

---

## Archivos sin proyecto asignado

Scripts y notebooks que aún no están vinculados a un proyecto activo:

| Archivo | Descripción inferida |
|---------|---------------------|
| `abinitio/ndef.out` | Output de cálculo MPB |
| `hpc/ex2.sh` - `hpc/ex5.sh` | Scripts SLURM de ejemplo |
| `python/run.sh` | Script de ejecución Python |
| `scripts/w_i.sh` | Wrapper para git fetch/pull |
| `scripts/w_o.sh` | Wrapper para git add/commit/push |
