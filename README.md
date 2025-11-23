# Caracterización de Textos con Discurso de Odio

Análisis de lenguaje natural para la detección y caracterización de discurso de odio en comentarios de redes sociales en español.

## Descripción

Este proyecto es parte del Máster Universitario en Inteligencia Artificial de la Universidad Internacional de La Rioja (UNIR), enfocado en Procesamiento del Lenguaje Natural (PLN). El objetivo es procesar automáticamente textos en lenguaje natural para detectar características lingüísticas que permitan identificar y caracterizar discurso de odio.

El análisis se realiza sobre un corpus de más de 575,000 comentarios anonimizados de medios digitales españoles, etiquetados con diferentes niveles de intensidad de odio.

## Características del Proyecto

### Análisis Implementado

1. **Estadísticas Básicas**
   - Conteo de registros y palabras totales
   - Promedio de palabras por comentario
   - Promedio de oraciones por grupo (odio vs no-odio)
   - Porcentaje de comentarios con entidades NER

2. **Extracción de Características Lingüísticas**
   - **Léxico Ofensivo**: Detección de insultos y vocabulario agresivo
   - **Marcadores de Burla**: Identificación de risas, sarcasmo y comillas irónicas
   - **Nivel de Exaltación**: Análisis de mayúsculas y signos de exclamación
   - **Ataque Directo**: Uso de segunda persona gramatical

3. **Visualización**
   - Gráfico comparativo de perfiles lingüísticos
   - Análisis estadístico de cada característica

## Requisitos

### Software
- Python 3.8 o superior (probado con 3.12.3)
- Jupyter Notebook

### Librerías Python
```bash
pip install spacy pandas matplotlib numpy jupyter tqdm scikit-learn seaborn scipy
```

### Modelo de Lenguaje
```bash
python -m spacy download es_core_news_md
```

## Instalación

1. Clonar o descargar este repositorio

2. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   # O manualmente:
   pip install spacy pandas matplotlib numpy jupyter tqdm scikit-learn seaborn scipy
   ```

3. Descargar el modelo de spaCy para español:
   ```bash
   python -m spacy download es_core_news_md
   ```

4. Asegurarse de tener el archivo `02Dataset_anonimizado.csv` en el directorio raíz del proyecto

## Uso

1. Iniciar Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

2. Abrir el archivo `caracteristicasOdio.ipynb`

3. Ejecutar las celdas secuencialmente desde el inicio

**Nota**: El procesamiento inicial del dataset completo puede tardar varios minutos debido al tamaño del corpus (334,322 comentarios).

## Estructura del Dataset

El archivo CSV contiene las siguientes columnas principales:

- `CONTENIDO A ANALIZAR`: Texto del comentario a analizar
- `TIPO DE MENSAJE`: Tipo (COMENTARIO, etc.)
- `INTENSIDAD`: Nivel de odio (0 = sin odio, >0 = con odio)
- `TIPO DE ODIO`: Categoría (Ideológico, Misoginia, Otros, etc.)
- `TONO HUMORISTICO`: Indica presencia de humor

**Formato**: CSV con delimitador `;` y codificación `latin-1`

## Resultados Principales

El análisis estadístico revela un perfil lingüístico claro que diferencia los mensajes de odio:

### Marcadores de Agresividad (Dominantes en Odio)
- **Léxico Ofensivo**: 4.6x más insultos en mensajes de odio (0.42 vs 0.09)
- **Exaltación**: 46% superior en intensidad visual (0.38 vs 0.26)

### Marcadores de Sociabilidad (Dominantes en No-Odio)
- **Diálogo**: Mayor uso de segunda persona en mensajes neutros (0.27 vs 0.20)
- **Humor**: Presencia de risas ligeramente superior en mensajes neutros (1.11 vs 1.05)

### Visualización

El notebook genera un gráfico comparativo guardado como `grafico_resumen_dinamico.png`:

![Perfil Lingüístico](grafico_resumen_dinamico.png)

## Tecnologías Utilizadas

- **spaCy**: Librería de PLN para procesamiento del lenguaje en español
- **Pandas**: Manipulación y análisis de datos
- **Matplotlib**: Visualización de resultados
- **NumPy**: Computación numérica
- **Jupyter**: Entorno interactivo de desarrollo

## Estructura de Archivos

```
.
├── caracteristicasOdio.ipynb          # Notebook principal con todo el análisis
├── 02Dataset_anonimizado.csv          # Dataset (no incluido en git, ~400MB)
├── grafico_resumen_dinamico.png       # Gráfico generado con resultados
├── Uso de la IA en detalle.docx       # Documentación adicional
├── README.md                           # Este archivo
├── CLAUDE.md                           # Guía para Claude Code
└── .gitignore                          # Archivos ignorados por git
```

## Autor

**William Santos**
Máster Universitario en Inteligencia Artificial
Universidad Internacional de La Rioja (UNIR)

**Fecha**: Noviembre 2025

## Notas Técnicas

- El dataset contiene caracteres especiales que pueden no renderizarse correctamente debido a la codificación `latin-1`
- El procesamiento utiliza paralelización (5 procesos) para optimizar el tiempo de ejecución
- Se recomienda tener al menos 8GB de RAM disponible para procesar el dataset completo
- Los objetos spaCy Doc se almacenan en el DataFrame para evitar reprocesamiento

## Licencia

Proyecto académico desarrollado para fines educativos en el contexto del Máster de IA de UNIR.
