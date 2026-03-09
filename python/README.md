# Scripts Python

## Organización

```
python/
├── master.py        # Cálculo de entropía condicional y discordia cuántica
├── super.py         # Ecuación maestra para sistema Jaynes-Cummings
├── vit/
│   └── vit.py       # Simulación de cavidad óptica acoplada a oscilador
└── test*/T*/
    └── metodo.py    # Variantes de métodos numéricos para QED
```

## Descripción de scripts

| Script | Propósito | Inputs | Outputs |
|--------|-----------|--------|---------|
| `master.py` | Cálculo de entropía condicional, información mutua y discordia cuántica para estados Bell | Estados iniciales (Bell, lógicos) | Curvas de evolución temporal |
| `super.py` | Resolución de ecuación maestra para sistema Jaynes-Cummings extendido | Hamiltoniano, operadores de salto | Evolución de población |
| `vit/vit.py` | Simulación de sistema cavidad-oscilador-átomo con acoplamientos | Parámetros de acoplamiento k, g | Dinámica del sistema |
| `test*/T*/metodo.py` | Variantes de métodos numéricos para QED con diferentes parámetros | nex (número de excitaciones) | Gráficas de población |

## Dependencias por módulo

- `master.py` requiere: `qutip`, `numpy`, `matplotlib`
- `super.py` requiere: `numpy`, `scipy`, `matplotlib`
- `vit/vit.py` requiere: `qutip`, `numpy`, `matplotlib`, `pylab`
- `test*/T*/metodo.py` requiere: `numpy`, `scipy`, `matplotlib`

## Instalación de dependencias

```bash
# Crear entorno
conda create -n research python=3.11
conda activate research

# Instalar dependencias principales
pip install numpy scipy matplotlib qutip

# O desde requirements.txt
pip install -r requirements.txt
```

## Cómo ejecutar

```bash
# Cálculo de discordia cuántica
python python/master.py

# Ecuación maestra Jaynes-Cummings
python python/super.py

# Simulación VIT
cd python/vit
python vit.py
```

## Bibliotecas cuánticas utilizadas

- **QuTiP** (Quantum Toolbox in Python): `qutip.org`
  - `mesolve`: Solver de ecuación maestra
  - `tensor`: Producto tensorial para sistemas compuestos
  - `basis`, `sigmam`, `sigmap`, `destroy`: Operadores cuánticos
  - `thermal_dm`: Matriz densidad térmica
