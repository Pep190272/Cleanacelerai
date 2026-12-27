<div align="center">

<a href="README.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/gb.svg" width="24" alt="English"> English</a> &nbsp;|&nbsp; <a href="README.es.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="24" alt="Español"> Español</a> &nbsp;|&nbsp; <a href="README.ca.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es-ct.svg" width="24" alt="Català"> <b>Català</b></a>

# Cleanacelerai PRO

### Utilitat d'escriptori per a Windows per a la gestió i neteja intel·ligent d'arxius

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![CustomTkinter](https://img.shields.io/badge/CustomTkinter-UI-1F6FEB?style=for-the-badge)](https://github.com/TomSchimansky/CustomTkinter)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

---

<a href="#funcionalitats">Funcionalitats</a> &nbsp;&bull;&nbsp;
<a href="#inici-ràpid">Inici ràpid</a> &nbsp;&bull;&nbsp;
<a href="#arquitectura">Arquitectura</a> &nbsp;&bull;&nbsp;
<a href="#desenvolupament">Desenvolupament</a> &nbsp;&bull;&nbsp;
<a href="#full-de-ruta">Full de ruta</a>

---

</div>

---

## Resum

Cleanacelerai PRO és una aplicació d'escriptori que t'ajuda a mantenir el teu sistema Windows net i organitzat. Combina **classificació d'arxius basada en regles**, **gestió de marcadors del navegador**, **escaneig profund del sistema**, **detecció de duplicats** i **neteja d'arxius brossa** en un únic tauler amb tema fosc.

Construïda amb **Arquitectura Neta/Hexagonal** i el **patró MVP**, el codi és modular, testable i està preparat per afegir-hi noves funcionalitats.

---

## Què fa i què no fa

**Què fa**

- Escaneja carpetes i classifica els arxius per tipus, nivell de risc i acció suggerida, mitjançant regles de paraules clau, extensions i rutes.
- Troba arxius duplicats exactes mitjançant el hash de contingut SHA-256.
- Neteja arxius temporals; els esborrats van a la Paperera de reciclatge (`send2trash`), no són eliminacions permanents.
- Llegeix els arxius de marcadors de Chrome, Edge i Brave, els categoritza i reconstrueix la barra de marcadors.

**Què no fa**

- No utilitza cap model d'aprenentatge automàtic ni un LLM. La classificació es basa en regles (paraules clau, dominis, hashes). Malgrat el nom «Advisor», no s'inclou ni s'invoca cap model d'IA.
- No detecta arxius gairebé duplicats o similars, només contingut idèntic.
- No funciona en macOS ni en Linux; està pensada per a Windows 10/11.
- No garanteix que un suggeriment sigui correcte. Revisa el que proposa abans d'acceptar-ho.
- El reconeixement facial, la classificació TF-IDF, l'arrossegar i deixar anar i els informes de neteja són a la fulla de ruta i no estan implementats.

---

## Funcionalitats

### Assessor de Caos Intel·ligent

L'Assessor de Caos (Chaos Advisor) té tres pestanyes especialitzades:

| Pestanya | Descripció |
|----------|------------|
| **Orden General** | Analitza qualsevol carpeta i classifica els arxius per tipus, nivell de risc i acció suggerida (moure, eliminar, protegir) |
| **Documentos PDF** | Extreu el text dels PDF amb PyMuPDF i els classifica en 10 categories: factures, llibres, tutorials, contractes, informes i més |
| **Limpieza Profunda** | Escaneja els dotfiles i carpetes de configuració del sistema amb una base de coneixement de més de 45 carpetes conegudes. Mostra el nivell de risc, la descripció i recomanacions clares per a cadascuna |

### Gestor de marcadors del navegador

| Funcionalitat | Descripció |
|---------------|------------|
| **Autodetecció** | Troba Chrome, Edge i Brave amb els noms de perfil i els correus |
| **Categorització en 4 nivells** | Regles de domini, paraules clau de contingut, anàlisi de l'estructura de la URL i descàrrega en viu de la pàgina web |
| **12 categories** | Productividad, Desarrollo, IA, Herramientas, Entretenimiento, Redes Sociales i més |
| **Subcategories** | IA/Chatbots, IA/Modelos, Desarrollo/Repos, Desarrollo/Documentacion |
| **Neteja de noms** | Elimina soroll com "- YouTube", "| Medium" i prefixos de chatbots. Màxim 40 caràcters |
| **Detecció d'enllaços morts** | Marca les URL 404/inaccessibles per a la seva neteja |
| **Organització en carpetes** | Reconstrueix la barra de marcadors amb carpetes de categories netes directament a l'arxiu del navegador |
| **Memòria cau persistent** | Els resultats de la categorització profunda es conserven entre sessions |

### Eines bàsiques

| Eina | Descripció |
|------|------------|
| **Duplicate Finder** | Deduplicació basada en el contingut mitjançant hash SHA-256. Estratègia de comparar primer la mida per guanyar velocitat |
| **Temp Cleaner** | Escaneja `%TEMP%`, `%TMP%` i les carpetes temporals de Windows. Esborrat segur amb gestió de permisos |
| **Bulk Renamer** | Reanomenat seqüencial basat en la data, amb suport de patrons |
| **Protection Rules** | Motor de risc multicapa: carpetes del sistema, dotfiles, paraules clau de l'usuari, rutes personalitzades |
| **Dashboard** | KPI en temps real: espai recuperat, nombre de duplicats, nombre d'arxius brossa, registre d'activitat |

---

## Inici ràpid

### Requisits previs

- **Windows 10/11** (64 bits)
- **Python 3.10+** instal·lat

### Instal·lació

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

### Execució

```bash
python -m cleanacelerai.run
```

### Compilar l'executable

```bash
pip install pyinstaller
pyinstaller cleanacelerai.spec
# Output: dist/cleanacelerai.exe
```

---

## Arquitectura

El projecte segueix l'**Arquitectura Hexagonal (Neta)** amb el patró **MVP** (Model-Vista-Presentador):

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

### Decisions de disseny clau

- **Fils**: Totes les operacions pesades (escaneig, hashing, descàrrega web) s'executen en fils daemon. La interfície s'actualitza mitjançant `view.after(0, callback)` per garantir la seguretat entre fils
- **Serveis sense estat**: Els serveis són funcions pures amb callbacks de progrés opcionals. Sense estat compartit
- **Motor de risc**: La protecció multicapa evita l'esborrat accidental d'arxius del sistema, dotfiles i rutes definides per l'usuari
- **Reconstrucció de marcadors**: En lloc d'editar els marcadors per ID (fràgil amb Chrome Sync), l'organitzador extreu totes les URL, les categoritza i reconstrueix la barra de marcadors des de zero

---

## Desenvolupament

### Estructura del projecte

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

### Execució dels tests

```bash
cd cleanacelerai
python -m pytest tests/ -v
```

### Configuració

Els ajustos de l'usuari es desen a `%USERPROFILE%\.cleanacelerai\config.json` (es crea automàticament en la primera execució).

La memòria cau de categorització profunda es desa a `%USERPROFILE%\.cleanacelerai\deep_cache.json`.

---

## Full de ruta

- [x] Chaos Advisor amb interfície de pestanyes
- [x] Classificador de documents PDF (heurística de paraules clau)
- [x] Netejador profund del sistema amb base de coneixement
- [x] Gestor de marcadors amb categorització en 4 nivells
- [x] Detecció d'enllaços morts
- [ ] Reconeixement facial en imatges (OpenCV YuNet + SFace)
- [ ] TF-IDF + scikit-learn per millorar la classificació de documents
- [ ] Suport d'arrossegar i deixar anar
- [ ] Exportació d'informes de neteja

---

## Stack tecnològic

| Component | Tecnologia |
|-----------|-----------|
| Llenguatge | Python 3.11+ |
| Framework d'UI | CustomTkinter 5.x |
| Motor de PDF | PyMuPDF (fitz) |
| Arquitectura | Hexagonal / Neta + MVP |
| Testing | pytest |
| Empaquetatge | PyInstaller |

---

## Crèdits

- Icona de l'aplicació de [icon-icons.com](https://icon-icons.com)
- Construïda amb [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) de Tom Schimansky

---

<div align="center">

**Cleanacelerai PRO** &mdash; Mantén el teu sistema net i organitzat.

</div>
