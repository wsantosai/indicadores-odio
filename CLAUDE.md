# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Natural Language Processing (NLP) academic project from Universidad Internacional de La Rioja (UNIR) focused on hate speech detection and text characterization in Spanish social media comments. The project analyzes a large anonymized dataset (02Dataset_anonimizado.csv, ~400MB) containing social media comments labeled with hate speech intensity.

## Dataset Structure

- **Main dataset**: `02Dataset_anonimizado.csv` (CSV with `;` delimiter, `latin-1` encoding)
- **Key columns**:
  - `CONTENIDO A ANALIZAR`: The comment text to analyze
  - `TIPO DE MENSAJE`: Message type (filter for 'COMENTARIO')
  - `INTENSIDAD`: Hate intensity score (0 = no hate, >0 = contains hate)
  - `TIPO DE ODIO`: Type of hate speech (Ideológico, Misoginia, Otros, etc.)
  - `TONO HUMORISTICO`: Whether humor is present

## Development Environment

**Python Version**: 3.12.3

**Core Dependencies**:
- spacy 3.8.11 (with `es_core_news_md` Spanish language model)
- pandas 2.3.3
- matplotlib 3.10.7
- numpy 2.3.5
- jupyter (notebook environment)
- tqdm (for progress bars)
- scikit-learn, seaborn, scipy (listed as requirements but may need installation)

**Installation commands**:
```bash
pip install spacy pandas matplotlib numpy jupyter tqdm scikit-learn seaborn scipy
python -m spacy download es_core_news_md
```

## Running the Analysis

**Start Jupyter Notebook**:
```bash
jupyter notebook caracteristicasOdio.ipynb
```

**Run all cells**: The notebook is designed to be executed sequentially from top to bottom. The main processing steps are:

1. Load the Spanish NLP model (`es_core_news_md`)
2. Read and filter the CSV dataset (keeps only 'COMENTARIO' type messages)
3. Process all texts through spaCy's NLP pipeline (uses multiprocessing with 5 processes)
4. Perform feature extraction and analysis

**Memory considerations**: The dataset is large (~575k records). The code sets `nlp.max_length = 2000000` to handle long texts. Processing uses parallel execution (`n_process=5`) with batch processing (`batch_size=20000`).

## Code Architecture

### Data Processing Pipeline

1. **Data Loading** (Cell 11):
   - Reads CSV with `latin-1` encoding and `;` separator
   - Filters for comments only
   - Creates `contiene_odio` boolean column (True if INTENSIDAD > 0)
   - Resets index for clean sequential access

2. **NLP Processing** (Cell 15):
   - Converts all texts to strings
   - Processes through spaCy pipeline using parallel processing
   - Stores processed Doc objects in new `doc` column
   - Uses tqdm progress bar for monitoring

3. **Feature Extraction** (Cells 26-50):
   - Stores computed features as new DataFrame columns for efficient analysis
   - All features are calculated once and cached in the DataFrame

### Feature Engineering

The notebook implements four custom linguistic features to characterize hate speech:

1. **Insultos (Profanity/Insults)** - Cell 36:
   - Uses lexicon-based approach with predefined offensive terms dictionary
   - Searches both lemma and raw text for robustness
   - Strongest discriminator (4.6x higher in hate speech)

2. **Marcadores de Burla (Mockery Markers)** - Cell 39:
   - Detects laughter patterns (jaja, lol, xd) using regex
   - Identifies scare quotes and sarcastic praise words
   - Found to be slightly higher in non-hate (counter-intuitive result)

3. **Nivel de Exaltación (Exclamation Level)** - Cell 42:
   - Counts exclamation marks and all-caps words
   - Filters system tags like [USUARIO_OFUSCADO]
   - 46% higher in hate speech messages

4. **Ataque Directo (Direct Attack / 2nd Person)** - Cell 45:
   - Uses spaCy morphological analysis to detect 2nd person verbs/pronouns
   - Accesses `token.morph.to_dict()` and checks for `Person=2`
   - More common in non-hate (conversational vs monologic discourse)

### Analysis Pattern

Each feature follows this pattern:
```python
# 1. Define feature extraction function
def feature_function(doc):
    # Process spaCy Doc object
    return score

# 2. Apply to DataFrame and create new column
data['feature_name'] = data['doc'].apply(feature_function)

# 3. Calculate group means
promedio_odio = data[data['contiene_odio'] == True]['feature_name'].mean()
promedio_no_odio = data[data['contiene_odio'] == False]['feature_name'].mean()
```

### Visualization

- Final analysis generates comparative bar chart (Cell 49)
- Uses matplotlib to visualize feature distributions
- Saves output as `grafico_resumen_dinamico.png`
- Dynamic generation reads directly from computed DataFrame columns

## Important Technical Notes

1. **Encoding Issues**: The CSV contains special characters that may not render correctly. The original uses `latin-1` encoding, visible in output as `Â¿`, `��`, etc.

2. **spaCy Doc Objects**: The `doc` column contains spaCy Doc objects (not strings). Access properties via:
   - `doc.text` - raw text
   - `len(doc)` - token count
   - `doc.sents` - sentence segmentation
   - `doc.ents` - named entities
   - `token.lemma_` - lemmatized form
   - `token.morph` - morphological features

3. **Performance**: Initial processing (Cell 15) is slow (~334k documents). Uses parallel processing but still takes significant time. Already processed data is stored in the DataFrame.

4. **Git**: The repository ignores the large CSV file and .claude/ directory. The dataset must be present in the root directory for the notebook to run.

## Key Findings

Statistical analysis reveals hate speech is characterized by:
- High profanity/insult frequency (strongest indicator)
- Elevated exclamation/caps usage (exaltation)
- Less conversational structure (fewer 2nd person pronouns)
- Similar or less humor/laughter than neutral messages

The combination of "noise and rudeness" (insults + exclamation) versus "social conversation" markers (dialogue + laughter) creates a clear linguistic profile for classification.
