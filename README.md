# TFG: Aïllament social

Projecte de treball de final de grau basat en les dades de l'enquesta europea sobre la solitud. Els fitxers CSV contenen 25.646 registres i 208 variables sobre situacions socials, salut, benestar, relacions i altres caracteristiques demografiques i laborals dels participants.

## Estructura del projecte

```text
biblioteca/
  01_exploracio_dades.ipynb  # Exploracio i neteja inicial de les dades
  02_preprocessament_K-mean.ipynb  # Estandarditzacio i execucio de K-means
  02_preprocessament_K-mean_2Clusters.ipynb  # Variant amb dos clústers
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

La carpeta `data/processed/` conté les versions netes o derivades. El notebook d'exploracio genera `eu_loneliness_survey_eu27_processades.csv` eliminant les files de `values_kmeans` que contenen els codis especials `997`, `998` o `999`.

El notebook `biblioteca/02_preprocessament_K-mean.ipynb` classifica la puntuació dels sis ítems De Jong Gierveld (DJG) en tres categories: 0–1 «Not lonely», 2–4 «Moderate loneliness» i 5–6 «Severe loneliness». Exclou aquests sis ítems dels predictors, divideix les dades en entrenament i prova, estandarditza els predictors i ajusta K-means una vegada amb tres clústers. Com que els identificadors dels clústers no són etiquetes, assigna els clústers a les tres categories amb una correspondència única que maximitza els encerts a l'entrenament. Calcula accuracy global, precision, recall i fall-out per categoria al conjunt de prova, així com la matriu de confusió. També mostra una projecció PCA en dues dimensions dels clústers i una anàlisi de les variables que més contribueixen a separar-los segons els centroides estandarditzats. K-means és no supervisat; aquestes mètriques comparen els clústers amb les categories DJG i no el converteixen en un classificador supervisat.

El notebook `biblioteca/02_preprocessament_K-mean_2Clusters.ipynb` és una variant amb `k=2` i dues categories DJG: 0–1 «Not lonely» i 2–6 «Lonely». Exclou els sis ítems DJG dels predictors i calcula les mètriques binàries al conjunt de prova.

El notebook `biblioteca/04_preprocessament_DBSCAN_djg.ipynb` adapta l'anàlisi DJG a DBSCAN i compara les dues seleccions de predictors. DBSCAN pot generar qualsevol nombre de clústers i soroll; els registres de prova s'assignen al punt nucli d'entrenament més proper dins d'`eps`. Les mètriques s'apliquen només als registres assignats i cal interpretar-les juntament amb la cobertura.

## Requisits

- Windows, macOS o Linux.
- Python 3.10 o posterior recomanat.
- Jupyter Notebook o JupyterLab i VS Code amb l'extensio Python i l'extensio Jupyter.
- Paquets principals: `pandas`, `scikit-learn`, `scipy`, `matplotlib`, `jupyter` i `ipykernel`.

## Configuracio de l'entorn

Obriu una terminal a l'arrel del projecte i creeu un entorn virtual.

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas scikit-learn scipy matplotlib jupyter ipykernel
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
python -m pip install pandas scikit-learn scipy matplotlib jupyter ipykernel
python -m ipykernel install --user --name tfg-aillament --display-name "Python (TFG aillament)"
```

## Executar el projecte

Amb VS Code:

1. Obriu la carpeta arrel del projecte.
2. Seleccioneu el kernel **Python (TFG aillament)** al notebook.
3. Obriu el notebook que voleu executar: `biblioteca/01_exploracio_dades.ipynb` per explorar i preparar les dades, o `biblioteca/02_preprocessament_K-mean.ipynb` per executar K-means.
4. Executeu les cel·les amb `Majuscules + Enter` o amb **Run All**.

També podeu executar el notebook amb JupyterLab des de l'arrel del projecte:

```bash
jupyter lab
```

Després, obriu el notebook desitjat a JupyterLab i executeu-ne les cel·les.

El notebook cerca l'arrel del projecte pujant per les carpetes pares fins a trobar `data/raw`. Per aquesta rao es pot obrir des de VS Code o Jupyter sense haver de canviar manualment el directori actual.

## Dades i valors especials

Els valors negatius, grans codis i valors buits poden representar opcions especifices de l'enquesta, com ara «No ho sap», «No aplica» o refus de resposta. Consulteu el fitxer `labels` i el PDF del questionari abans d'interpretar-los.

Al carregar els CSV pot aparèixer un `DtypeWarning` per a algunes columnes mixtes. No impedeix necessariamment l'execucio; el notebook mostra les dades tal com les proporciona cada fitxer.
