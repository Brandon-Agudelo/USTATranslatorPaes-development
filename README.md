# USTA Translator Paes - Nasa Yuwe

Aplicación de traducción bidireccional **Español ↔ Nasa Yuwe** desarrollada como proyecto de la USTA, utilizando el modelo de lenguaje NLLB-200 de Meta con fine-tuning para la lengua indígena Nasa Yuwe (Páez).

## Características

- **Traducción bidireccional** Español ↔ Nasa Yuwe
- **Fine-tuning** del modelo NLLB-200-distilled-600M
- **Diccionario interactivo** con capacidad de aprendizaje continuo
- **Entrada por voz** para facilitar la captura de texto
- **Motor gramatical** con reglas específicas del Nasa Yuwe
- **Interfaz web moderna** con diseño premium dark mode

## Tecnologías

- **Backend:** Python, Flask
- **ML/NLP:** PyTorch, Hugging Face Transformers, NLLB-200
- **Frontend:** HTML, CSS, JavaScript
- **Base de datos:** MySQL (XAMPP)

## Instalación

### Prerrequisitos

- Python 3.9+
- XAMPP (MySQL)
- CUDA (opcional, para entrenamiento con GPU)

### Pasos

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/USTATranslatorPaes-development.git
   cd USTATranslatorPaes-development
   ```

2. Crear entorno virtual e instalar dependencias:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   pip install -r requirements.txt
   ```

3. Configurar la base de datos MySQL en XAMPP.

4. Ejecutar la aplicación:
   ```bash
   python app.py
   ```

## Estructura del Proyecto

```
├── app.py                  # Aplicación principal Flask
├── database.py             # Conexión y operaciones con MySQL
├── grammar_engine.py       # Motor de reglas gramaticales Nasa Yuwe
├── translation_model.py    # Modelo de traducción NLLB-200
├── migrate_json_to_db.py   # Script de migración JSON → MySQL
├── core/                   # Módulos core del sistema
│   └── training/           # Pipeline de entrenamiento/fine-tuning
├── data/                   # Diccionario, pares de entrenamiento, índices
├── models/                 # Modelos ML (excluidos del repo)
├── static/                 # Archivos estáticos (CSS, JS, imágenes)
├── templates/              # Plantillas HTML (Jinja2)
├── docs/                   # Documentación
└── requirements.txt        # Dependencias Python
```

## Licencia

Proyecto académico - Universidad Santo Tomás (USTA).
