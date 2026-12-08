# ⚡ ElectroSim PRO

**Simulador interactivo de fuerzas electrostáticas y campos eléctricos en 1D y 2D.**

ElectroSim PRO es una aplicación web desarrollada como proyecto final para la asignatura de Mecánica y Electromagnetismo. Permite calcular y visualizar las fuerzas eléctricas entre cargas puntuales y el campo eléctrico generado por ellas, aplicando la **Ley de Coulomb** y el **principio de superposición**.

## 🎯 Objetivo

Desarrollar una herramienta interactiva que facilite el estudio de la electrostática mediante cálculos vectoriales y representaciones gráficas, permitiendo analizar diferentes configuraciones de cargas eléctricas.

## ✨ Características principales

- Simulación de sistemas en una dimensión (1D) y dos dimensiones (2D).
- Ingreso de cargas eléctricas positivas y negativas.
- Cálculo de fuerzas individuales y fuerza neta sobre una carga seleccionada.
- Cálculo del campo eléctrico en distintos puntos.
- Obtención de magnitudes, componentes y direcciones de los vectores.
- Gráficas interactivas con representación de cargas y vectores.
- Diferentes modos de visualización para facilitar el análisis.
- Validación de datos para evitar configuraciones incorrectas.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de la aplicación.
- **CSS3:** diseño y estilos de la interfaz.
- **JavaScript:** cálculos físicos, validaciones y funcionamiento.
- **Plotly.js:** generación de gráficas interactivas.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## 🚀 Cómo utilizarlo

1. Abre el enlace del simulador.
2. Selecciona el tipo de simulación: 1D o 2D.
3. Ingresa las cargas eléctricas y sus posiciones.
4. Selecciona la carga que deseas analizar.
5. Introduce al menos tres puntos para evaluar el campo eléctrico.
6. Presiona **CALCULAR** para obtener los resultados.
7. Explora los diferentes modos de visualización de la gráfica.

### Formato de entrada

**Simulación 1D:**
```text
carga,x
5,0
-3,2
```

**Simulación 2D:**
```text
carga,x,y
5,0,0
-3,2,0
4,0,3
```

Las cargas se ingresan en microcoulombs (μC) y las posiciones en metros (m).

## 📚 Fundamento físico

El simulador utiliza principalmente:

- Ley de Coulomb.
- Principio de superposición.
- Campo eléctrico de cargas puntuales.
- Relación entre fuerza eléctrica y campo eléctrico.

La constante de Coulomb utilizada es:

**k = 8.99 × 10⁹ N·m²/C²**

## 📌 Requisitos

- Navegador web moderno.
- Conexión a Internet para cargar la biblioteca Plotly.js.
- No requiere instalación de programas adicionales.

## 👥 Integrantes

- Meza Santos José Enrique
- Olvera May Marian
- Sánchez Ponce Mauricio Alejandro

**Institución:** Instituto Politécnico Nacional  
**Unidad académica:** Escuela Superior de Cómputo (ESCOM)  
**Grupo:** 2CV2

## 🔗 Enlaces del proyecto

- **Simulador web:** [Abrir ElectroSim PRO](https://maualex1706-cell.github.io/Proyecto-final-simulador-de-cargas-el-ctricas/)
- **Repositorio:** [Consultar código fuente](https://github.com/maualex1706-cell/Proyecto-final-simulador-de-cargas-el-ctricas)

## 📄 Documentación

El proyecto cuenta con un reporte técnico que incluye introducción, marco teórico, análisis y diseño del sistema, implementación, manual de usuario, pruebas de validación, resultados y conclusiones.
(Se entregó vía classroom)
