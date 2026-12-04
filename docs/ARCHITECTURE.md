# AudioPress Core — arquitectura técnica
Versión de diseño 0.3.0 · 2026-12-04 · propuesta para revisión

## 1. Alcance y restricciones
Biblioteca Python y CLI para transformar URL accesible, texto directo y PDF con texto seleccionable en MP3. Español e inglés como matriz inicial, selección manual y detección automática. Motor online opcional y motor offline con voces instaladas. No incluye cuentas, HTTP API, base de datos, GUI, traducción, podcast ni IA generativa. No ejecuta JavaScript de páginas ni elude restricciones. Windows y Linux; Python 3.12 y 3.13 como objetivo, sujeto a verificación de wheels. No asumir Python 3.14 ni GPU obligatoria. El primer incremento URL/texto no es el MVP completo.

## 2. Estilo arquitectónico
Arquitectura hexagonal ligera (puertos y adaptadores); una biblioteca síncrona modular, sin frameworks de servidor. Dependencias de código: CLI / API pública -> casos de uso -> dominio y puertos; adaptadores -> puertos y dominio. El composition root construye dependencias. Ninguna importación de adaptadores desde dominio o casos de uso. No crear clase por cada función: normalización y validación puras pueden ser funciones. No crear repositorios de datos abstractos si no existe persistencia.

```mermaid
flowchart TD
  CLI[CLI] --> ROOT[Composition root / public facade]
  ROOT --> UC[Convert / inspect / voices]
  UC --> D[Domain models and errors]
  UC --> P[Ports]
  ROOT --> AD[Adapters]
  AD --> P
  AD --> EXT[HTTP, HTML, PDF, language, TTS, encoding]
```

## 3. Árbol objetivo (crear según el incremento)
```text
AudioPress/
  pyproject.toml
  README.md
  LICENSE
  .gitignore
  CHANGELOG.md
  CONTRIBUTING.md
  src/audiopress/
    __init__.py          # API pública mínima
    api.py               # fachada y composition root
    cli.py               # argparse, salida y exit codes
    domain/
      models.py          # dataclasses inmutables, enums
      errors.py          # errores tipados, mensajes seguros
    application/
      ports.py           # Protocol, segregados por capacidad
      convert.py         # caso de uso
      inspect.py         # inspección sin síntesis, cuando aporte valor
    processing/
      normalize.py       # Unicode, espacios y párrafos
      segment.py         # división con límites por proveedor
    adapters/
      http.py            # fetch seguro; política de egress
      html.py            # Trafilatura sobre bytes obtenidos
      pdf.py             # pypdf, límites y errores
      language.py        # detector local
      gtts.py            # opcional y experimental
      local_tts.py       # motor elegido tras spike
      audio.py           # validación, ensamblado/encoding
  tests/
    unit/
    contract/
    integration/
    fixtures/
  docs/
    ARCHITECTURE.md
    MVP.md
    TESTING.md
    BACKLOG.md
    TECH_STACK.md
    adr/
  .github/workflows/ci.yml
```
Los nombres describen el destino, no un mandato de crear archivos vacíos. `__init__.py` de subpaquetes según necesidad. `pyproject.toml` define build, dependencias, extras y entrypoint `audiopress`.

## 4. Modelos y contratos (borrador de API, no código listo)
| Tipo | Campos y reglas |
|---|---|
| Source | unión discriminada UrlSource(url), TextSource(text), PdfSource(path); exactamente una entrada |
| Document | text no vacío; title, source_kind, source_url, author opcionales; idioma original opcional; procedencia no inventada |
| LanguageResult | language (BCP 47 o desconocido), indicador de incertidumbre; no fingir confianza calibrada |
| Voice | provider_id, voice_id opaco, locales, offline_capable; no asumir que todos soportan velocidad/acento |
| ConversionOptions | language auto/manual, provider, voice opcional, offline, overwrite=false; output Path fuera del dominio de Document |
| AudioArtifact | path, media_type audio/mpeg, bytes, duración si se mide, proveedor/voz/idioma efectivo y procedencia; no contiene texto completo por defecto |
| Limits | caracteres, bytes HTML/PDF, páginas, tiempo, segmentos; inyectable y validado |

Puertos (firmas ilustrativas con tipos Python):
```python
class HttpFetcher(Protocol):
    def fetch(self, url: str) -> FetchedPage: ...
class HtmlExtractor(Protocol):
    def extract(self, page: FetchedPage) -> Document: ...
class PdfExtractor(Protocol):
    def extract(self, source: Path) -> Document: ...
class LanguageDetector(Protocol):
    def detect(self, text: str) -> LanguageResult: ...
class SpeechSynthesizer(Protocol):
    def voices(self) -> Sequence[Voice]: ...
    def synthesize(self, text: str, voice: Voice, destination: Path) -> SpeechAsset: ...
class AudioEncoder(Protocol):
    def assemble_mp3(self, assets: Sequence[SpeechAsset], destination: Path) -> None: ...
```
`SpeechAsset` indica formato real y ruta temporal; no se exige MP3 a motores que producen WAV. `SpeechSynthesizer` recibe un segmento no vacío dentro de sus límites; devuelve un asset decodificable o error tipado; no borra archivos ajenos ni cambia voz sin autorización. `AudioEncoder` valida todos los assets, ensambla sin perder orden y produce MP3 decodificable o error. Capacidades específicas se negocian antes de invocar; no implementar métodos fingidos. El puerto HTTP recibe solo destinos permitidos y controla cada conexión/redirect. `FetchedPage` incluye bytes acotados, URL final y tipo MIME. El caso de uso recibe políticas, contratos y opciones; no usa `requests`, gTTS o subprocess directamente.

## 5. Flujo de conversión
1. Validar fuente exclusiva, opciones, límite y destino; resolver proveedor explícito. Offline rechaza URL antes de tocar red (se puede usar texto guardado).
2. Obtener fuente: texto directo, fetch HTTP seguro seguido de extracción HTML, o parser PDF. No permitir que el extractor descargue por su cuenta.
3. Normalizar conservando párrafos, números, signos, Unicode y significado; eliminar solo boilerplate identificado. Si vacío, error. PDF escaneado, cifrado o corrupto se rechaza en MVP; no OCR.
4. Resolver idioma: selección explícita prevalece; auto con evidencia suficiente o pedir idioma. Comprobar catálogo y capacidades del motor.
5. Dividir por párrafo/frase y límite del motor, con corte de respaldo para frases largas; no perder ni duplicar texto. Medir límite según unidad del proveedor.
6. Sintetizar segmentos en directorio temporal exclusivo. Por defecto secuencial; sin paralelismo prematuro. No fallback remoto silencioso.
7. Validar assets, ensamblar/recodificar una sola vez cuando sea posible; MP3 nativo puede evitar recodificación si se verifica formato/continuidad. No concatenar bytes arbitrariamente.
8. Validar MP3 mediante decoder/probe y comprobar tamaño/duración positiva. Publicar desde temporal en mismo filesystem, con operación que respete no-overwrite incluso ante carreras. Limpiar temporales al finalizar o fallar. Retornar metadata; no crear resultado exitoso parcial.

## 6. API pública y CLI
API estable documentada a nivel de paquete: `convert(source, *, output, options) -> AudioArtifact`; puede exponerse como fachada `AudioPress` con inyección opcional para pruebas. API final se cierra con M1; internos no son contrato público. Excepciones tipadas: InvalidInput, SourceBlocked, FetchFailed, ExtractionFailed, UnsupportedLanguage, VoiceUnavailable, ProviderUnavailable, AudioEncodingFailed, OutputConflict, ResourceLimitExceeded.

```sh
audiopress convert --url https://example.com/article --language es --provider gtts --output article.mp3
audiopress convert --text 'Hola mundo' --language es --provider local --offline --output hello.mp3
audiopress convert --pdf document.pdf --language auto --provider local --offline --output document.mp3
audiopress voices --provider local
```
Ejemplos futuros, no ejecutables hoy. `--provider` explícito inicialmente; `--offline` exige motor local, no es sinónimo de MP3 descargado. `--overwrite` opt-in. Exit 0 éxito, 2 entrada/opción, 3 fuente, 4 idioma/voz/proveedor, 5 audio/salida, 1 inesperado; KeyboardInterrupt 130. Errores a stderr y sin traceback por defecto. Modo JSON de metadata opcional si se justifica; no imprimir texto privado. Rutas como Path; no shell=True.

## 7. Seguridad, límites y privacidad
- Solo HTTP(S), sin credenciales embebidas, protocolo alternativo ni destinos no públicos; puertos 80/443 inicialmente. Resolver IPv4/IPv6, bloquear loopback/private/link-local/reserved/multicast/no global y variantes, incluidas IPv4 mapeadas. Revalidar cada redirect y conectar a IP validada conservando Host, SNI y validación TLS, o usar transporte/egress equivalente comprobado. No basta validar DNS antes de una segunda resolución. Sin proxies heredados de entorno por defecto. Backend multiusuario exigirá además firewall/egress y worker aislado. Si transporte seguro no está listo, URL remota no se expone a terceros.
- Límites propuestos: 20.000 caracteres, HTML 10 MiB descomprimido, PDF 20 MiB y 200 páginas, 3 redirects, fetch total 30 s, conexión 5 s; revisar con benchmarks. PDF/HTML hostiles pueden consumir RAM/CPU pese al tamaño: subprocess con tiempo/memoria acotados en servidor, no en proceso web. Control de disco, archivos temporales y timeouts de proveedor/subprocess; no reintentos sin límite.
- No guardar texto, URL con query sensible, tokens o contenido en logs. Online es opt-in; informar destino. Fixtures propias o con licencia. No bypass de paywalls; no copiar textos de prueba de medios sin autorización.
- No cargar modelos arbitrarios de fuentes no verificadas; checksum, licencia, versión y descarga explícita. Nada de secretos o binarios grandes en Git.

## 8. SOLID aplicado
S: fetch/extract/synthesize/encode independientes. O: nuevo proveedor mediante adaptador y registro en composition root, sin alterar algoritmo de conversión. L: cada implementación cumple contrato y pruebas; no exigir exportación MP3 nativa ni soportes que no anuncia. I: puertos específicos, lectura inmediata no pertenece al contrato de generación de archivos. D: caso de uso recibe Protocol; adaptadores dependen de abstracciones y no al revés. No herencia artificial.

## 9. Distribución y cambios
Biblioteca con `src` layout, wheel/sdist, SemVer y changelog; dependencias de desarrollo y lock reproducible, rangos compatibles para biblioteca; extras para motores pesados. No publicar PyPI hasta comprobar disponibilidad del nombre. Probar wheel instalado en entorno limpio. GitHub Flow con PR; CI antes de merge, incluso en solitario. Los detalles de licencias están en TECH_STACK.md.
