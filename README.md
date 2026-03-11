# AI4Devs Stopwatch – Prueba Técnica

Este proyecto consiste en un cronómetro desarrollado con HTML, CSS y JavaScript puro como parte de la prueba técnica para el puesto de Teaching Assistant del programa AI4Devs (LIDR).

El objetivo fue reproducir el funcionamiento básico de un cronómetro similar al de:
https://www.online-stopwatch.com/

## Funcionalidades

- Start (iniciar el cronómetro)
- Pause / Resume (pausar y continuar)
- Reset (reiniciar a cero)
- Lap (registrar vueltas)

El tiempo se muestra en formato:

HH:MM:SS.CS

HH = horas  
MM = minutos  
SS = segundos  
CS = centésimas

## Cómo ejecutar el proyecto

### Opción 1 – Abrir directamente

1. Descargar el proyecto
2. Abrir el archivo `index.html` en el navegador

### Opción 2 – VS Code + Live Server

1. Abrir la carpeta en Visual Studio Code
2. Instalar la extensión **Live Server**
3. Abrir `index.html`
4. Presionar **Go Live**

## Estructura del proyecto

index.html  
README.md  
IA-USO.md  

Para simplificar la prueba, todo el código del cronómetro se encuentra en el archivo `index.html`.

## Decisiones de diseño

- JavaScript puro (sin frameworks)
- Interfaz simple y clara
- Uso de `Date.now()` para mantener precisión al pausar y reanudar el cronómetro.

## Autor

Joaquín Lamelas