# Proyecto Diseño de Pruebas - Urban Routes

Este proyecto contiene el diseño y documentación de pruebas basadas en los requisitos de la aplicación **Urban Routes**, específicamente para la función de **compartir automóvil**. El objetivo es analizar los requisitos, definir clases de equivalencia, diseñar casos de prueba y representarlos gráficamente mediante mapas mentales y diagramas de flujo.

---

## 📂 Estructura del repositorio

- **MapasMentales/**
  - Mapa mental de la función **Agregar licencia de conducir**.
  - División en dos ramas principales:
    - **Interfaz**: cómo debería verse cada elemento de la ventana emergente.
    - **Funcionalidad**: cómo deberían comportarse los elementos (entradas correctas e incorrectas).
  - ⚠️ Solo se incluye el campo *Agregar licencia de conducir* y su ventana emergente.  
    No se documentan otras partes del formulario (tarifas, método de pago, mapa de navegación, etc.).

- **ClasesEquivalencia_CasosdePrueba/**
  - Definición de **clases de equivalencia** y **valores límite** para los campos:
    - **Nombre**
    - **Apellido**
  - Incluye valores de prueba para escenarios positivos y negativos, organizados por clases.

- **DiagramasFlujo/**
  - Diagrama de flujo para seleccionar la **velocidad del automóvil compartido** en función de la hora de salida.
  - Este diagrama representa únicamente la lógica de selección de velocidad, no el cálculo completo del viaje.

- **CasosPrueba/**
  - Diseño de pruebas para calcular la **duración (T)** y el **precio** del viaje:
    - Fórmulas utilizadas:
      - `T = S / V` (Duración = Distancia / Velocidad)
      - `Precio = T * precio por minuto`
    - Se definen clases de equivalencia para los parámetros **distancia** y **hora de salida**.
    - Se incluyen valores de prueba que validan la correcta aplicación de las fórmulas.

---

## 🎯 Objetivos del proyecto

- Analizar y descomponer los requisitos de Urban Routes para la función de compartir automóvil.
- Documentar de manera clara y organizada:
  - Mapas mentales
  - Diagramas de flujo
  - Clases de equivalencia
  - Casos de prueba
- Facilitar la trazabilidad entre requisitos, diseño y pruebas.
- Proporcionar ejemplos prácticos para fortalecer el perfil profesional en QA manual.

---

## 🛠️ Herramientas utilizadas

- **Excel**: para definir clases de equivalencia y valores límite.
- **Diagramas de flujo**: para representar la lógica de selección de velocidad.
- **Mapas mentales**: para organizar requisitos y funcionalidades de la interfaz.
- **GitHub**: para la gestión y publicación del proyecto.

---

## ✅ Notas importantes

- Evitar espacios y acentos en nombres de carpetas y archivos (usar guiones bajos o guiones).
- La rama principal del repositorio es **main** (no usar master).
- Antes de hacer `git commit`, siempre ejecutar:
  ```bash
  git add -A
  git status
