# banco-appaname-url

Repositorio de definición para scraping determinista de beneficios bancarios.

Este repositorio NO contiene lógica de scraping.
Contiene únicamente:

1. Definición final de campos del modelo de datos
2. Estructura web (selectores) del sitio del banco
3. URLs fuente desde donde se extrae la información

El scraper:
- Lee este repositorio
- No infiere
- No inspecciona
- No decide
- Solo ejecuta

Este repositorio es el contrato entre:
- La web del banco
- El sistema extractor
- El sistema de normalización de beneficios
