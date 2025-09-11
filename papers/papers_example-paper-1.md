---
title: "Regularización en redes neuronales profundas"
authors: ["García, M.", "López, S."]
year: 2020
venue: "Revista Iberoamericana de IA"
bibkey: garcia2020-regularizacion
tags: ["deep-learning", "regularización", "metodología"]
pdf: "./_pdfs/garcia2020-regularizacion.pdf"
---

# Resumen propio
El artículo revisa técnicas de regularización (L2, dropout, early stopping, data augmentation) y discute cuándo cada una aporta mayor beneficio, especialmente en conjuntos limitados de datos.

# Metodología
Revisión narrativa con experimentos ilustrativos en CIFAR-10 y un dataset médico pequeño. Métricas: accuracy, F1.

# Resultados clave
- Dropout + augmentation mejora generalización en dataset pequeño.
- L2 es robusto en escenarios con leve sobreajuste.
- Early stopping reduce varianza sin penalizar demasiado el sesgo.

# Citas clave
> “La combinación de data augmentation con regularización L2 ofrece un compromiso favorable en dominios con pocos ejemplos.” (p. 7)

# Cómo usarlo en mi tesis
- Justifica la elección de regularización si el dataset es limitado.
- Cita los hallazgos para motivar dropout/early stopping en mi pipeline.
- Conecta con trabajos recientes que extienden estas ideas a transferencia.

# Preguntas para Copilot
- “Dado este artículo, ¿qué argumentos puedo usar para justificar el uso de dropout en muestras pequeñas?”
- “¿Qué criterios de evaluación debo reportar para afirmar mejora en generalización?”