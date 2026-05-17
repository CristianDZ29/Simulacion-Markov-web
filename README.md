# HMM para Análisis de Comportamiento Web en E-commerce

## Descripción del Proyecto
Este proyecto implementa un modelo HMM (Hidden Markov Model) para analizar el comportamiento de usuarios dentro de un entorno de e-commerce.  

El sistema permite:
- Simular sesiones de usuarios.
- Detectar patrones de navegación.
- Identificar puntos de abandono.
- Predecir intención de compra.
- Generar recomendaciones UX.

El modelo trabaja con:
- Estados ocultos: Navegando, Buscando y Comprando.
- Observaciones: Click, Scroll y Compra.

---

# Objetivos
- Simular sesiones de usuarios en un e-commerce.
- Analizar patrones de comportamiento.
- Detectar puntos de abandono.
- Predecir intención de compra.
- Generar métricas y visualizaciones.

---

# Tecnologías Utilizadas
- Python 3
- NumPy
- Pandas
- COLAB

---

# Estructura del Proyecto

```bash
📂 Simulacion-Markov-web
 ┣ 📄 Comportamiento_del_Usuario_Web.ipynb
 ┣ 📄 README.md
```

---

# Instalación y Ejecución

## 1. Clonar el repositorio

```bash
git clone https://github.com/CristianDZ29/Simulacion-Markov-web
cd Simulacion-Markov-web
```

## 2. Instalar dependencias

```bash
pip install numpy pandas matplotlib notebook
```

## 3. Ejecutar Jupyter Notebook o VS Code

```bash
jupyter notebook o .code
```

Abrir el archivo:

```bash
Comportamiento_del_Usuario_Web.ipynb
```
 - la simulación también se puede ejecutar de forma online usando: https://colab.research.google.com/
---

# Funcionamiento del Proyecto

El notebook realiza las siguientes funciones:

1. Simulación de múltiples sesiones de usuarios.
2. Análisis de estados ocultos usando HMM.
3. Cálculo de métricas de conversión.
4. Visualización del comportamiento de usuarios.
5. Predicción de intención de compra.
6. Generación de recomendaciones UX.

---

# Métricas Generadas
- Usuarios totales.
- Tasa de conversión.
- Tiempo promedio por estado.
- Puntos de abandono.
- Funnel de conversión.
- Probabilidad de transición entre estados.

---

# Resultados Obtenidos

## Principales Hallazgos
- Los usuarios pasan más tiempo en el estado **Buscando**.
- El principal punto de abandono es:

```bash
Buscando → Navegando
```

- El modelo puede predecir intención de compra usando secuencias de acciones.
- Los usuarios que convierten realizan más clicks y scroll antes de comprar.

---

# Ejemplo de Predicción

### Entrada

```python
['Click', 'Scroll', 'Click', 'Compra']
```

### Salida esperada

```python
Predicción: Comprará
Score de conversión: 0.65
```

---

# Evidencias de Resultados

Agregar capturas de pantalla de:

- Timeline de intenciones.
- Funnel de conversión.
- Heatmap de transiciones.
- Predicción de conversión.
- Métricas del sistema.

---

# Conclusiones

El uso de HMM permite comprender mejor el comportamiento de los usuarios dentro de un e-commerce. El modelo facilita detectar patrones de navegación, identificar puntos de abandono y generar estrategias de optimización UX. Además, permite predecir probabilidades de compra para apoyar decisiones comerciales y de personalización.

---


Proyecto académico sobre análisis de comportamiento web utilizando Hidden Markov Models (HMM).
