# TFG: Aïllament social

Projecte de treball de final de grau basat en les dades de l'enquesta europea sobre la solitud. Els fitxers CSV contenen 25.646 registres i 208 variables sobre situacions socials, salut, benestar, relacions i altres caracteristiques demografiques i laborals dels participants.

## Estructura del projecte

```text
biblioteca/
  01_exploracio_dades.ipynb  # Exploracio i neteja inicial de les dades
codis/                       # Programacio i analisis futurs
data/
  raw/
    eu_loneliness_survey_eu27_labels.csv
    eu_loneliness_survey_eu27_values.csv
  processed/                 # Dades transformades o preparades, si s'exporten
  EU-Loneliness-Survey_eu_loneliness_survey_quest_eu27.pdf
Backups/                     # Versions anteriors del notebook
```

## Origen de les dades

Les dades provenen del conjunt **EU Loneliness Survey**, disponible al portal de dades del Joint Research Centre de la Comissio Europea: https://data.jrc.ec.europa.eu/dataset/82e60986-9987-4610-ab4a-84f0f5a9193b

Es tracta d'una enquesta realitzada als 27 estats membres de la Unio Europea. Els registres de les dates d'inici i final mostren respostes recollides el novembre de 2022.

El projecte inclou tres fitxers originals:

- `eu_loneliness_survey_eu27_labels.csv`: els mateixos registres amb les etiquetes llegibles per a paisos, respostes categoriques i altres valors.
- `eu_loneliness_survey_eu27_values.csv`: els mateixos registres codificats amb valors numerics quan correspon.
- `EU-Loneliness-Survey_eu_loneliness_survey_quest_eu27.pdf`: el questionari de l'enquesta utilitzada per a definir les preguntes i les opcions de resposta.

Els dos CSV tenen les mateixes 208 columnes i 25.646 files. La diferencia principal es que el fitxer `labels` facilita la lectura i el fitxer `values` conserva una representacio codificada mes adequada per a certs calculs.

La carpeta `data/processed/` esta reservada per a versions netes o derivades. El cod actual no escriu automaticament cap fitxer en aquesta carpeta.

## Requisits

- Windows, macOS o Linux.
- Python 3.10 o posterior recomanat.
- Jupyter Notebook o JupyterLab i VS Code amb l'extensio Python i l'extensio Jupyter.
- Paquets principals: `pandas`, `jupyter` i `ipykernel`.

## Configuracio de l'entorn

Obriu una terminal a l'arrel del projecte i creeu un entorn virtual.

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas jupyter ipykernel
python -m ipykernel install --user --name tfg-aillament --display-name "Python (TFG aillament)"
```

Si PowerShell no permet activar el virtualenv, executeu una vegada:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### macOS i Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install pandas jupyter ipykernel
python -m ipykernel install --user --name tfg-aillament --display-name "Python (TFG aillament)"
```

## Executar el projecte

Amb VS Code:

1. Obriu la carpeta arrel del projecte.
2. Seleccioneu el kernel **Python (TFG aillament)** al notebook.
3. Obriu `biblioteca/01_exploracio_dades.ipynb`.
4. Executeu les cel·les amb `Majuscules + Enter` o amb **Run All**.

També podeu executar el notebook amb JupyterLab des de l'arrel del projecte:

```bash
jupyter lab
```

Després, obriu `biblioteca/01_exploracio_dades.ipynb` i executeu totes les cel·les.

El notebook cerca l'arrel del projecte pujant per les carpetes pares fins a trobar `data/raw`. Per aquesta rao es pot obrir des de VS Code o Jupyter sense haver de canviar manualment el directori actual.

## Dades i valors especials

Els valors negatius, grans codis i valors buits poden representar opcions especifices de l'enquesta, com ara «No ho sap», «No aplica» o refus de resposta. Consulteu el fitxer `labels` i el PDF del questionari abans d'interpretar-los.

Al carregar els CSV pot aparèixer un `DtypeWarning` per a algunes columnes mixtes. No impedeix necessariamment l'execucio; el notebook mostra les dades tal com les proporciona cada fitxer.
