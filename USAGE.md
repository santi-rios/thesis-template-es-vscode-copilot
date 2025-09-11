# Guía de uso (rápida)

## 1) VS Code + Copilot
- Abre la carpeta del repositorio en VS Code.
- Instala las extensiones recomendadas.
- Inicia sesión en GitHub dentro de VS Code y activa Copilot/Copilot Chat.
- Abre el panel de Copilot Chat y prueba un prompt sencillo (ej.: “¿Cómo estructuro una introducción de tesis en [tu área]?”).

## 2) Gestiona tus artículos (papers/)
- Coloca PDFs en papers/_pdfs (si son pesados, considera no subirlos a GitHub o usar Git LFS).
- Crea una nota por artículo (ej.: papers/garcia2020-redes-neuronales.md) con:
  - Metadatos (título, autores, año, bibkey).
  - Resumen propio, citas textuales con página, ideas para tu marco teórico/metodología, etiquetas.
- Pide ayuda a Copilot para:
  - Resumir tus notas.
  - Conectar un artículo con tu argumento (“¿Cómo uso este resultado para justificar X?”).
  - Sugerir búsquedas de referencias (siempre verificando).

## 3) Escribe tu tesis (thesis/)
- Empieza en thesis/outline.md y thesis/main.md.
- Usa prompts de prompts/copilot-prompts.md para:
  - Unir párrafos.
  - Revisar coherencia/flujo.
  - Encontrar huecos en el argumento.
  - Mejorar claridad y tono académico.

## 4) Referencias (references/)
- Opcional: gestiona tu biblioteca en Zotero + Better BibTeX.
- Exporta a references/references.bib y citalo desde el texto con pandoc-citeproc/CSL (ver thesis/pandoc.yaml).
- Usa estilos CSL (APA, IEEE, etc.). Coloca archivos .csl en thesis/csl/.

## 5) Exporta a PDF/Word
- Requisitos: Pandoc + LaTeX local, o activa GitHub Actions (archivo en .github/workflows).
- En VS Code: Terminal > Run Task > “Build thesis (PDF)” o “Build thesis (DOCX)”.
- Salida en thesis/build/.

## 6) Git/GitHub (opcional)
- Si te resulta complejo, usa GitHub Desktop o guarda una copia local.
- Para colaborar con tu director/a: comparte el repositorio privado o exporta versiones en PDF/DOCX.

Consejo: trabaja iterativamente, captura tus ideas en drafts/ y transfiérelas a thesis/ cuando maduren.