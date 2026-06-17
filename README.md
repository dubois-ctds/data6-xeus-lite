# data6-xeus-lite

[![lite-badge](https://jupyterlite.rtfd.io/en/latest/_static/badge.svg)](https://dubois-ctds.github.io/data6-xeus-lite/)

Browser-based **Data 6: Introduction to Computational Thinking with Data Science and Society**
environment powered by JupyterLite + Xeus Python. Run all course notebooks in your browser—no
installation required.

## What is included

- Course materials from [Data 6](https://data6.org/)
- Labs: `lab/`
- Homework: `hw/`
- Projects: `project/` (Project 1, Project 2, Final Project A/B)
- Lecture demo notebooks: `lectures/`

## Where to start

- Open the deployed site and use the homepage schedule to jump into notebooks, slides, and notes.
- In Lab, use the file browser to navigate under `lab/`, `hw/`, `project/`, and `lectures/`.
- See `content/README.md` for a student-facing overview of the folder layout.

## Run locally

From the repo root:

```bash
jupyter lite build --contents content --output-dir dist
cp landing/index.html dist/index.html
cp landing/data6.png dist/data6.png
jupyter lite serve --output-dir dist --port 8000
```

Then visit `http://127.0.0.1:8000/`.

## WASM / runtime caveats

JupyterLite runs Python in the browser via [emscripten-forge](https://emscripten-forge.org/usage/jupyterlite/).
Some notebooks rely on capabilities the browser kernel does not fully support:

1. **`!pip install` cells do not work** in the browser kernel. Packages must be pre-installed in
   [`environment.yml`](environment.yml). Notebooks that contain `!pip install` (e.g. lab13, hw04, the
   final project) will run only if the package is already in the kernel.
2. **Live HTTP and external APIs** (`requests`, Genius, Gemini, Wikipedia) may fail in the browser due to
   CORS/network restrictions even when the package is installed. Lab 12, Lab 13, Project 2, and the Final
   Project may need DataHub or local Python for full functionality.
3. **`google-genai`** may not have a WASM build. It is listed under `pip:` in `environment.yml`; if the CI
   build fails on it, remove it and run the LLM cells outside JupyterLite.
4. After changing `environment.yml`, **verify the CI build** (`jupyter lite build`)—emscripten-forge package
   availability is the gate.

## References

- Course site: [data6.org](https://data6.org/)
- Course notes: [data6.org/notes](https://data6.org/notes/)
- Source materials: [github.com/dubois-ctds/data-6-materials-student](https://github.com/dubois-ctds/data-6-materials-student)

