# Documentos LaTeX

## Contenido

Libros/notas de investigación en óptica e información cuántica.

## Lista de documentos

| Archivo | Tipo | Título/Descripción | Estado |
|---------|------|--------------------|--------|
| `MNOQ.tex` | Libro | Métodos Numéricos de Óptica e Información Cuántica | En curso |
| `TAOQ.tex` | Libro | Tópicos Avanzados de Óptica e Información Cuántica | En curso |

## Compilación

```bash
cd latex

# Compilación estándar con latexmk
latexmk -pdf MNOQ.tex
latexmk -pdf TAOQ.tex

# O con pdflatex directamente
pdflatex MNOQ.tex
bibtex MNOQ.aux  # si hay bibliografía
pdflatex MNOQ.tex
pdflatex MNOQ.tex

# Limpiar auxiliares
latexmk -C MNOQ.tex
```

## Clases y paquetes utilizados

**Clase**: `book` (estructura de libro)

**Paquetes principales**:
- `amsmath`, `amsthm`, `amssymb` - Matemáticas avanzadas
- `hyperref` - Hipervínculos y referencias
- `braket` - Notación de Dirac (kets, bras)
- `xcolor` - Colores personalizados
- `graphicx` - Inclusión de gráficos
- `appendix` - Apéndices
- `empheq` - Ecuaciones enfatizadas
- `subfig` - Subfiguras
- `geometry` - Márgenes de página

## Estructura de los documentos

Ambos documentos son libros de nivel avanzado que cubren:

### MNOQ.tex (Métodos Numéricos)
- Ecuación de Schrödinger
- Hamiltonianos de sistemas cuánticos
- Campos electromagnéticos
- Sistemas de dos niveles
- Cavidades y reservorios

### TAOQ.tex (Tópicos Avanzados)
- Cadenas de espines
- Modelo de Heisenberg
- Modelo XXZ
- Modelo de Ising
- Información cuántica avanzada

## Autores

- Raúl Coto-Cabrera
- Bing He
