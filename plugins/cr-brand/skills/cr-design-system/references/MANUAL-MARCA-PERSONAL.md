# MANUAL DE MARCA — Carolina Rodríguez, MD

Fuente única de verdad para diseñar cualquier pieza de la **marca personal** de la Dra. Carolina
Rodríguez. Comparte la gramática visual de Longevity Clinical Institute (paleta, tipografía,
motivos) — es la misma mano de diseño — pero es una **marca independiente**: no sustituye a LCI
ni a LAI, y no debe vivir dentro de sus repositorios. Se usa en materiales donde la Dra. habla a
título personal: pacientes propios, redes `@longevitymedicaldoctor`, contenido editorial firmado
por ella.

---

## 1. Paleta (compartida con LCI — mismos HEX)

| Rol | Nombre | HEX |
|---|---|---|
| Oscuro (principal) | Navy | `#2A3649` |
| Claro | Light blue | `#CAD3DD` |
| Medio (contraste) | Azul medio | `#5D768C` |
| Acento | Gold | `#D2B58A` |
| Beige | Cream | `#EDE5DA` |
| Fondo | Paper | `#FBF9F6` |
| Filete | Line | `#E3DACE` |

Navy como principal, azul medio para acentos y resaltados, azul claro y blanco como fondos claros,
gold como apoyo puntual (nunca dominante). **El beige (cream, paper) no se usa como fondo en esta
marca** (regla del 27-dic-2026); la tinta crema del logo sí es correcta. Tokens en
`tokens/colors.css`.

---

## 2. Tipografía

Igual sistema que LCI — dos familias, tres roles:

1. **Mencken Std** — serif editorial. Display emocional: titulares grandes y palabras-acento.
   Cortes: 400, 700, 800 + **Mencken Std Head itálica** 400/800 para acentos.
2. **Poppins** — texto de sistema. Título → Regular · Subtítulo → Medium · Cuerpo → Medium (o
   Light 300 en piezas densas) · Párrafos a resaltar → Italic · Texto especial/botón → Mencken
   Std Text. Cortes: 300/400/500/700 + itálicas.

Patrón firma de titular: palabra-acento en Mencken itálico (azul/crema/oro) + resto en Mencken
bold (blanco/navy). Archivos en `fonts/`, tokens en `tokens/typography.css`.

---

## 3. Logo — jerarquía y uso

Dos formas, un solo sistema (`brand/logos/`):

| Forma | Archivos | Cuándo |
|---|---|---|
| **Wordmark** (principal) | `wordmark_navy_PARA-FONDO-CLARO.png` / `wordmark_crema_PARA-FONDO-OSCURO.png` | «CAROLINA RODRÍGUEZ, MD · LONGEVITY MEDICINE». Úsalo siempre que haya espacio: cabeceras, portadas, firma de cierre. |
| **Sello** (símbolo) | `sello_navy_PARA-FONDO-CLARO.png` / `sello_crema_PARA-FONDO-OSCURO.png` | Monograma circular «CR · LONGEVITY MEDICINE». Para formatos pequeños: foto de perfil en redes, favicon, marca de agua, impresiones pequeñas. |

**Color según fondo:** fondo oscuro → tinta crema (`_crema_PARA-FONDO-OSCURO`). Fondo claro → tinta
navy (`_navy_PARA-FONDO-CLARO`). Ambas son PNG transparentes.

**Archivos anteriores:** `_claro` es la tinta navy (para fondo claro) y `_oscuro` es la tinta crema
sobre una placa navy opaca. Se conservan por compatibilidad; en piezas nuevas, usar los de la tabla.

No se recolorea fuera de estas dos tintas ni se
recompone el lockup.

**Área de reserva:** igual criterio que LCI — X = altura de una mayúscula del wordmark; reserva
mínima 2X alrededor, libre de foto, textura o texto.

**Relación con LCI:** este es el logo **personal** de la Dra., no el institucional. LCI es el
default cuando se habla a nombre de la clínica; este wordmark/sello se usa cuando ella habla a
título propio (contenido editorial, redes personales, materiales para sus pacientes directos).

---

## 4. Estilo fotográfico

Mismo criterio que LCI: expresiones serenas (evitar sonrisas forzadas en piezas institucionales;
en redes personales una sonrisa natural sí es apropiada — es contenido más cercano), iluminación
limpia y fría quita artificios, nunca cálida ni amarilla. Retratos en `brand/identidad/`:

- `retrato-equipo-bn.png` — retrato cuadrado en escala de grises, mismo tratamiento que el resto
  del equipo LCI. Para piezas institucionales/formales.
- `retrato-recorte-color.png` — recorte a color, fondo transparente. Para piezas personales/redes
  donde se quiere la foto compuesta sobre fondo de marca.
- `firma-correo.png` — firma de correo electrónico aprobada (wordmark + foto + contacto).

---

## 5. Contacto

Sistema personal, distinto del institucional de LCI:

- WhatsApp: `(+57) 301 512 39 91`
- Instagram: `@longevitymedicaldoctor`
- Web: `longevitymedicaldoctor.com.co`
- Correo: `longevitymedicaldoctor@gmail.com`

Estos datos van en documentos, firmas y materiales impresos. **En publicaciones de redes no va la
cápsula con web ni WhatsApp** (regla del 29-dic-2026): crea ruido visual.

---

## 6. Motivos visuales firma

Mismo catálogo que LCI (es la misma mano de diseño, "estilo Paola"): barra de **resaltado**
translúcida detrás de una palabra · **caja de borde fino** alrededor de la línea-acento ·
**conector** con nodos para sub-listas · **lista ✓** dorada con
subrayado · **caja de borde dorado** para ofertas/CTA · **bloque de fecha** (oro tracked +
reglas) · **panel de foto vertical** con marca de recorte "+".

No se usan viñetas ✦ ni bolitas: el recurso gráfico es la línea con puntos de Paola.

---

## 7. Inventario

- `tokens/colors.css`, `tokens/typography.css` — tokens de marca.
- `fonts/` — Poppins (300–700 + itálicas) y Mencken Std/Mencken Std Head (400/700/800 + itálicas).
- `brand/logos/` — wordmark y sello, claro/oscuro.
- `brand/identidad/` — retratos y firma de correo.
- `brand/piezas-referencia/` — pieza aprobada de referencia (`post_carolina_presentacion.jpg`).

## 8. Relación con los demás repositorios de marca

Esta marca comparte gramática visual con LCI (`lci-brand-system`) pero vive en su propio
repositorio porque son públicos (personal vs. institucional) y corporativamente distintos.
Repositorios hermanos: `lci-brand-system` (clínica), `lai-brand-system` (academia), `lri-brand-system`
(instituto de investigación), `tlj-brand-system` (The Longevity Journal).
