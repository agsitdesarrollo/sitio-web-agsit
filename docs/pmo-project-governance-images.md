# Imágenes de PMO y Gobierno de Proyectos

Estado: **pending**. No hay imágenes aprobadas; se conservan espacios reservados
en los cuatro paneles de servicio, en español e inglés.

## Especificación común

- Proporción del marco y del archivo: **16:7** en todas las vistas.
- Tamaño recomendado: **1600 × 700 px**; alternativa para mayor densidad: 2400 × 1050 px.
- Formato recomendado: WebP o AVIF optimizado, preferentemente por debajo de 200 KB.
- El marco se ajusta al ancho y alto disponibles sin deformarse. El espacio exterior
  puede variar para conservar el texto y los controles dentro de la pantalla.
- Mantener el asunto principal centrado y sin texto incrustado para compartir la
  imagen entre idiomas. No presentar métricas, clientes o resultados ficticios.

| ID del panel | Qué debe mostrar | Archivo propuesto bajo `public/assets/project-management/` |
| --- | --- | --- |
| `pmo` | Equipo coordinando responsables y seguimiento de varios proyectos desde una oficina de proyectos. | `pmo.webp` |
| `project-governance` | Responsables revisando una decisión, quién autoriza y sus efectos sobre un proyecto. | `project-governance.webp` |
| `portfolio-governance` | Dirección comparando iniciativas y capacidad disponible para acordar prioridades. | `portfolio-governance.webp` |
| `program-governance` | Líderes coordinando decisiones entre proyectos que comparten un objetivo. | `program-governance.webp` |

## Cómo reemplazarlas

1. Colocar los archivos aprobados en la carpeta indicada. No usar `public/_demo-local/`.
2. En `src/data/projectManagementDetail.ts`, localizar el capítulo por su ID en
   ambos idiomas dentro de `pmo-governance`.
3. Añadir `imageSrc: '/assets/project-management/<archivo>.webp'` y cambiar
   `imageStatus: 'pending'` a `imageStatus: 'ready'` en ES y EN.
4. Reemplazar `imageAlt` por una descripción breve de la imagen real en cada idioma,
   sin la frase «Espacio reservado» / «Reserved space».
5. El componente mostrará la imagen en el mismo marco y retirará la etiqueta `pending`.
   Verificar móvil vertical/horizontal y escritorio, así como `pnpm build` y
   `git diff --check`. Los atributos HTML de tamaño son 1600 × 700.

La portada y los paneles de reto, método y resultados no requieren imágenes.

## Respaldo fotográfico

Selección anterior conservada como referencia por si se retoma el uso de fotografías.

| Panel | Foto elegida | Alternativa |
| --- | --- | --- |
| `pmo` | [Diva Plavalaguna](https://www.pexels.com/photo/coworkers-at-meeting-in-office-6147027/) · Pexels License | [Moe Magners](https://www.pexels.com/photo/people-having-a-meeting-at-the-office-7495649/) · Pexels License |
| `project-governance` | [Sora Shimazaki](https://www.pexels.com/photo/focused-diverse-colleagues-checking-documents-in-office-5668830/) · Pexels License | [Sora Shimazaki](https://www.pexels.com/photo/diverse-businesspeople-discussing-project-and-documents-in-office-5673467/) · Pexels License |
| `portfolio-governance` | [Gustavo Fring](https://www.pexels.com/photo/coworkers-looking-at-documents-4872034/) · Pexels License | [Beatriz Cattel](https://unsplash.com/photos/business-meeting-with-people-around-a-conference-table-3tCLyPBSQ5k) · Unsplash License |
| `program-governance` | [MART PRODUCTION](https://www.pexels.com/photo/colleagues-standing-beside-man-at-desk-and-looking-at-laptop-7644007/) · Pexels License | [Tima Miroshnichenko](https://www.pexels.com/photo/colleagues-planning-together-while-looking-at-the-screen-5685890/) · Pexels License |

## Videos descartados por ser metáforas poco claras

El cliente y el Project Manager descartaron las ocho propuestas. A primera vista, las escenas no comunicaban con claridad la actividad de dirección de proyectos ni transmitían un entorno corporativo.

| Panel | Propuesta anterior | Alternativa anterior |
| --- | --- | --- |
| `pmo` | [Fichas de dominó, Ron Lach](https://www.pexels.com/video/hand-of-man-placing-domino-blocks-9760001/) · Pexels License | [Mosaico azul, ArtSqb](https://pixabay.com/videos/background-squares-blue-loop-8795/) · Pixabay Content License |
| `project-governance` | [Visto bueno en un círculo, Kashif_Hussain](https://pixabay.com/videos/tick-check-mark-yes-right-sign-121069/) · Pixabay Content License | [Visto bueno trazado, Arash0111](https://pixabay.com/videos/check-mark-checkmark-yes-positive-169351/) · Pixabay Content License |
| `portfolio-governance` | [Jugada con una pieza negra, Vlada Karpovich](https://www.pexels.com/video/close-up-view-of-a-person-moving-a-chess-piece-6058640/) · Pexels License | [Jugada con una pieza blanca, Vlada Karpovich](https://www.pexels.com/video/a-person-putting-a-chess-piece-on-a-chess-board-6134533/) · Pexels License |
| `program-governance` | [Engranajes animados, Mohamed_hassan](https://pixabay.com/videos/gear-cog-wheel-loading-engine-44225/) · Pixabay Content License | [Engranajes accionados a mano, Mikhail Nilov](https://www.pexels.com/video/food-wood-light-man-9373204/) · Pexels License |
