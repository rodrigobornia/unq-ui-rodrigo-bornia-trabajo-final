# Palabras Encadenadas — Trabajo Final Integrador (UIs - UNQ)

Aplicación web desarrollada en **React + JavaScript** con **Vite** para el Trabajo Final Integrador de Construcción de Interfaces de Usuario (UNQ).

## Descripción del juego

El objetivo es formar la cadena más larga posible de palabras válidas en español antes de que se agote el tiempo:

* La primera palabra puede ser cualquier palabra válida en español.
* A partir de la segunda palabra, cada nueva palabra debe comenzar con la última letra de la palabra anterior (ignorando tildes) y no haberse repetido en la partida.
* Cada letra de una palabra válida suma **1 punto**.
* Cada turno dura **15 segundos** (comienza al ingresar la primera palabra válida y se reinicia a 15s con cada acierto).
* Validación en tiempo real contra la API de la cátedra (`GET https://word-api-hmlg.vercel.app/api/validate`) con mensajes claros ante palabra inexistente, repetida o mal encadenada.
* Incluye reinicio de partida, diseño responsive y un **Top 10 de mejores puntajes** persistido en `localStorage`.

## Requisitos, instalación y ejecución local

### 1. Requisitos previos
Tener instalados en el sistema:
* **Node.js** (versión 18 o superior LTS) — [Descargar](https://nodejs.org/)
* **Git** — [Descargar](https://git-scm.com/)

### 2. Clonar, instalar y ejecutar
Abrí una terminal en la carpeta donde quieras guardar el proyecto y ejecutá:

```bash
git clone [https://github.com/rodrigobornia/unq-ui-rodrigo-bornia-trabajo-final.git](https://github.com/rodrigobornia/unq-ui-rodrigo-bornia-trabajo-final.git)
cd unq-ui-rodrigo-bornia-trabajo-final
npm install
npm run dev
