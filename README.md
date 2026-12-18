# Sejf: sprawdzone wersje

Lista wersji składników asystenta Sejf, które działają razem i zostały sprawdzone w prawdziwej instalacji.

## Po co to repozytorium

Najnowsza wersja programu nie zawsze działa najlepiej. Dlatego Sejf nie aktualizuje się do „najnowszej z internetu”, tylko do wersji z pliku `wersje-sprawdzone.json`. Skrypt `aktualizuj.ps1` z paczki Sejfu sam pobiera ten plik i pokazuje, co można zaktualizować.

## Kiedy wersja trafia na listę

- **Zwykła aktualizacja:** po tygodniu działania bez błędów.
- **Poprawka bezpieczeństwa:** od razu po udanym teście.

## Co jest w pliku

| Pole | Znaczenie |
|---|---|
| `format` | wersja układu pliku; skrypt ze starszej paczki zatrzyma się przy nieznanym |
| `data` | dzień ostatniej zmiany listy |
| `uslugi` | nazwa usługi, obraz Dockera i sprawdzony numer wersji |

Plik zmienia tylko numery wersji. Jeśli obraz na liście różni się od obrazu w Twojej instalacji, skrypt się zatrzyma.
