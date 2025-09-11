La carpeta .github contiene automatizaciones (GitHub Actions). El flujo build-thesis.yml compila la tesis y carga el PDF como artefacto en cada push.

Para activarlo:
- Asegúrate de que thesis/csl/ contiene un estilo CSL válido.
- Ajusta thesis/pandoc.yaml si es necesario.
- Ejecuta el workflow manualmente desde la pestaña “Actions” si usas `workflow_dispatch`.