# 💡 Hello World AI en Jupyter Notebook — Curso *IA en el Aula (Nivel Avanzado)*

**Autora:** Alexandra Moreno Latorre  
**Profesor:** Luis Daniel Benavides Navarro  
**Fecha:** Octubre 2025  
**Curso:** Inteligencia Artificial en el Aula — Nivel Avanzado  
**Institución:** Universidad Escuela Colombiana de Ingeniería Julio Garavito  

---

## 🎯 Descripción del proyecto

Este repositorio contiene los notebooks desarrollados en las **Guías 2 y 3** del curso *IA en el Aula*.  
El objetivo es crear un entorno de trabajo funcional con **Python, Jupyter Notebook y la API de OpenAI**, para ejecutar programas tipo *Hello World AI*, explorar parámetros de generación de texto y aprender a construir prompts controlados mediante el uso de `system`, `temperature` y `max_tokens`.

El trabajo incluye:
- Conexión y configuración del cliente OpenAI mediante archivo `.env`.  
- Creación de un notebook de configuración (`setup_hello_ai.ipynb`).  
- Ejemplo funcional “Hello World AI”.  
- Implementación de la función `ask_model()` para consultas reutilizables.  
- Ejercicios experimentales con distintos parámetros y salidas en formato **JSON**.

---

## 🧩 Requisitos previos

Antes de ejecutar los notebooks, asegúrate de tener:

- **Python 3.10** o superior  
- **Visual Studio Code** o **Jupyter Notebook** instalado  
- Extensiones:
  - *Python* (Microsoft)
  - *Jupyter* (Microsoft)
- **Cuenta activa en [OpenAI](https://platform.openai.com/)** y clave API
- Conexión a Internet

---

## ⚙️ Instalación paso a paso

1. **Clonar o descargar** este repositorio:
   ```bash
   git clone https://github.com/tuusuario/hello_ai_vscode.git
   cd hello_ai_vscode
    ```
2. **Crear entorno virtual**
```bash
python -m venv .venv
```

3. **Activar el entorno**

En Windows:
```bash
.venv\Scripts\activate
```

En macOS/Linux:
```bash
source .venv/bin/activate
```

4. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

Si aún no existe el archivo requirements.txt, puedes generarlo:
```bash
pip install openai python-dotenv jupyter ipykernel
python -m ipykernel install --user --name hello_ai_vscode
pip freeze > requirements.txt
```

Configurar tu clave API
Crea un archivo llamado .env en la raíz del proyecto y agrega tu clave personal:

OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


## 🧠 Estructura del proyecto
```bash
hello_ai_vscode/
├── .env                     # Archivo con la clave API de OpenAI (NO subir)
├── .venv/                   # Entorno virtual de Python
├── hello_ai.ipynb           # Notebook principal (Hello World AI)
├── setup_hello_ai.ipynb     # Notebook de configuración e instalación
├── Guia3Notebook.ipynb  # Notebook con la plantilla ask_model() y ejercicios
├── Guia4Notebook.ipynb  # Notebook 
└── README.md                 # Este documento
```

## 🚀 Ejecución de los notebooks

Abrir VS Code o Jupyter

En VS Code, usa: Ctrl + Shift + P → Jupyter: Create New Jupyter Notebook

Selecciona el kernel: hello_ai_vscode.

Ejecutar paso a paso

Inicia con setup_hello_ai.ipynb para verificar instalación.

Luego abre hello_ai.ipynb para probar la conexión a la API.

Finalmente, ejecuta Guia3Notebook.ipynb para usar la función ask_model().

Verificar salida

El modelo debe responder al Hello World.

Los ejercicios deben mostrar respuestas con variaciones de temperatura y JSON.

## 🧮 Guias ejecutadas 
###  Comandos de la Guia #1

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

### Guia #2 

![alt text](image-7.png)

![alt text](image-8.png)

### Guia #3

- Variación de temperatura
![alt text](image-3.png)

- Respuesta en formato JSON
![alt text](image-4.png)

- Prompt personalizado (área de programación)
![alt text](image-5.png)

- Prueba de longitud (max_tokens)
![alt text](image-6.png)

### Guia #4 
![alt text](image-9.png)

![alt text](image-10.png)


🔒 Buenas prácticas

No compartas tu clave .env.

Reinicia el kernel si cambias de entorno o clave API.

Usa versiones recientes de openai y python-dotenv.


🧑‍💻 Créditos

Proyecto desarrollado por Alexandra Moreno Latorre
Curso: Arquitectura Empresarial
Profesor: Luis Daniel Benavides Navarro
Universidad Escuela Colombiana de Ingeniería Julio Garavito


