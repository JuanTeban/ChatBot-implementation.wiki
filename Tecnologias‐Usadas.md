# Tecnologías que Usamos en Tabalux

> **Tabalux** se construyó sobre un conjunto de herramientas modernas y de alto rendimiento. Cada componente fue elegido cuidadosamente para cumplir un rol específico y asegurar que el sistema sea rápido, preciso y robusto.

---

### 🏎️ Procesamiento y Base de Datos

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **Polars** | **Lectura y transformación de datos a alta velocidad.** Lo usamos como la base de nuestro pipeline para asegurar que la preparación de los datos sea lo más eficiente posible. [cite_start]Es mucho más rápido [cite: 11, 16] [cite_start]y consume menos memoria que otras alternativas como Pandas[cite: 14]. |
| **DuckDB** | **Base de datos analítica donde vive la información.** Aquí guardamos los datos ya procesados para que Tabalux pueda hacer sus consultas. [cite_start]Su integración con Polars es perfecta [cite: 38] [cite_start]y su velocidad es impresionante[cite: 38]. |

*Gráfica de ejemplo comparando el rendimiento de Polars.*
<div align="center">
  <img width="1106" height="441" alt="image" src="https://github.com/user-attachments/assets/365af3d4-6ac7-4c1a-9b29-8b8b1782066f" />
</div>
[Tomado de este artículo sobre Polars y Pandas](https://betterprogramming.pub/data-duel-pandas-2-0-and-polars-0-17-7-battle-for-supremacy-in-speed-and-syntax-87f062995550)

---

### 🧠 Inteligencia y Lógica del Agente

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **LangChain** | [cite_start]**El framework que conecta todo.** LangChain nos da las herramientas base para trabajar con LLMs, especialmente para la selección dinámica de ejemplos[cite: 229, 230], lo que ayuda a Tabalux a entender mejor la intención de cada pregunta. |
| **LangGraph** | [cite_start]**El "cerebro" que permite la autocorrección.** En lugar de un flujo lineal, LangGraph nos deja crear un mapa de estados[cite: 156]. [cite_start]Esta es la tecnología clave que permite que Tabalux intente generar una consulta, la valide, y si falla, aprenda del error para intentarlo de nuevo[cite: 208, 211]. |

---

### 🧩 Búsqueda Vectorial y Embeddings

| Tecnología | Rol Principal en Tabalux |
| :--- | :--- |
| **Sentence Transformers** | [cite_start]**Traducir texto a vectores.** Usamos estos modelos para convertir todo el contexto de las tablas (descripciones, ejemplos, etc.) en un formato numérico que Tabalux pueda usar para encontrar la información más relevante para cada pregunta[cite: 142]. |
| **ChromaDB / FAISS** | [cite_start]**Base de datos para la búsqueda semántica.** Aquí guardamos los vectores[cite: 143]. [cite_start]Permite que Tabalux busque de forma casi instantánea las tablas que más se parecen a lo que el usuario está preguntando[cite: 145]. |