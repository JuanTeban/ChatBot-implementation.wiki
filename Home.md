<div align="center">
  <img src="https://github.com/user-attachments/assets/b9118532-61d2-4200-bcb3-d38cf5077f1c" alt="Logo de Tabalux" width="120" />
  <h1>Bienvenido a la Wiki de Tabalux</h1>
</div>

---

> **Tabalux** es una solución de inteligencia artificial diseñada para transformar tus preguntas en consultas SQL precisas y funcionales. Más que un simple traductor, Tabalux es un asistente que **entiende tus datos, razona sobre ellos y se corrige a sí mismo si se equivoca**.

El objetivo de este proyecto es ofrecer una herramienta potente y transparente, construida con la mejor tecnología disponible, que te permita conversar con tu base de datos de una forma completamente nueva.

---

## ✨ Nuestra Forma de Pensar

La clave para que **Tabalux** sea tan preciso es la calidad de la información que le proporcionamos. Nuestra arquitectura se basa en tres pilares:

1.  **Una Base de Datos Rápida y Bien Pensada**: Usamos **Polars** para procesar los datos a toda velocidad y **DuckDB** para guardarlos de una manera que Tabalux pueda "entender" fácilmente. Priorizamos tablas pequeñas y vistas lógicas sobre una única tabla gigante y confusa.

2.  **Contexto Completo para el Agente**: No solo le decimos a Tabalux los nombres de las columnas. Le damos un contexto enriquecido con todo lo que necesita saber:
    * **La Estructura**: El código `CREATE TABLE` de cada tabla.
    * **El Significado**: Explicaciones claras de qué es cada tabla y columna.
    * **Ejemplos Reales**: Le mostramos ejemplos de datos, rangos y valores para que se haga una idea real del contenido de la base de datos.

3.  **Un "Cerebro" que Aprende**: Usamos **LangGraph** para que Tabalux pueda operar en ciclos. Esto le permite:
    * Crear una consulta SQL.
    * Probarla directamente en la base de datos.
    * Si falla, analizar el porqué del error.
    * Intentar corregir la consulta basándose en ese error. ¡Así aprende sobre la marcha!

<br>

## 🚀 ¿Qué hay en esta Wiki?

| Sección | Descripción |
| :--- | :--- |
| **[[Tecnologías que Usamos\|Tecnologias-Usadas]]** | Conoce las herramientas que hacen posible a Tabalux y por qué las elegimos. |
| **[[Cómo Funciona por Dentro]]** | Una explicación a fondo de la arquitectura, desde los datos hasta el razonamiento. *(Próximamente)* |
| **[[Guía de Implementación]]** | Los pasos para que puedas instalar y probar Tabalux en tu propio entorno. *(Próximamente)* |
| **[[Mejoras a Futuro]]** | Las ideas y planes que tenemos para que Tabalux sea cada día mejor. |