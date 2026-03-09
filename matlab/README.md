# Scripts MATLAB

## Descripción

Scripts y aplicaciones GUI de MATLAB para:
- **Procesamiento de imágenes**: Aplicaciones interactivas de análisis de imágenes
- **QED (Quantum Electrodynamics)**: Simulaciones numéricas de sistemas cuánticos

## Versión y toolboxes requeridos

- MATLAB R2018a o superior
- Toolboxes utilizados:
  - **Image Processing Toolbox**: Procesamiento de imágenes
  - **App Designer**: Creación de aplicaciones GUI (.mlapp)
  - **Signal Processing Toolbox**: Análisis de señales (fft, filtros)

## Lista de scripts

### Procesamiento de Imágenes

| Script | Propósito | Inputs | Outputs |
|--------|-----------|--------|---------|
| `Capriles/Image_App.mlapp` | App GUI de procesamiento | Imágenes | Imágenes procesadas |
| `Capriles/ClassIMG.m` | Clase para manejo de imágenes | Archivos de imagen | Objetos de imagen |
| `Capriles/Image.m` | Función de visualización | Datos de imagen | Figura MATLAB |
| `Capriles/gpos.m` | Función de posicionamiento | Coordenadas | Posición GUI |

### Quantum Electrodynamics

| Script | Propósito | Inputs | Outputs |
|--------|-----------|--------|---------|
| `MATLAB/QED.m` | Sistema de tres niveles con cavidad | Parámetros del sistema | Evolución temporal |

## Estructura de carpetas

```
matlab/
├── Capriles/          # Aplicación de procesamiento de imágenes
│   ├── Image_App.mlapp
│   ├── ClassIMG.m
│   └── ...
├── MATLAB/            # Variantes y QED
│   ├── QED.m
│   └── ...
└── Matlab01/          # Versión original
    └── ...
```

## Alternativa open-source

Scripts numéricos básicos son compatibles con **GNU Octave**. Para verificar compatibilidad:

```bash
octave --norc matlab/Capriles/sample.m
```

Las aplicaciones GUI (.mlapp) no son compatibles con Octave.
