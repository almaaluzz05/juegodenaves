# 🚀 Simulador de Combate Espacial en Consola (`juegodenaves`)

![C++](https://shields.io)
![Platform](https://shields.io)
![Version](https://shields.io)
![License](https://shields.io)

Proyecto desarrollado para la materia **Laboratorio de Programación (5° año 3°)** de la **E.E.S.T. N.º 1 "Eduardo Ader"** (Vicente López). Consiste en un videojuego *arcade* ejecutado en la consola de Windows, diseñado para aplicar los fundamentos de la **Programación Orientada a Objetos (POO)** en C++ mediante el uso de clases (`class`), encapsulamiento (`private` / `public`), constructores y gestión dinámica de objetos.

---

## 📋 Datos Académicos
* **Institución:** E.E.S.T. N.º 1 "Eduardo Ader" — Vicente López
* **Materia:** Laboratorio de Programación
* **Actividad:** Actividad 8 — Introducción a POO (Motor de Juego de Naves)
* **Estudiante:** Alma Lazarte
* **Docente:** Mansilla Muñoz York Elías.

---

## 📂 Estructura del Repositorio
El proyecto respeta estrictamente la arquitectura solicitada para control de versiones:

```text
/juegodenaves/
├── .gitattributes          # Normalización de finales de línea
├── .gitignore              # Exclusiones (.exe, *.out, .vscode/)
├── LICENSE                 # Licencia MIT escolar
├── README.md               # Portada y documentación principal del proyecto
├── CHANGELOG.md            # Historial de versiones del software
├── docs/                   # Documentación Formal
│   ├── InformeEEST1_LPR2026_ACT08_ApellidoNombre_v1.0.0.pdf  # Informe técnico (APA v7)
│   └── manuales/
│       ├── manual_programador_v1.0.0.pdf   # Manual Técnico y arquitectura del código
│       └── manual_usuario_v1.0.0.pdf       # Guía de instalación y controles
├── src/                    # Código fuente en C++
│   └── main.cpp            # Motor principal y definición de clases
└── capturas/               # Evidencias de ejecución
    └── combate_consola.png # Captura de consola con el nombre del piloto en pantalla
```

---

## 🛠️ Arquitectura y Conceptos Aplicados (POO)
El código fuente (`src/main.cpp`) implementa tres clases principales aplicando el principio de **encapsulamiento**:
* **`class Nave`:** Modela la nave del jugador con atributos privados (`x`, `y`, `vidas`) y métodos públicos para renderizar (`pintar()`), limpiar rastro (`borrar()`), desplazarse (`mover()`) y gestionar daño (`reducirVida()`).
* **`class Asteroide`:** Gestiona los obstáculos enemigos, su caída vertical y regeneración aleatoria en pantalla.
* **`class Bala`:** Controla los proyectiles disparados por el jugador y verifica si salen del área visible (`fueraDeRango()`) para liberar memoria dinámica (`delete`).

---

## 🎮 Controles y Ejecución

### Compilación
Para compilar el código fuente desde la terminal usando **MinGW / g++** en Windows:
```bash
g++ src/main.cpp -o juegodenaves.exe
```
*(Nota: El archivo `.exe` resultante es ignorado por Git mediante el archivo `.gitignore`).*

### Controles en Consola
Al iniciar el programa, ingresa tu **Nombre y Apellido** para registrarte como piloto en el HUD superior:

| Tecla | Acción |
| :--- | :--- |
| **`W`** | Mover hacia arriba |
| **`S`** | Mover hacia abajo |
| **`A`** | Mover hacia la izquierda |
| **`D`** | Mover hacia la derecha |
| **`ESPACIO`** | Disparar proyectil |

---
