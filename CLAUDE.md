# Sitio web — Escuela de Lenguaje Todos los Santos

## Sobre la escuela
- Escuela de lenguaje que atiende a niños y niñas de **3 a 5 años y 6 meses** con trastornos del lenguaje.

## Datos de contacto
> Los campos con `[ ]` están pendientes. No inventes datos: si falta uno, déjalo marcado o pregúntale al usuario.

- **Dirección:** Av. Las Nieves Oriente 0700 (es "Las", no "La")
- **Comuna:** Puente Alto
- **Teléfono y WhatsApp:** +56 9 9450 2092 (en enlaces: `tel:+56994502092` y `wa.me/56994502092`)
- **Correo:** leovargas82@gmail.com

## Jornadas
- **Mañana:** 8:15 a 12:00
- **Tarde:** 13:30 a 17:00

## Estructura del sitio
- 6 páginas: `index.html` (Inicio), `nosotros.html`, `que-hacemos.html`, `equipo.html`, `admision.html`, `contacto.html`.
- Todas usan la misma hoja de estilos: `estilos.css` (los colores están al inicio, en `:root`).
- El logo, el menú y el pie de página están **copiados en las 6 páginas**: si cambias uno, cámbialo en todas. La página actual se marca con `aria-current="page"`.
- Cada página carga las fuentes de Google Fonts en el `<head>` (antes de `estilos.css`).
- Inicio usa `<main class="inicio">` (secciones a todo el ancho: `.hero`, `.seccion-lila`, `.conoce`, `.llamado`); las demás páginas usan el `main` normal (centrado, 50rem).

## Estilo visual ("Alegre y luminoso", elegido en diciembre 2026)
- Debe sentirse cálido, alegre y confiable, **sin ser infantil en exceso**.
- Tipografías: **Fredoka** (títulos) y **Lexend** (texto), de Google Fonts.
- Colores: fondo `#FBF9FF`, texto `#241B3A`, morado `#5B3E96` (botones, enlaces, títulos), lila `#E9E1FA` (cajas), amarillo `#FFD166`, menta `#BDEBD9`, coral `#FFE1D9`.
- Detalles: botones tipo "píldora" con sombra abajo, cajas muy redondeadas (28–32px), olas y manchas de color decorativas.
- En el celular, el menú va dentro de `<details class="menu">` (botón de tres rayitas, sin JavaScript). En pantallas de 900px o más se esconde el botón y el menú se ve en una fila.
- Excepción: el pie de `contacto.html` no tiene el enlace "Ver datos de contacto" (llevaría a la misma página).
- Accesibilidad: tamaños de letra en `rem` (no `px`); borde de teclado oscuro `#241B3A` (`:focus-visible`), amarillo en fondos oscuros (pie y franja morada); títulos en orden (h1 → h2 → h3); contraste mínimo 4,5:1 en textos y 3:1 en bordes.
- Los textos que faltan se marcan con `<span class="pendiente">[Pendiente: ...]</span>` (se ven en amarillo).

## Qué ofrecemos
[ej. fonoaudiología, educadoras diferenciales, niveles medio mayor, NT1, NT2]
<!-- Pendiente: confirmar la lista real con el usuario. -->

## Público
- Familias (mamás, papás y apoderados).
- Muchas personas verán el sitio **desde el celular**: diseñar primero para pantallas pequeñas.

## Reglas del sitio
- Sitio simple, hecho solo con **HTML y CSS** (sin frameworks ni herramientas complicadas).
- **Letra grande** y fácil de leer.
- **Buen contraste** entre el texto y el fondo.
- Todas las imágenes deben tener **texto alternativo** (`alt`) que describa lo que se ve.
- **Lenguaje cercano y sencillo**, pensado para las familias.

## Cómo trabajar conmigo
- Soy principiante: **explícame siempre en palabras simples**, sin tecnicismos (o explicándolos cuando aparezcan).
- Responde en español.
