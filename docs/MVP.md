# MVP técnico público — v0.1.0
Aprobado en alcance; criterios y arquitectura propuestos. Primer incremento M1 no equivale a todo el MVP.

| Requisito | Entrega / aceptación |
|---|---|
| RF-001 URL | extrae cuerpo de HTML accesible, conserva título/URL si existen, bloquea destinos indebidos |
| RF-002 texto | convierte texto no vacío; rechaza whitespace |
| RF-003 PDF | texto seleccionable en orden razonable; informa PDF protegido/escaneado |
| RF-004 MP3 | decodificable, duración positiva; no resultado parcial |
| RF-005 idioma | español/inglés auto y manual, incertidumbre explícita |
| RF-006 voces | catálogo por proveedor, opciones compatibles, sin sustitución silenciosa |
| RF-007 offline | texto/PDF local a MP3 en modo avión con modelos instalados |
| RF-018 errores | tipos y mensajes claros, no fuga de datos |
| RF-019 CLI | ayuda, fuente exclusiva, selección de idioma/proveedor, salida y códigos |
| RF-022 procedencia | metadatos de fuente y parámetros efectivos |
| API de biblioteca | uso por import sin CLI, servidor ni base de datos |

Fuera: OCR, autenticación, RSS, traducción, resúmenes, podcast, GUI, API HTTP. Los IDs conservan relación con requisitos originales del producto. Objetivo 90% de extracción sobre 50 páginas compatibles con corpus representativo congelado y criterio documentado; 80% cobertura de líneas del núcleo, más pruebas de comportamiento y seguridad. Hardware y tiempos de benchmark se registran; no son resultados ya medidos.
