# Analiza regulilor de asociere pe seturi de date FAO/WHO GIFT (ECLAT vs. Apriori)

Proiect de analiză a algoritmilor pentru descoperirea regulilor de asociere, comparând algoritmul clasic **Apriori** cu algoritmul **ECLAT** pe microdatele individuale de consum alimentar din **România** (`ROU-00458`) și **Bangladesh** (`BGD-00529`).

## Structură
- `eclat_vs_apriori_fao.ipynb` — preprocesarea datelor, armonizarea adulților (≥ 19 ani), implementarea ECLAT, benchmark-ul Apriori vs. ECLAT și generarea graficelor.
- `requirements.txt` — bibliotecile Python necesare.
- `outputs/` — tabelele CSV și graficele rezultate (opțional).

## Sursa datelor
Datele nu sunt redistribuite în acest repository conform termenilor de utilizare FAO/WHO GIFT. Acestea pot fi descărcate gratuit de la:
- https://www.fao.org/gift-individual-food-consumption/data/en
  - **ROU-00458:** *Romania 2012 DIETA PILOT Adults Study* (Universitatea „Dunărea de Jos” din Galați)
  - **BGD-00529:** *Nutrition Survey of Bangladesh 2017–2018* (INFS, University of Dhaka)

## Rulare
1. Instalați dependențele: `pip install -r requirements.txt`
2. Plasați arhivele `ROU_00458.zip` și `BGD_00529.zip` în directorul principal (sau în Google Colab).
3. Rulați celulele din `eclat_vs_apriori_fao.ipynb`.
