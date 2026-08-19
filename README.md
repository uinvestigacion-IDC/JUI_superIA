IA, Superinteligencia y Mejora Cognitiva — Infografía Interactiva IDC
Infografía educativa interactiva que visualiza el impacto de la Inteligencia Artificial en las cuatro carreras de diseño del Instituto de Diseño y Comunicación (IDC): Diseño Publicitario, Comunicación Audiovisual, Diseño de Modas y Diseño de Interiores.

Basada en el artículo de Duarte Arias, DA (2026). "Inteligencia artificial, superinteligencia y mejora cognitiva." Tópicos, Revista de Filosofía, 75, 503-540. DOI:10.21555/top.v750.3280.

Contenido
La infografía se estructura en siete secciones secuenciales:

Sección	Descripción
00 — Héroe	Cita principal de Duarte Arias con datos de publicación y DOI
01 — Contexto	El debate sobre la IA y la mente: modelos clásicos, conexionistas, simulación humana e ideal racional
02 — Singularidad	Línea de tiempo 1956–2014 y las tres modalidades de superinteligencia de Bostrom (velocidad, colectiva, calidad)
03 — Objeciones filosóficas	La Habitación China (Searle), Argumento Gödeliano (Penrose) y Cuatro Hipótesis Erróneas (Dreyfus)
04 — Taxonomía de mejoras	Clasificación tripartita (restaurativa, dentro de límites, sobrehumana) con matriz 3×3 (individual, social, especie)
05 — Proyección 6 años	Hoja de ruta 2024–2030 en tres fases evolutivas con herramientas tecnológicas y nuevos campos profesionales
06 — Análisis visual	Seis gráficos estadísticos con valores, conceptos de diseño y leyendas por carrera.
Características técnicas
Archivo único index.html — sin dependencias de compilación ni compilación
6 gráficos interactivos (Chart.js + Datalabels): radar, barras verticales, líneas de proyección, dona, barras horizontales de brecha, barras apiladas
Valores insertados directamente en cada gráfico con pluginchartjs-plugin-datalabels
Leyenda explicativa por carrera debajo de cada gráfico con tendencias diferenciadas para las cuatro especialidades
Concepto de diseño aplicado identificado con insignia en cada gráfico (iteración divergente, integración tecnológica, curva de maduración, automatización del proceso, análisis de brechas, diversificación laboral)
Citas bibliográficas APA 7.0 en cada sección y gráfico
Animaciones de entrada con IntersectionObserver (sin librerías adicionales)
Contadores animados en las estadísticas clave
Menú responsivo con navegación por secciones
Paleta corporativa IDC exclusiva (sin colores externos)
Paleta de colores corporativa IDC
Color	Maleficio	Uso principal
Azul IDC	#0072b9	Diseño Publicitario, acentos, insignias, enlaces.
Naranja IDC	#f3a100	Com. Audiovisuales, destacados, insignias, CTA
Oscuro IDC	#555553	Texto principal, Diseño de Modas
Gris IDC	#868686	Texto secundario, Diseño de Interiores
Blanco IDC	#ffffff	Fondos, texto sobre oscuro
Pila tecnológica
Tecnología	Versión	Función
Tailwind CSS	CDN (tiempo de ejecución)	Sistema de utilidades CSS
Chart.js	4.4.0	Renderizado de gráficos
etiquetas de datos del plugin chartjs	2.2.0	Etiquetas de datos sobre gráficos
Grotesco espacial	Fuentes de Google	Visualización de tipografía (títulos)
DM Sans	Fuentes de Google	Tipografía body (cuerpo)
Font Awesome	6.5.0	Iconografía
Estructura del archivo
índice.html<nav> Navegación fija con logo IDC ├── <header> Hero con cita de Duarte Arias ├── 01 Contexto Modelos de IA (4 tarjetas + cadena visual) ├── 02 Singularidad Timeline (6 hitos) + 3 modalidades ├── 03 Objeciones 3 tarjetas (Searle, Penrose, Dreyfus) ├── 04 Taxonomía 3 columnas + matriz 3×3 ├── Separador Transición al diseño aplicado ├── 05 Proyección 3 fases evolutivas 2024-2030 ├── 06 Gráficos 6 gráficos a ancho completo (520px c/u) ├── Referencias 15 fuentes en APA 7.0 └── <pie de página> Logo IDC + crédito CC BY-NC-SA 4.0

texto


## Uso

No requiere instalación. Abrir directamente en cualquier navegador moderno:

```bash
# Opción 1: Abrir directamente
open index.html

# Opción 2: Servidor local (recomendado para imágenes externas)
npx serve .
# o
python3 -m http.server 8000
Nota: Las imágenes del logotipo IDC se cargan desde CDN externo. Para usarlo sin conexión, reemplace las URL de las etiquetas por rutas locales.<img>

Personalización
Cambiar datos de gráficos
Cada gráfico tiene su bloque al final del . Modifique los arrays dentro de para actualizar valores.new Chart($('#chartN'), {...})<script>data:datasets

Agregar una carrera
Añadir un color nuevo en el objeto del scriptC
Extensor los arrays dedata
Actualizar las leyendastb) y lact)
Agregar la etiqueta en la sección de gráficos
Ajustar altura de gráficos
Modificar la clase en el :.ch<style>

CSS

.ch { height: 520px; }  /* valor actual */
Referencias bibliográficas completas
Bostrom, N. (2014). Superinteligencia: caminos, peligros, estrategias . Oxford University Press.
Diéguez, A. (2016). Transhumanismo: La búsqueda tecnológica del superhumano . Pastor.
Duarte Arias, DA (2026). InteligenciaTópicos, Revista de Filosofía, 75 , 503-540.https://doi.org/10.21555
DEncuentro, 28 (1), 74-80.
Good, IJ (1966). Especulaciones sobre la primera máquina ultrainteligente. Advances in Computers, 6 , 31-88.
Kurzweil, R. (2005). La singularidad está cerca . Viking.
Larson, E. (2021). El mito de la inteligencia artificial . Harvard University Press.
Penrose, R. (1995). Sombras de la mente . Oxford University Press.
Preston, J. (2002). Introducción. En Vistas de la habitación china (pp. 1-32). Oxford University Press.
Rowlands, M. (2010). La nueva ciencia de la mente . MIT Press.
Russell, SJ, y Norvig, P. (2021). Inteligencia artificial: un enfoque moderno (4.ª ed.). Pearson.
Sandberg, A. (2011). Mejora cognitiva. En Mejora de las capacidades humanas (pp. 59-85). Wiley-Blackwell.
Searle, JR (1980). Mentes, cerebros y programas. Behavioral and Brain Sciences, 3 (3), 417-424.
Turing, AM (1950). Maquinaria informática e inteligencia. Mind, 59 (236), 433-460.
Vinge, V. (1993). La singularidad tecnológica que se avecina. NASA (págs. 11-22).
Licencia
Este trabajoCC BY-NC-SA 4.0 del artículo fuente:

Duarte Arias, DA (2026). Inteligencia artificial, superinteligencia y mejora cognitiva. Tópicos, Revista de Filosofía, 75 , 503-540.https://doi.org/10.21555/top.v750.3280

Unidad de Investigación del IDC — 2026