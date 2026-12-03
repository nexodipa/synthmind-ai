# SynthMind AI | Análisis estructurado de documentos

Sube un PDF con texto seleccionable o un archivo TXT o Markdown, y elige qué quieres revisar: **conceptos y argumentos**, **vacíos en el texto** o **una síntesis**. El prototipo devuelve un resultado estructurado que puedes revisar contra el original y exportar como Markdown o HTML.

[Ver un ejemplo ficticio sin API](examples/revision-ficticia.md) · [Ejecutar en local](#ejecutar-en-local) · [English overview](#english-overview)

## Prueba de cinco minutos

1. Copia el [texto ficticio de muestra](examples/revision-ficticia.md#entrada-ficticia). No necesita contener nombres ni documentos reales.
2. En la interfaz local, elige «Conceptos y argumentos». Compara cada afirmación relevante con la fuente: ¿es una observación del documento o una conclusión que el modelo añadió?
3. Exporta el informe y marca qué conclusiones sostendrías después de la revisión. El puntaje de certeza lo genera el modelo; no es una probabilidad calibrada ni mide si una afirmación es verdadera.

**Estado:** prototipo de portafolio sin una demo pública confirmada. Ejecutar la interfaz en tu computadora no significa que el análisis sea offline: el texto extraído se envía a Gemini. Usa material ficticio o autorizado, no expedientes, contratos confidenciales ni otros datos personales. La revisión humana sigue siendo necesaria.

## Ejecutar en local

Con Python 3.10 o superior, desde la carpeta del proyecto:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Abre http://127.0.0.1:8000. Para un análisis real necesitas tu propia clave de Gemini. Configura `GEMINI_API_KEY` en tu entorno local o usa el campo de la interfaz; no guardes la clave en el código. Usa la aplicación solo en local para este recorrido.

La interfaz alternativa se inicia con `python -m streamlit run streamlit_app.py`. Para las pruebas, instala `httpx` con `python -m pip install httpx` y ejecuta `python -m pytest test_app.py`; la prueba del motor sustituye la llamada a Gemini por una respuesta ficticia.

## Cómo está armado

- [FastAPI e interfaz web](app.py) y [alternativa Streamlit](streamlit_app.py).
- [Extracción de texto, análisis y esquemas](gemini_engine.py).
- [Exportación de informes](report_generator.py) y [pruebas](test_app.py).

## English overview

SynthMind AI is a Python prototype that turns text-based PDFs, TXT and Markdown documents into structured concepts, gaps or summaries. Open the [synthetic walkthrough](examples/revision-ficticia.md) without a key, or run FastAPI or Streamlit locally using your own Gemini key. Extracted text is sent to the model; do not submit confidential documents. Model confidence is not a calibrated accuracy measure.
