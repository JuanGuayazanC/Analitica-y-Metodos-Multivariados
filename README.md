# Analítica y métodos multivariados

Agrupa el proyecto final del curso, sobre la calidad del café arábica (970 lotes del Coffee Quality Institute), desarrollado en R y Python.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

**Profesor:** Jaime Roberto Muñoz Luque, Ph.D.  
**Herramientas:** R y Python

## Estructura del proyecto

```
Analitica-y-Metodos-Multivariados/
└── Proyectos/
    └── Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/
```

## Temas del curso

- Análisis exploratorio multivariado y reducción de dimensión (PCA, Kernel PCA, t-SNE, UMAP).
- Análisis factorial y de correspondencias.
- Análisis de conglomerados (K-means, Ward, HDBSCAN).
- Clasificación, discriminación y modelos predictivos.

## Cosas a tener en cuenta

- Cada submódulo es un repositorio independiente con su propio historial y README.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes (proyecto del curso), organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Analitica-y-Metodos-Multivariados.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
