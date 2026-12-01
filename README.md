# NLP-Activities

Actividades del módulo de procesamiento de lenguaje natural del curso TC3009B (Tec de Monterrey), equipo Lecheros.

| Notebook | Actividad | Qué hace |
|---|---|---|
| `notebooks/Actividad1_Word_Embeddings.ipynb` | 1. Word Embeddings | Carga los vectores GloVe, mide similitud entre palabras y visualiza los embeddings con PCA y t-SNE. |
| `notebooks/Actividad2_3_GPT2.ipynb` | 2 y 3. GPT-2 | Construye GPT-2 desde cero en PyTorch, lo entrena con *Don Quijote* y genera texto nuevo con distintas temperaturas. |

## Datos

- **Actividad 1:** requiere `glove.6B.50d.txt` del [proyecto GloVe de Stanford](https://nlp.stanford.edu/projects/glove/) (archivo `glove.6B.zip`). Ajusta `PATH` en el notebook a donde lo guardes. Los diccionarios `.pkl` que genera no se suben al repositorio.
- **Actividad 2 y 3:** descarga *Don Quijote* (dominio público) de [Project Gutenberg](https://www.gutenberg.org/ebooks/2000) automáticamente.

## Cómo correrlos

Funcionan en Google Colab o localmente con Python 3.12:

```bash
pip install torch numpy matplotlib scikit-learn transformers requests
```
