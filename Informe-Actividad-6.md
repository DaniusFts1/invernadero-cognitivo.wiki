# Uso de una API cognitiva para el control de un invernadero

**Autor:** Danius E. Fuentes Solano

**Institución:** Corporación Universitaria Iberoamericana, Facultad de Ingeniería

**Materia:** Calidad de Software

**Docente:** Dra. Karla Sanchez

**Fecha:** 14 de octubre de 2026

**Descarga del proyecto:** [Repositorio en GitHub](https://github.com/DaniusFts1/invernadero-cognitivo)

---

## Introducción

Los invernaderos modernos dependen de la medición constante de variables ambientales para que estos cultivos se desarrollen de acuerdo a las condiciones establecidas. Cuando la información llega solo en forma de números a una pantalla, quien administra el cultivo es el que deberá estar al pendiente de esta información; para esto existe una alternativa, la cual es que el sistema nos genere los datos en un reporte escrito y así mismo lo comunique en voz alta.

En este documento tendremos la ampliación de una aplicación web que ya leía temperatura y humedad de un invernadero en voz alta. Se solicitaron dos mejoras: incorporar una variable de control, el pH, y producir el reporte en un segundo idioma, por lo cual elegimos inglés.

## Caso de estudio

El caso describe un invernadero dedicado al cultivo de rosas de exportación, donde se controlan la temperatura, la humedad y el pH de la tierra mediante una red de sensores que lee los tres valores de forma constante. La compañía busca que los ingenieros no tengan que interpretar los datos a su juicio, sino que una máquina exprese en lenguaje natural el estado del invernadero.

Los requerimientos son: una aplicación web de consulta remota, lectura de los datos de los sensores (simulada en la primera versión), expresión del estado en lenguaje natural y manejo de dos idiomas en el reporte. La aplicación base mostraba temperatura y humedad, redactaba un reporte («El invernadero tiene Temperatura Normal y Humedad Normal») y lo convertía en voz; faltaba el pH.

## Nueva variable: pH

Se agregó un campo de pH en el `index.html` y su lectura en `script.js`. Como el caso habla del pH de la tierra en un cultivo de rosas, se usó el rango de 6,0 a 6,9 (ligeramente ácido a casi neutro). Las fuentes consultadas no coinciden del todo: la Rose Society of NSW indica entre 6,5 y 6,9, y otros sitios hablan de 6,0 a 6,5 o de 6,0 a 7,0. Por eso el rango es de referencia y se puede ajustar en una sola constante del código.

| Variable | Baja | Normal | Alta |
|---|---|---|---|
| Temperatura (°C) | < 18 | 18 - 28 | > 28 |
| Humedad (%) | < 40 | 40 - 70 | > 70 |
| pH de la tierra | < 6,0 (ácido) | 6,0 - 6,9 | > 6,9 (alcalino) |

## Segundo idioma

Se añadió un selector de idioma (español / inglés). El texto del reporte se construye con plantillas por idioma y la voz se genera con la Web Speech API (`SpeechSynthesisUtterance`), asignando `lang` a `es-CO` o `en-US`. Si el equipo tiene una voz instalada para ese idioma, se selecciona; de lo contrario el navegador usa la predeterminada.

**Nota sobre la API:** la presentación del caso enlaza el servicio de Google Cloud para voz, pero la aplicación se resolvió con la Web Speech API del navegador, que no requiere clave ni cuenta. Es un servicio de texto a voz, que es lo que necesita el reporte hablado.

## Código clave

```javascript
const voz = new SpeechSynthesisUtterance($("reporte").value);
voz.lang = TEXTOS[idioma].lang;           // "es-CO" o "en-US"
window.speechSynthesis.cancel();
window.speechSynthesis.speak(voz);
```

## Resultados

**Captura 1.** Aplicación al abrirse, con los campos vacíos.

![Captura 1: aplicación con los campos vacíos](https://raw.githubusercontent.com/DaniusFts1/invernadero-cognitivo/main/captura1.png.png)

**Captura 2.** Lectura simulada (10 °C, 66 %, pH 5,3) y reporte en español: «El invernadero tiene Temperatura Baja, Humedad Normal y pH Ácido».

![Captura 2: reporte en español](https://raw.githubusercontent.com/DaniusFts1/invernadero-cognitivo/main/captura2.png.png)

**Captura 3.** Lectura simulada (24 °C, 76 %, pH 7,5) y reporte en inglés: «The greenhouse has Normal Temperature, High Humidity and Alkaline pH».

![Captura 3: reporte en inglés](https://raw.githubusercontent.com/DaniusFts1/invernadero-cognitivo/main/captura3.png.png)

## Conclusiones

Esta actividad nos permitió construir una solución a un caso real: un invernadero de rosas de exportación donde la compañía necesitaba una máquina que expresara el estado del cultivo en lenguaje natural, de modo que los ingenieros no tuvieran que interpretar todos los datos por su cuenta.

Esto muestra que un servicio cognitivo de síntesis de voz puede convertir datos técnicos en información comprensible, útil en procesos donde el personal debe actuar sin estar frente a una pantalla. También permitió ver las limitaciones: la voz depende de las voces instaladas en el equipo, los rangos de referencia deben validarse con un especialista agrónomo porque las fuentes no coinciden del todo, y los datos son simulados.

## Referencias bibliográficas

- Speech API Community Group. (2012). *Web Speech API specification*. W3C. https://webaudio.github.io/web-speech-api
- MDN Web Docs. (s. f.). *SpeechSynthesisUtterance: lang property*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance/lang
- MDN Web Docs. (s. f.). *SpeechSynthesisUtterance: voice property*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesisUtterance/voice
- Planeta Formación y Universidades. (s. f.). *Caso estudio API cognitiva* [Presentación de diapositivas]. Google Slides. https://docs.google.com/presentation/d/1tYi30aOGbe3HQbhh_q_uyhjCjlSd3Zuv/edit
- Rose Society of NSW. (s. f.). *Soil improvement and the importance of pH*. https://nsw.rose.org.au/growing-roses/resources/soil-improvement-and-the-importance-of-ph