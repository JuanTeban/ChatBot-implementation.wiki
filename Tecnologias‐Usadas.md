# Tecnologías que Usamos en Tabalux

> **Tabalux** se construyó sobre un conjunto de herramientas modernas y de alto rendimiento. Cada componente fue elegido cuidadosamente para cumplir un rol específico y asegurar que el sistema sea rápido, preciso y robusto.

---

### 🏎️ Procesamiento y Base de Datos

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **Polars** | **Lectura y transformación de datos a alta velocidad.** Lo usamos como la base de nuestro pipeline para asegurar que la preparación de los datos sea lo más eficiente posible. Es mucho más rápido y consume menos memoria que otras alternativas como Pandas. |
| **DuckDB** | **Base de datos analítica donde vive la información.** Aquí guardamos los datos ya procesados para que Tabalux pueda hacer sus consultas. Su integración con Polars es perfecta y su velocidad es impresionante. |

<br>

<div align="center">
  
<img width="1106" height="441" alt="image" src="https://github.com/user-attachments/assets/dfa44491-b4eb-4372-8b94-91d8aa27ee19" />

  <p style="font-size: 0.9em; font-style: italic;">
    Gráfica tomada de <a href="https://betterprogramming.pub/data-duel-pandas-2-0-and-polars-0-17-7-battle-for-supremacy-in-speed-and-syntax-87f062995550" target="_blank">este artículo</a>.
  </p>
</div>

---

### 🧠 Inteligencia y Lógica del Agente

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **LangChain** | **El framework que conecta todo.** LangChain nos da las herramientas base para trabajar con LLMs, especialmente para la selección dinámica de ejemplos, lo que ayuda a Tabalux a entender mejor la intención de cada pregunta. |
| **LangGraph** | **El "cerebro" que permite la autocorrección.** En lugar de un flujo lineal, LangGraph nos deja crear un mapa de estados. Esta es la tecnología clave que permite que Tabalux intente generar una consulta, la valide, y si falla, aprenda del error para intentarlo de nuevo. |

---

### 🧩 Búsqueda Vectorial y Embeddings

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **Sentence Transformers** | **Traducir texto a vectores.** Usamos estos modelos para convertir todo el contexto de las tablas (descripciones, ejemplos, etc.) en un formato numérico que Tabalux pueda usar para encontrar la información más relevante para cada pregunta. |
| **ChromaDB / FAISS** | **Base de datos para la búsqueda semántica.** Aquí guardamos los vectores. Permite que Tabalux busque de forma casi instantánea las tablas que más se parecen a lo que el usuario está preguntando. |