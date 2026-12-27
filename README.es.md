<div align="center">

<a href="README.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/gb.svg" width="24" alt="English"> English</a> &nbsp;|&nbsp; <a href="README.es.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="24" alt="Español"> <b>Español</b></a> &nbsp;|&nbsp; <a href="README.ca.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es-ct.svg" width="24" alt="Català"> Català</a>

# Cleanacelerai PRO

### Utilidad de escritorio para Windows para la gestión y limpieza inteligente de archivos

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![CustomTkinter](https://img.shields.io/badge/CustomTkinter-UI-1F6FEB?style=for-the-badge)](https://github.com/TomSchimansky/CustomTkinter)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

---

<a href="#funcionalidades">Funcionalidades</a> &nbsp;&bull;&nbsp;
<a href="#inicio-rápido">Inicio rápido</a> &nbsp;&bull;&nbsp;
<a href="#arquitectura">Arquitectura</a> &nbsp;&bull;&nbsp;
<a href="#desarrollo">Desarrollo</a> &nbsp;&bull;&nbsp;
<a href="#hoja-de-ruta">Hoja de ruta</a>

---

</div>

---

## Resumen

Cleanacelerai PRO es una aplicación de escritorio que te ayuda a mantener tu sistema Windows limpio y organizado. Combina **clasificación de archivos basada en reglas**, **gestión de marcadores del navegador**, **escaneo profundo del sistema**, **detección de duplicados** y **limpieza de archivos basura** en un único panel con tema oscuro.

Construida con **Arquitectura Limpia/Hexagonal** y el **patrón MVP**, el código es modular, testeable y está preparado para añadir nuevas funcionalidades.

---

## Qué hace y qué no hace

**Qué hace**

- Escanea carpetas y clasifica los archivos por tipo, nivel de riesgo y acción sugerida, mediante reglas de palabras clave, extensiones y rutas.
- Encuentra archivos duplicados exactos mediante el hash de contenido SHA-256.
- Limpia archivos temporales; los borrados van a la Papelera de reciclaje (`send2trash`), no son eliminaciones permanentes.
- Lee los archivos de marcadores de Chrome, Edge y Brave, los categoriza y reconstruye la barra de marcadores.

**Qué no hace**

- No utiliza ningún modelo de aprendizaje automático ni un LLM. La clasificación se basa en reglas (palabras clave, dominios, hashes). A pesar del nombre «Advisor», no se incluye ni se invoca ningún modelo de IA.
- No detecta archivos casi duplicados o similares, solo contenido idéntico.
- No funciona en macOS ni en Linux; está pensada para Windows 10/11.
- No garantiza que una sugerencia sea correcta. Revisa lo que propone antes de aceptarlo.
- El reconocimiento facial, la clasificación TF-IDF, el arrastrar y soltar y los informes de limpieza están en la hoja de ruta y no están implementados.

---

## Funcionalidades

### Asesor de Caos Inteligente

El Asesor de Caos (Chaos Advisor) tiene tres pestañas especializadas:

| Pestaña | Descripción |
|---------|-------------|
| **Orden General** | Analiza cualquier carpeta y clasifica los archivos por tipo, nivel de riesgo y acción sugerida (mover, eliminar, proteger) |
| **Documentos PDF** | Extrae el texto de los PDF con PyMuPDF y los clasifica en 10 categorías: facturas, libros, tutoriales, contratos, informes y más |
| **Limpieza Profunda** | Escanea los dotfiles y carpetas de configuración del sistema con una base de conocimiento de más de 45 carpetas conocidas. Muestra el nivel de riesgo, la descripción y recomendaciones claras para cada una |

### Gestor de marcadores del navegador

| Funcionalidad | Descripción |
|---------------|-------------|
| **Autodetección** | Encuentra Chrome, Edge y Brave con los nombres de perfil y los correos |
| **Categorización en 4 niveles** | Reglas de dominio, palabras clave de contenido, análisis de la estructura de la URL y descarga en vivo de la página web |
| **12 categorías** | Productividad, Desarrollo, IA, Herramientas, Entretenimiento, Redes Sociales y más |
| **Subcategorías** | IA/Chatbots, IA/Modelos, Desarrollo/Repos, Desarrollo/Documentacion |
| **Limpieza de nombres** | Elimina ruido como "- YouTube", "| Medium" y prefijos de chatbots. Máximo 40 caracteres |
| **Detección de enlaces muertos** | Marca las URL 404/inaccesibles para su limpieza |
| **Organización en carpetas** | Reconstruye la barra de marcadores con carpetas de categorías limpias directamente en el archivo del navegador |
| **Caché persistente** | Los resultados de la categorización profunda se conservan entre sesiones |

### Herramientas básicas

| Herramienta | Descripción |
|-------------|-------------|
| **Duplicate Finder** | Deduplicación basada en el contenido mediante hash SHA-256. Estrategia de comparar primero el tamaño para ganar velocidad |
| **Temp Cleaner** | Escanea `%TEMP%`, `%TMP%` y las carpetas temporales de Windows. Borrado seguro con gestión de permisos |
| **Bulk Renamer** | Renombrado secuencial basado en la fecha, con soporte de patrones |
| **Protection Rules** | Motor de riesgo multicapa: carpetas del sistema, dotfiles, palabras clave del usuario, rutas personalizadas |
| **Dashboard** | KPI en tiempo real: espacio recuperado, número de duplicados, número de archivos basura, registro de actividad |

---

## Inicio rápido

### Requisitos previos

- **Windows 10/11** (64 bits)
- **Python 3.10+** instalado

### Instalación

```bash
# Clone the repository
git clone https://github.com/Pep190272/Cleanacelerai.git
cd Cleanacelerai

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Ejecución

```bash
python -m cleanacelerai.run
```

### Compilar el ejecutable

```bash
pip install pyinstaller
pyinstaller cleanacelerai.spec
# Output: dist/cleanacelerai.exe
```

---

## Arquitectura

El proyecto sigue la **Arquitectura Hexagonal (Limpia)** con el patrón **MVP** (Modelo-Vista-Presentador):

```
cleanacelerai/
  src/
    domain/          # Enums, dataclasses, constants, risk evaluator (pure logic, no I/O)
    services/        # Stateless business logic (scanning, classifying, organizing)
    infrastructure/  # OS operations (file system, config persistence, model cache)
    ui/
      views/         # Passive CustomTkinter widgets (zero business logic)
      presenters/    # Coordinate services with views, manage threading
```

### Decisiones de diseño clave

- **Hilos**: Todas las operaciones pesadas (escaneo, hashing, descarga web) se ejecutan en hilos daemon. La interfaz se actualiza mediante `view.after(0, callback)` para garantizar la seguridad entre hilos
- **Servicios sin estado**: Los servicios son funciones puras con callbacks de progreso opcionales. Sin estado compartido
- **Motor de riesgo**: La protección multicapa evita el borrado accidental de archivos del sistema, dotfiles y rutas definidas por el usuario
- **Reconstrucción de marcadores**: En lugar de editar los marcadores por ID (frágil con Chrome Sync), el organizador extrae todas las URL, las categoriza y reconstruye la barra de marcadores desde cero

---

## Desarrollo

### Estructura del proyecto

```
cleanacelerai/
  __init__.py              # Version: 25.0.0
  run.py                   # Entry point
  src/
    main.py                # App initialization
    domain/
      models.py            # FileInfo, DuplicateGroup, DocumentCategory, DeepCleanRisk, ...
      constants.py         # Colors, system folders, keywords, risk mappings
      risk_evaluator.py    # Multi-layer file risk classification
    services/
      bookmark_manager.py  # 4-tier categorization, name cleaning, organize, dead links
      chaos_advisor.py     # Folder analysis with heuristics
      deep_scanner.py      # System folder scanner with knowledge base
      document_classifier.py  # PDF text extraction + keyword classification
      duplicate_finder.py  # SHA-256 content deduplication
      temp_cleaner.py      # Windows temp folder scanning
      file_renamer.py      # Batch renaming
    infrastructure/
      config_service.py    # JSON config in ~/.cleanacelerai/
      file_system.py       # Safe deletion (handles read-only, long paths)
      model_manager.py     # Model cache on D: drive
    ui/
      main_window.py       # Top-level orchestrator
      views/               # 7 passive views (dashboard, duplicates, advisor, ...)
      presenters/          # 6 presenters with threading
  tests/                   # pytest unit tests
```

### Ejecución de los tests

```bash
cd cleanacelerai
python -m pytest tests/ -v
```

### Configuración

Los ajustes del usuario se guardan en `%USERPROFILE%\.cleanacelerai\config.json` (se crea automáticamente en la primera ejecución).

La caché de categorización profunda se guarda en `%USERPROFILE%\.cleanacelerai\deep_cache.json`.

---

## Hoja de ruta

- [x] Chaos Advisor con interfaz de pestañas
- [x] Clasificador de documentos PDF (heurística de palabras clave)
- [x] Limpiador profundo del sistema con base de conocimiento
- [x] Gestor de marcadores con categorización en 4 niveles
- [x] Detección de enlaces muertos
- [ ] Reconocimiento facial en imágenes (OpenCV YuNet + SFace)
- [ ] TF-IDF + scikit-learn para mejorar la clasificación de documentos
- [ ] Soporte de arrastrar y soltar
- [ ] Exportación de informes de limpieza

---

## Stack tecnológico

| Componente | Tecnología |
|------------|-----------|
| Lenguaje | Python 3.11+ |
| Framework de UI | CustomTkinter 5.x |
| Motor de PDF | PyMuPDF (fitz) |
| Arquitectura | Hexagonal / Limpia + MVP |
| Testing | pytest |
| Empaquetado | PyInstaller |

---

## Créditos

- Icono de la aplicación de [icon-icons.com](https://icon-icons.com)
- Construida con [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) de Tom Schimansky

---

<div align="center">

**Cleanacelerai PRO** &mdash; Mantén tu sistema limpio y organizado.

</div>
