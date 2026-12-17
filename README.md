# Analiza użytkowników - Uczenie nienadzorowane 

Projekt obejmuje czyszczenie danych, imputację braków, dzielenie użytkowników na klastry i wyjaśnialność modeli (XAI).

## Zawartość repozytorium
* `Projekt_nienadzorowane.ipynb` - główny notebook z pełną analizą.
* `7. Informatyka - Użytkownicy 1.csv` - surowy zbiór danych wejściowych.
* `7. Informatyka - Użytkownicy czyste.csv` - oczyszczony zbiór danych po preprocessingu.

## Zakres analizy
1. **Preprocessing i imputacja danych** - zajęcie się wartościami odstającymi i uzupełnienie braków medianą.
2. **Skalowanie cech** - przygotowanie danych pod algorytmy oparte na odległościach.
3. **K-Means++ i LDA** - klasteryzacja użytkowników oraz redukcja wymiarów pod prostszą analizę.
4. **SHAP** - wyjaśnienie przypisania do klastrów, w tym wyjaśnienie dla pojedynczego nowo stworzonego użytkownika (`new_guy`).

## Wymagane biblioteki 
Aby uruchomić notebook lokalnie, zainstaluj:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn shap
```
