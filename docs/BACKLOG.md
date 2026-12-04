# Backlog de desarrollo — borrador para GitHub Issues
No hay issues creadas. Una issue por incremento comprobable; dependencias explícitas.

| ID | Entrega | Depende | Aceptación mínima |
|---|---|---|---|
| D0 | docs: approve core design | — | docs públicos revisados, sin estrategia privada, PR |
| M0-1 | build: initialize Python package | D0 | instalación editable, entrypoint help, build limpio |
| M0-2 | ci: lint, typing and tests | M0-1 | matriz Windows/Linux, suite inicial verde |
| M0-3 | spike: validate offline TTS and licenses | D0 | ES/EN local, benchmark y licencias; elección ADR |
| M0-4 | spike: safe HTTP transport | D0 | redirects, DNS, IP binding, límites y TLS comprobados |
| M1-1 | feat: domain and conversion contracts | M0-1 | validación, errores, modelos, fakes y test de contrato |
| M1-2 | feat: text conversion vertical slice | M1-1 | texto a MP3 con adaptador de prueba/online experimental, validación y limpieza |
| M1-3 | feat: safe article extraction | M0-4,M1-1 | fetch y extractor independientes, URL a Document, fixtures |
| M1-4 | feat: CLI URL conversion | M1-2,M1-3 | CLI URL/texto a MP3 con códigos y metadata |
| M2-1 | feat: PDF extraction | M1-1 | PDF con texto, error escaneado/cifrado y límites |
| M2-2 | feat: language and voice resolution | M1-1 | ES/EN, auto/manual, voz compatible |
| M2-3 | feat: offline synthesis | M0-3,M1-2,M2-2 | MP3 en modo avión, sin fallback remoto |
| M2-4 | feat: segment and assemble long text | M1-2 | orden y cobertura de texto, decoder válido, límites |
| M3-1 | test: release qualification | M1-4,M2-1,M2-2,M2-3,M2-4 | corpus, cobertura, licencias y wheel instalado |
| M3-2 | release: v0.1.0 | M3-1 | README real, changelog, tag, artefactos, limitaciones |

GitHub Flow: issue -> rama `feat/...` o `docs/...` -> commits convencionales -> PR -> CI/revisión -> merge. Crear inicialmente D0 y M0, no todo el backlog si cambia por los spikes. No publicar código no probado como funcional.
