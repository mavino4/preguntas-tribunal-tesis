# Preguntas del Tribunal · Defensas de Economía (UMSA)

**Sitio:** https://mavino4.github.io/preguntas-tribunal-tesis/

Una guía para preparar la defensa de tesis en la Carrera de Economía de la UMSA. Reúne lo que preguntó el tribunal en **164 defensas públicas**, grabadas entre septiembre de 2020 y marzo de 2022. Son **1614 preguntas** de **118 docentes**, ordenadas por mención, por docente, por defensa y por tema, con la respuesta que dio cada postulante.

> Análisis independiente hecho con IA a partir de grabaciones públicas. **No es un sitio oficial de la UMSA.**

---

## Cómo usar la página

La página tiene cuatro pestañas.

### 1. Por mención (vista inicial)
Muestra el **Top 10 de preguntas más frecuentes** de cada mención:

| Mención | Defensas |
|---|---|
| Desarrollo Productivo | 51 |
| Economía Financiera | 44 |
| Gestión de Proyectos y Presupuestos | 43 |
| Análisis Económico | 13 |
| Proyecto de investigación (PETAENG) | 11 |
| Tesis de maestría | 1 |
| Tesis doctoral | 1 |

Cada tarjeta trae:
- una **formulación representativa** de la pregunta;
- una **barra de progreso** con el porcentaje de defensas de la mención en que apareció;
- un consejo de **cómo prepararla**;
- un desplegable con **cada vez que se preguntó**: quién preguntó, en qué defensa, la respuesta del postulante y un enlace al **minuto exacto del video**.

👉 *Úsala primero.* Elige tu mención y prepara una respuesta para cada una de las 10 preguntas.

### 2. Por docente
Muestra una ficha de cada docente que integró un tribunal. Hay un buscador, por nombre o por tema de pregunta, y un filtro para ver solo a quienes participaron en dos o más defensas.

La ficha de cada docente incluye:
- un **perfil** de lo que suele preguntar;
- los **temas** de sus preguntas, en un gráfico de barras;
- **todas sus preguntas, defensa por defensa**.

👉 *Úsala cuando ya conozcas a tu tribunal*, para anticipar el estilo de preguntas de cada integrante.

### 3. Por defensa
Lista las 164 defensas agrupadas por mención. Puedes filtrarlas por mención y buscarlas por postulante, tema o docente.

Cada tarjeta muestra:
- la fecha y la nota;
- el tema de la tesis;
- el tribunal, con el rol de cada docente;
- el enlace al video;
- todas las preguntas que se hicieron en esa defensa.

👉 *Úsala para buscar defensas de temas parecidos al tuyo* y ver qué se les cuestionó.

### 4. Por tema
Agrupa las preguntas en 15 categorías:
- marco teórico;
- metodología e hipótesis;
- modelo econométrico;
- aporte y propuesta;
- contexto del sector;
- sistema financiero;
- macroeconomía;
- forma y redacción;
- entre otras.

Al elegir un tema, se ven todas sus preguntas y quién las hizo.

👉 *Úsala para reforzar un capítulo concreto de tu tesis.*

---

## Cómo se construyó

```
YouTube ──► Descarga ──► Transcripción ──► Extracción ──► Clasificación ──► Mención ──► Top 10 ──► Página
```

1. **Fuente.** Se usaron las defensas públicas del canal de YouTube [CARRERA DE ECONOMIA FCEF UMSA](https://www.youtube.com/channel/UClNwX-G5MGvfCziFRfg_v4w). Las miniaturas, que muestran al tutor y al tribunal, sirvieron para priorizar qué videos descargar.
2. **Descarga.** Los videos se descargaron con `yt-dlp` en lotes pequeños.
3. **Transcripción.** Se usaron los subtítulos automáticos de YouTube. Además, se detectaron las láminas de la exposición con OCR, para separar la presentación de la ronda de preguntas.
4. **Extracción.** Un modelo de lenguaje (Claude) leyó cada transcripción e identificó:
   - a los participantes: postulante, tutor, relator, tribunal y presidente;
   - cada **pregunta**, con su contexto, la **respuesta** del postulante, los comentarios del tribunal y el **minuto del video**;
   - la calificación final.
5. **Consolidación.** Se unificaron los nombres de los docentes, que aparecen con distintas grafías y grados, y se generó un perfil de lo que pregunta cada uno.
6. **Clasificación.** Cada pregunta se asignó a una de 15 categorías temáticas. También se agruparon las preguntas que piden lo mismo para encontrar las recurrentes.
7. **Mención de cada defensa.** Se buscó en este orden:
   1. la ficha de la tesis en el **Repositorio Institucional de la UMSA**, cruzando autor y título;
   2. lo que se dice en la grabación;
   3. como último recurso, una estimación a partir del tema de la tesis.

   Los proyectos PETAENG y las tesis de maestría y doctorado se agrupan por tipo de defensa.
8. **Top 10 por mención.** Dentro de cada mención, el modelo agrupó las preguntas equivalentes y las ordenó según en cuántas defensas aparecen.
9. **Página.** Es un sitio estático: `index.html` lee `data.json` y no necesita servidor.

## Limitaciones

- Las preguntas y respuestas son **paráfrasis generadas por IA** a partir de transcripciones automáticas. Pueden tener errores en nombres, cifras o matices. **Cada una enlaza al minuto del video para verificarla.**
- Las 164 defensas son las que estaban publicadas en el canal. No son todas las defensas de la carrera.
- Algunas menciones son **estimadas** por el tema de la tesis, porque no se encontró la ficha ni se dijo la mención en la grabación.
- Los perfiles de los docentes resumen solo lo que preguntaron en estas defensas.

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `index.html` | La página: HTML, CSS y JavaScript en un solo archivo. |
| `data.json` | Defensas, docentes, preguntas, categorías y el top 10 por mención. |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal cual. |

Para verla sin conexión, sirve la carpeta con un servidor local. Abrir `index.html` con doble clic no funciona, porque el navegador bloquea la lectura de `data.json`.

```
python -m http.server 8000
# y abre http://localhost:8000
```

---

Sitio elaborado por [Marco Antonio Vino Chipana](https://www.linkedin.com/in/mavino) · Contacto: marco.antonio.vino@gmail.com
