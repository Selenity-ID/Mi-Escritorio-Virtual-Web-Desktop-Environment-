# 🖥️ Mi Escritorio Virtual (Web Desktop Environment)

Un entorno de escritorio interactivo y completamente funcional que vive en tu navegador. Construido con **Vanilla JavaScript, HTML5 y CSS3 puro**, sin dependencias externas ni frameworks.

Este proyecto simula la experiencia de un sistema operativo clásico, permitiendo gestionar ventanas, organizar enlaces, tomar notas y personalizar el entorno, todo con persistencia de datos local para garantizar la privacidad del usuario.

---

## ✨ Características Principales

* **Gestor de Ventanas (Window Engine):** Sistema fluido para abrir, arrastrar, redimensionar, maximizar y minimizar múltiples ventanas flotantes.
* **Organizador de Enlaces:** Creación de carpetas personalizadas (con selector de colores) para guardar links. Soporta previsualización embebida mediante `iframes` o apertura en nuevas pestañas.
* **Bloc de Notas Nativo:** Una aplicación de notas estilo cuadrícula. Permite crear, renombrar, editar y eliminar múltiples páginas.
* **Persistencia de Datos (Local Storage):** Todo el estado del escritorio (posición de carpetas, colores, enlaces y contenido de las notas) se guarda automáticamente en el `localStorage` del navegador. 100% privado y del lado del cliente.
* **Menús Contextuales:** Clic derecho personalizado en el escritorio, carpetas y notas para un flujo de trabajo más intuitivo.
* **Barra de Tareas:** Reloj en tiempo real y botones dinámicos para enfocar o restaurar las ventanas minimizadas.

## 🐹 Mascota Virtual Integrada (Máquina de Estados)

El escritorio cuenta con un pequeño hámster virtual de color beige (inspirado en una mascota real, Camilo Capuccino) que habita sobre la barra de tareas. No es solo un GIF; funciona mediante una **máquina de estados en JavaScript** sincronizada con animaciones avanzadas en CSS (`@keyframes`).

* **Lógica Autónoma:** Decide aleatoriamente si correr en su rueda, explorar la pantalla, detenerse a comer una fruta generada dinámicamente o dormir (pausando mecánicamente las animaciones de sus extremidades).
* **Física Básica:** Cuenta con gravedad, detección de colisiones con los bordes de la pantalla e interacciones arrastrables (Drag & Drop).

## 🚀 Tecnologías Utilizadas

* **HTML5:** Estructura semántica.
* **CSS3:** Flexbox, variables CSS, gradientes, transformaciones 3D, pseudo-elementos y animaciones complejas (`@keyframes`).
* **Vanilla JavaScript (ES6+):** Manipulación avanzada del DOM, event listeners, delegación de eventos, JSON parsing y manejo del `localStorage`.

## 🛠️ Instalación y Uso

Al ser un proyecto estrictamente Frontend, no requiere instalación de dependencias ni un servidor backend.

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/Selenity-ID/Mi-Escritorio-Virtual-Web-Desktop-Environment-.git](https://github.com/Selenity-ID/Mi-Escritorio-Virtual-Web-Desktop-Environment-.git)
Abre el archivo index.html en tu navegador web moderno favorito (Chrome, Firefox, Edge, Safari).

¡Comienza a crear carpetas, notas y disfruta de la compañía de la mascota!

👩‍💻 Sobre la Autora
¡Hola! Soy Selene Jimenez, Ingeniera en Sistemas con una fuerte pasión por el diseño, la tecnología y el desarrollo de soluciones eficientes.

Durante más de 6 años trabajé optimizando y automatizando procesos a gran escala, y actualmente estoy enfocada en la creación de aplicaciones creativas, el diseño de interfaces (UI/UX) y la integración de herramientas de Inteligencia Artificial. Me encanta construir proyectos que sean funcionales, ordenados y que ofrezcan una experiencia de usuario única.

📫 ¿Conectamos? Estoy abierta a nuevas oportunidades laborales. Puedes encontrarme en LinkedIn: www.linkedin.com/in/selene-jiménez-8a1269381

Si te gusta este proyecto, no dudes en darle una ⭐ al repositorio.
