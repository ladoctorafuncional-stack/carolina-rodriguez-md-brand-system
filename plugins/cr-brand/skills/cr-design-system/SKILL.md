---
name: cr-design-system
description: "Sistema de diseño de la marca personal de la Dra. Carolina Rodríguez Morales (Longevity Medicine, @longevitymedicaldoctor). Define su logotipo propio (wordmark + sello, independiente del de LCI), la paleta y tipografía compartidas con Longevity Clinical Institute, y su sistema de contacto personal. Úsalo SIEMPRE que se construya una pieza firmada a título personal por la Dra. (no institucional de LCI/LAI), para que el resultado sea idéntico al estándar de marca aprobado."
---

# Carolina Rodríguez, MD — Sistema de Diseño (motor de marca personal)

Fuente única de verdad de la marca **personal** de la Dra. Carolina Rodríguez. No se inventa
logo, paleta ni tipografía en cada sesión: se toman de este repositorio.

## Cuándo usar este skill (y cuándo no)

Úsalo cuando la pieza habla **a título personal** de la Dra.: contenido editorial firmado por
ella, redes `@longevitymedicaldoctor`, materiales para sus pacientes directos. **No** lo uses
para comunicación institucional de LCI o LAI — ahí el logo y el default son los de esas marcas
(`lci-brand` / `lai-suite`), este wordmark/sello personal no las reemplaza.

## Regla de oro
**Nunca recrear a mano** el logo, los colores ni la tipografía. Partir siempre de:

- `../../../README.md` y `../../../guidelines/MANUAL-MARCA-PERSONAL.md` — el manual completo.
- `../../../brand/logos/` — wordmark y sello, claro/oscuro. Son las dos únicas formas del logo.
- `../../../brand/identidad/` — retratos (B/N institucional y recorte a color) y firma de correo.
- `../../../tokens/colors.css`, `../../../tokens/typography.css` — tokens de marca.
- `../../../fonts/` — Poppins y Mencken Std / Mencken Std Head.

## Paleta (compartida con LCI)

Navy `#2A3649` (principal) · Light blue `#CAD3DD` · Azul medio `#5D768C` (acento/resaltado) ·
Gold `#D2B58A` (apoyo puntual, nunca dominante) · Cream `#EDE5DA` · Paper `#FBF9F6`.
**Regla de la Dra. para las piezas de su perfil: sin beige.** Usar blancos, azules de la paleta o el resaltado; cream/paper solo si ella lo pide.

## Tipografía

Mencken Std (display, titulares, acentos itálicos) + Poppins (texto de sistema). Ver el manual
para la jerarquía exacta de pesos por rol.

## Logo

- **Wordmark** (`brand/logos/wordmark_*.png`) — «Carolina Rodríguez, MD · Longevity Medicine».
  Uso principal, siempre que haya espacio.
- **Sello** (`brand/logos/sello_*.png`) — monograma circular «CR». Formatos pequeños, foto de
  perfil, favicon.

Color según fondo: oscuro → versión `_claro`. Claro → versión `_oscuro`. No se recolorea ni se
recompone el lockup. Reserva mínima 2X (X = altura de una mayúscula del wordmark). En fotos va directo sobre zona limpia (sin caja ni halo), a 108 px de la esquina; nunca sobre cara, pelo, pantallas ni junto a la marca de otro.

## Sin cápsula de contacto (29-dic-2026)
Las piezas **no llevan** la cápsula/pill de contacto (web + WhatsApp + usuario). Solo si la Dra. la pide expresamente.

## Contacto (para firmas y documentos)

WhatsApp `(+57) 301 512 39 91` · Instagram `@longevitymedicaldoctor` · `longevitymedicaldoctor.com.co`
· correo `longevitymedicaldoctor@gmail.com`.

## Antes de entregar cualquier pieza

1. Confirmar que el logo usado es wordmark o sello de `brand/logos/`, sin recomponer.
2. Confirmar que la pieza NO lleva cápsula de contacto (salvo petición expresa); si se muestra contacto, es el personal (no el institucional de LCI).
3. Si la pieza es para una de las clínicas/academias, usar el skill de esa marca, no este.

## Producir piezas gráficas
Se usan el motor y las reglas de `lci-brand-system` (plugin `lci-piezas-graficas`: espaciado medido —23 px entre líneas del título, 42 px título→párrafo, 14 px entre líneas del párrafo—, auditor de pieza, foto a sangre con color real, texto ≥ 30 px, referencias ≥ 20 px, sin palabra sola en la última línea, `CORRECCIONES-28-DIC-2026.md`) con el logo y la paleta de esta marca. Fotos reales de ella: solo encuadre, luz y velo; no cambiar cara, cuerpo, pelo ni ropa; no voltear fotos con letras; no subir originales al repositorio (es público).
