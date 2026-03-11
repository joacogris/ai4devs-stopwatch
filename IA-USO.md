# Uso de Inteligencia Artificial durante el desarrollo

Este proyecto fue desarrollado con apoyo de herramientas de Inteligencia Artificial para acelerar el proceso de desarrollo, analizar una referencia existente y validar algunas decisiones técnicas.

La IA fue utilizada como herramienta de apoyo dentro del proceso de desarrollo, pero las decisiones finales sobre la implementación y la estructura del proyecto fueron tomadas de manera consciente para mantener una solución simple, clara y alineada con los requisitos de la prueba.

---

# Modelo de IA utilizado

Durante el desarrollo utilicé:

- ChatGPT (OpenAI)

La herramienta fue utilizada para:

- comprender mejor el contexto de la prueba técnica
- analizar la aplicación de referencia
- estructurar la solución inicial
- revisar la lógica del cronómetro
- simplificar la implementación final
- redactar la documentación del proyecto

---

# Proceso de uso de IA

El uso de IA se dio en distintas etapas del desarrollo.

## 1. Contexto de la prueba

En primer lugar utilicé la IA para comprender mejor qué buscaba evaluar la prueba técnica.

**Prompt utilizado**

Analiza esta prueba técnica para el puesto de Teaching Assistant AI4Devs y explícame qué aspectos se evalúan además del funcionamiento del cronómetro.

Esto permitió identificar que la prueba no evaluaba únicamente programación, sino también:

- claridad del código
- simplicidad de la solución
- organización del repositorio
- capacidad de documentar el uso de IA

---

## 2. Investigación de la referencia

Luego utilicé IA para analizar la aplicación que se menciona como referencia en la prueba:

https://www.online-stopwatch.com/

**Prompt utilizado**

Analiza esta aplicación y explícame cuáles son las funcionalidades principales de un cronómetro online.

A partir de ese análisis identifiqué los elementos básicos que debía replicar:

- display claro y visible
- botón para iniciar y pausar el cronómetro
- reinicio del tiempo
- flujo de interacción simple
- registro de vueltas (lap)

También permitió identificar elementos que no eran necesarios para esta prueba, como sonidos, publicidad o funcionalidades adicionales.

---

## 3. Implementación inicial

Una vez entendido el contexto, utilicé IA para generar una primera propuesta de implementación técnica.

**Prompt utilizado**

Crear un cronómetro simple utilizando únicamente HTML, CSS y JavaScript que incluya las funciones Start, Pause, Resume, Reset y Lap.

La primera solución propuesta estaba organizada en tres archivos separados:

- index.html
- styles.css
- script.js

Esta estructura era correcta desde el punto de vista técnico y mantenía una buena separación entre estructura, estilos y lógica.

---

## 4. Simplificación de la solución

Posteriormente decidí simplificar la implementación para facilitar las pruebas rápidas y la ejecución directa del proyecto.

Por ese motivo pedí adaptar la solución a un único archivo.

**Prompt utilizado**

Prefiero una versión en un único archivo index.html. ¿Puedes integrar el HTML, CSS y JavaScript en un solo archivo?

La versión final del proyecto se implementó entonces en un único archivo:

- index.html

Esta decisión simplifica la ejecución del proyecto y permite probarlo fácilmente desde el navegador o usando Live Server en VS Code.

---

## 5. Generación de documentación

Finalmente utilicé IA como apoyo para estructurar la documentación del proyecto.

**Prompt utilizado**

Ayúdame a redactar un README.md y un IA-USO.md claros para esta prueba técnica.

Esto permitió organizar la documentación del proyecto de manera clara y estructurada.

---
# Revisión de seguridad del código

Durante el desarrollo también utilicé la IA para revisar si la implementación del cronómetro podía presentar algún riesgo básico de seguridad.

**Prompt utilizado**

En el código del cronómetro desarrollado en HTML y JavaScript, ¿hay alguna cuestión de seguridad que deba revisar o tener en cuenta?

---

# Respuesta obtenida y análisis

La respuesta indicó que, al tratarse de una aplicación completamente estática, los riesgos de seguridad son muy bajos.

El proyecto no incluye:

- backend
- autenticación de usuarios
- almacenamiento de datos
- llamadas a APIs externas
- dependencias de terceros

Por lo tanto, la superficie de ataque es mínima.

Sin embargo, se identificaron algunas buenas prácticas que se cumplen en la implementación:

- No se inserta contenido HTML dinámico proveniente del usuario.
- La manipulación del DOM se realiza utilizando `createElement` y `textContent`.
- No se utilizan funciones como `innerHTML` para insertar contenido externo.

Por ejemplo, las vueltas (laps) del cronómetro se agregan mediante creación de nodos del DOM:

```javascript
const li = document.createElement("li");

---

# Ejemplo de respuesta de IA descartada o modificada
  
  La primera solución propuesta por la IA utilizaba una estructura en tres archivos:

- index.html
- styles.css
- script.js

Aunque esa estructura es técnicamente correcta y común en proyectos web, decidí modificarla para esta prueba y trabajar con un único archivo.

También descarté otras sugerencias que incluían:

- mayor complejidad visual
- funcionalidades adicionales no solicitadas
- lógica más extensa de la necesaria

Preferí mantener una solución simple y clara que cumpla correctamente con los requisitos del ejercicio.

---

# Reflexión personal

La IA fue utilizada como una herramienta para:

- analizar la referencia proporcionada
- estructurar la solución técnica
- acelerar el desarrollo
- mejorar la documentación

Sin embargo, el código final fue revisado y ajustado para asegurar claridad, simplicidad y correcto funcionamiento.

claor que la IA o el uso de la misma ha permitido acelerar el proceso, de codigo , pero las decisiones finales sobre el diseño y la implementación han sido tomadas de manera consciente para mantener una solución sencilla, legible y fácil de revisar.

