# SynthMind AI | Structured document review

A Python prototype that helps researchers, students, and technical analysts turn dense text into **claims, supporting evidence, gaps, and a structured summary** that they can check against the source.

[Read the 60-second fictional walkthrough (no API key)](examples/one-minute-review.md) · [Run locally](#run-locally) · [Español](#español)

| Input | Review mode | Output |
| --- | --- | --- |
| Text-based PDF, TXT or Markdown | Concepts and arguments | Concepts, candidate claims, quotes and relationships |
| Same document | Critical analysis | Contradictions, gaps and unanswered questions |
| Same document | Synthesis | Key takeaways and action cards |

## English overview

Open the [one-minute walkthrough](examples/one-minute-review.md) to see how a source claim can be separated from an unsupported inference without installing anything or providing a key. It uses a fictional example and manually written conclusions, not live AI output.

SynthMind AI supports three analysis modes using Gemini's structured JSON response schemas. The FastAPI interface and alternative Streamlit app also export reports as Markdown or HTML.

**Project status:** portfolio prototype, not a production SaaS; no public live deployment has been verified. The local UI does not mean offline analysis: extracted text is sent to Gemini when an analysis runs. Use fictional or authorized, non-confidential material. Model confidence is not a calibrated measure of truth, and generated citations, conclusions, and reports require human review. No OCR is included for image-only PDFs. The included tests cover extraction, mocked model responses and report endpoints; they do not measure model accuracy.

## Run locally

From the repository directory, with Python 3.10 or higher:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Visit http://127.0.0.1:8000. For live analysis, use your own Gemini API key: set `GEMINI_API_KEY` locally or enter it in the interface. Do not put it in source code. API usage is subject to the provider's terms and any charges on your account. Keep the app local for this walkthrough.

Alternative interface:

```bash
python -m streamlit run streamlit_app.py
```

Run the test suite with `python -m pip install httpx` followed by `python -m pytest test_app.py`. The Gemini engine test uses a mock response instead of a real API call.

## Architecture

- [FastAPI with web interface](app.py) and [Streamlit alternative](streamlit_app.py).
- [Text extraction, analysis and Pydantic schemas](gemini_engine.py).
- [Markdown and HTML report generation](report_generator.py) and [tests](test_app.py).

If you try the fictional example, [share a specific use case or feedback in GitHub Issues](https://github.com/nexodipa/synthmind-ai/issues). Please don't include keys or sensitive files.

---

## Español

Sube un PDF con texto seleccionable o un archivo TXT o Markdown, y elige qué quieres revisar: **conceptos y argumentos**, **vacíos en el texto** o **una síntesis**. El prototipo devuelve un resultado estructurado que puedes revisar contra el original y exportar como Markdown o HTML.

[Ver un ejemplo ficticio sin API](examples/revision-ficticia.md) · [Ejecutar en local](#ejecutar-en-local)

### Prueba de cinco minutos

1. Copia el [texto ficticio de muestra](examples/revision-ficticia.md#entrada-ficticia). No necesita contener nombres ni documentos reales.
2. En la interfaz local, elige «Conceptos y argumentos». Compara cada afirmación relevante con la fuente: ¿es una observación del documento o una conclusión que el modelo añadió?
3. Exporta el informe y marca qué conclusiones sostendrías después de la revisión. El puntaje de certeza lo genera el modelo; no es una probabilidad calibrada ni mide si una afirmación es verdadera.

**Estado:** prototipo de portafolio sin una demo pública confirmada. Ejecutar la interfaz en tu computadora no significa que el análisis sea offline: el texto extraído se envía a Gemini. Usa material ficticio o autorizado, no expedientes, contratos confidenciales ni otros datos personales. La revisión humana sigue siendo necesaria. No incluye OCR de PDF escaneado.

### Ejecutar en local

Con Python 3.10 o superior, desde la carpeta del proyecto:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Abre http://127.0.0.1:8000. Para un análisis real necesitas tu propia clave de Gemini. Configura `GEMINI_API_KEY` en tu entorno local o usa el campo de la interfaz; no guardes la clave en el código. Usa la aplicación solo en local para este recorrido.

La interfaz alternativa se inicia con `python -m streamlit run streamlit_app.py`. Para las pruebas, instala `httpx` con `python -m pip install httpx` y ejecuta `python -m pytest test_app.py`; la prueba del motor sustituye la llamada a Gemini por una respuesta ficticia.

### Cómo está armado

- [FastAPI e interfaz web](app.py) y [alternativa Streamlit](streamlit_app.py).
- [Extracción de texto, análisis y esquemas](gemini_engine.py).
- [Exportación de informes](report_generator.py) y [pruebas](test_app.py).
