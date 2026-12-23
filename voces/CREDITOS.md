# Voces de los cantos

Generadas con [Piper](https://github.com/OHF-Voice/piper1-gpl) a partir de los
modelos de voz de [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices),
el 21 de diciembre de 2026. En `voces/<voz>/` estan las 44 frases de cada una:
los 10 cantos y los numeros del 0 al 33 para los tantos del envido.

| Carpeta | Modelo | Acento | Licencia |
|---|---|---|---|
| `carlfm/`  | es_ES-carlfm-medium  | España (hombre)   | dominio publico |
| `davefx/`  | es_ES-davefx-medium  | España (hombre)   | CC0 |
| `locutor/` | es_MX-claude-high    | Mexico (hombre)   | Apache 2.0 |
| `daniela/` | es_AR-daniela-high   | Argentina (mujer) | CC BY-SA 4.0 |

**Atribucion:** la voz `daniela` es CC BY-SA 4.0 y pide dar credito. Este
archivo cumple con eso; si se arma una pantalla de creditos en la app, conviene
nombrarla ahi tambien.

La carpeta se llama `locutor` y no `claude` para no confundirla con otra cosa:
el modelo original se llama es_MX-claude.

## Como se regeneran

Se bajan los modelos de piper-voices y se corre `piper` con cada frase. Los
textos estan en el script que las genero; la unica edicion posterior fue
emparejar el volumen de las cuatro voces entre si (loudnorm), sin cambiarles el
tono ni la velocidad.
