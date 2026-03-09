# Notebooks Wolfram Mathematica

## Descripción general

Notebooks de cálculo simbólico para óptica e información cuántica.

## Contenido

- **coto.nb**: Construcción del Hamiltoniano Jaynes-Cummings
  - Definición de operadores de creación/aniquilación
  - Matrices de Pauli y operadores de spin
  - Cálculo de conmutadores
  - Diagonalización de Hamiltonianos

## Versión de Mathematica requerida

Creado con **Mathematica 12.0**. Compatible con versiones ≥ 10.

## Alternativa open-source

Algunos cálculos pueden reimplementarse con **SymPy** para cálculo simbólico en Python:

```python
from sympy import *
from sympy.physics.quantum import Operator, Commutator

# Definir operadores
a = Operator('a')
adag = Operator('a^dag')

# Conmutador
Commutator(a, adag).doit()
```

## Lista de notebooks

| Archivo | Tema | Descripción |
|---------|------|-------------|
| `coto.nb` | Hamiltoniano Jaynes-Cummings | Construcción de operadores y Hamiltoniano para sistema átomo-cavidad |
