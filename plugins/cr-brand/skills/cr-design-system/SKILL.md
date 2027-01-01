---
name: cr-design-system
description: "Sistema de diseño de la marca personal Carolina Rodríguez, MD (Longevity Medicine, @longevitymedicaldoctor). Trae logos (wordmark y sello), paleta, fuentes Mencken y Poppins, retratos y manual. Úsala SIEMPRE que se diseñe, diagrame, adapte o revise una pieza firmada a título personal por la Dra. Carolina: post, carrusel, historia, portada, flyer, presentación, documento o firma de correo, y cuando diga «mi marca personal», «mi perfil» o «Carolina Rodríguez MD». NO es para la clínica LCI, la academia LAI, LRI ni The Longevity Journal."
---

# Carolina Rodríguez, MD · Sistema de diseño

Marca personal de la Dra. Comparte la gramática visual de LCI («estilo Paola»), con logo y contacto propios.

## Flujo
1. Leer `references/MANUAL-MARCA-PERSONAL.md` y `references/reglas-comunes.md`.
2. Si hay red, revisar si el repositorio cambió: `git clone --depth 1 https://github.com/ladoctorafuncional-stack/carolina-rodriguez-md-brand-system`. Si difiere, vale el repositorio, salvo las correcciones de abajo. Sin red, basta lo incluido aquí.
3. Mirar los logos y la pieza de referencia antes de componer.
4. Para el catálogo de piezas de Paola y las recetas de foto, apoyarse en `lci-piezas-graficas` y `lci-banco-fotos`, cambiando logo y contacto por los de esta marca.

## Logos (`assets/logos/`)
| Fondo | Archivo |
|---|---|
| Claro | `wordmark_navy_PARA-FONDO-CLARO.png` · `sello_navy_PARA-FONDO-CLARO.png` |
| Oscuro | `wordmark_crema_PARA-FONDO-OSCURO.png` · `sello_crema_PARA-FONDO-OSCURO.png` |
| Placa navy ya hecha | `*_crema_sobre-placa-navy.png` (fondo opaco) |

**Cuidado con el repositorio:** en `brand/logos/` quedan archivos anteriores: `_claro` es la tinta navy transparente y `_oscuro` es la crema sobre placa navy opaca. Usar los nombres de esta tabla. Los PNG crema transparentes se extrajeron de esas placas, sin redibujar.
Son mapas de bits de menos de 900 px: no ampliarlos por encima de su tamaño; para impresión grande, pedir el vector.
Alternar wordmark y sello entre piezas. Reserva mínima: 2X (X = altura de una mayúscula).

## Color
Navy `#2A3649` · Light blue `#CAD3DD` · Azul medio `#5D768C` · Gold `#D2B58A` · Blanco. Tokens en `assets/tokens/colors.css`.
- **No usar beige** (cream `#EDE5DA`, paper `#FBF9F6`) como fondo en esta marca: azules, blanco u otros tonos de la paleta. La tinta crema del logo sí es correcta.
- Gold solo como apoyo puntual.
- Fondos elaborados y con fotografía, no de solo degradado. Que se vean los colores de la comida y las personas.

## Tipografía
Mencken Std (titulares) · Mencken Std Head itálica (palabra acento) · Poppins (texto). `assets/fonts/` y `assets/tokens/typography.css`.
Mencken Head itálica solo existe en 400 y 800: nunca pedir 700.

## Recursos
Línea y puntos de Paola, barra de resaltado que abraza el texto y caja de borde fino. **No usar** viñetas ✦ ni bolitas. Iconos solo de línea.

## Foto y credenciales
- Retratos en `assets/identidad/`.
- Si van credenciales, van las tres: logo Kharrazian y sellos AFMC y CFMC, y no en toda pieza. No están en esta skill: pedirlos o buscarlos, nunca recrearlos.
- `assets/piezas-referencia/post_carolina_presentacion.jpg` sirve por composición y tipografía. No copiar sus viales de terceros ni su precio.

## Contacto (documentos y firmas, no publicaciones)
WhatsApp (+57) 301 512 39 91 · @longevitymedicaldoctor · longevitymedicaldoctor.com.co · longevitymedicaldoctor@gmail.com
