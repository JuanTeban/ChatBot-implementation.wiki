# Mejoras a Futuro para Tabalux

> **Tabalux** ya es una herramienta muy potente, pero siempre estamos pensando en cómo llevarla al siguiente nivel. Esta es nuestra hoja de ruta con ideas y planes concretos para hacer el proyecto más robusto y funcional.

---

### 🧠 Lógica y Estabilidad del Agente

* **Refinar el Flujo del Agente (LangGraph)**:
    * Revisar el grafo actual para **simplificar la lógica** y hacerlo más fácil de depurar.
    * Añadir **Mejorar paso de validación intermedios**. Por ejemplo, encontrar la forma más optima para controlarlos.

---

### 📚 Contexto y Optimización

* **Optimizar el Contexto enviado al LLM**:
    * Hacer pruebas para ver **cuál es la cantidad justa de contexto** que se necesita. Quizás enviar 5 tablas de ejemplo es demasiado (y muy costoso). Probar si con las 2 más relevantes es suficiente, o si a veces es mejor enviar solo el esquema sin filas de muestra. El objetivo es **reducir costos y mejorar la velocidad** sin sacrificar demasiada precisión.

* **Facilitar la Carga de Metadatos**:
    * El que cargue los documentos pueda agregar metados. 

---

### ⚙️ Usabilidad y Mantenimiento


* **Crear un Script de "Salud" del Sistema**:
    * Un script simple (`revisar_sistema.py`) que verifique que todo está en orden: si se puede conectar a la base de datos, si el vector store está cargado y si la clave del API del LLM es válida. Esto ayuda a detectar problemas rápidamente sin tener que ejecutar todo el flujo.