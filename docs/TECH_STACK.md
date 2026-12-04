# Stack y registro de dependencias
Fecha: 2026-12-04. Candidatos, no instalación ni versiones bloqueadas todavía.

| Componente | Elección propuesta | Motivo / condiciones |
|---|---|---|
| Python | 3.12 y 3.13 | CI en Windows/Linux; confirmar compatibilidad con motor local. |
| Empaquetado | pyproject.toml + setuptools; venv/pip | Simplicidad, src layout, extras; lock de desarrollo con herramienta elegida en M0. |
| CLI | argparse | Biblioteca estándar; evitar dependencia inicialmente. |
| HTTP | cliente/transporte por validar | TLS, IP validada, redirects manuales, streaming y límites; no asumir requests/httpx sin resolver DNS rebinding. |
| HTML | Trafilatura | Apache-2.0; extrae HTML ya descargado. No JS. |
| PDF | pypdf | BSD-3-Clause; texto seleccionable. |
| Idioma | Lingua o detector ligero alternativo | Comparar ES/EN, fragmentos cortos y consumo; auditar versión/licencia. |
| Online | gTTS opcional experimental | Usa funcionalidad no documentada de Translate, no Cloud TTS; no SLA ni derecho comercial asumido. Verificar términos antes de ofrecer servicio; alternativa API oficial si procede. |
| Offline | Piper o Kokoro en spike | Piper actual GPL-3.0-or-later; voces con licencias propias. Kokoro modelo candidato Apache-2.0 no implica que runtime/fonemizador lo sean. No incluirlos como dependencia obligatoria ni distribuirlos sin revisión. |
| Audio | FFmpeg/ffprobe externo | Validación/encoding; revisar build LGPL/GPL y avisos. No empaquetar binario sin revisión. |
| Calidad | pytest, coverage, Ruff, mypy | Pin de versiones tras M0; CI sin red/modelos en suite rápida. |

## Gate de licencias y fiabilidad
Inventario por nombre/versión/licencia/SPDX/URL/uso/distribución/avisos; incluir dependencias transitivas, modelos, fonemizadores, datasets y condiciones de servicios. Revisar SBOM y vulnerabilidades al publicar. MIT cubre código propio, no assets ajenos. Separar proceso o proveedor no garantiza por sí solo evitar obligaciones GPL; revisar modalidad de distribución y combinación. Si no hay proveedor local aprobado, la salida del MVP se bloquea, no se declara cumplida. Evaluar motores con 10 textos ES/EN, CPU, tiempos, memoria, calidad y modo avión. No prometer coste cero para servicios remotos.

## Referencias oficiales consultadas
- Packaging: https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
- Trafilatura: https://pypi.org/project/trafilatura/ y https://trafilatura.readthedocs.io/en/latest/corefunctions.html
- pypdf: https://pypi.org/project/pypdf/
- gTTS: https://github.com/pndurette/gTTS y https://gtts.readthedocs.io/en/latest/module.html
- Piper: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md y https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md
- FFmpeg: https://ffmpeg.org/legal.html
- SSRF: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- Alternativa Kokoro: https://developers.google.com/edge/mediapipe/solutions/audio/text_to_speech/index
