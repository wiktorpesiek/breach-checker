# Raport podatności obrazów - Breach Checker

- Data skanu: 2026-12-11
- Skaner: Trivy 0.76.0 (aquasec/trivy:0.76.0, wersja przypięta)
- Zakres: podatności HIGH i CRITICAL; obrazy :prod zbudowane z --pull

## Wyniki

| Obraz | Rozmiar | HIGH/CRITICAL - wszystkie | HIGH/CRITICAL - z dostępną poprawką |
|---|---|---|---|
| breach-checker-backend:dev | 230 MB | 56 (56H, 0C) | 9 |
| breach-checker-backend:prod | 211 MB | 56 (56H, 0C) | 9 |
| breach-checker-frontend:przed | 235 MB | 3 (3H, 0C) | 3 |
| breach-checker-frontend:prod | 102 MB | 3 (3H, 0C) | 3 |

## Decyzje

Frontend przebudowano jako multi-stage: Node.js, npm i htmlhint zostają w etapie lint, więc obraz końcowy zmalał z 235 MB do 102 MB i nie zawiera już żadnych pakietów npm (mniejsza powierzchnia ataku, nawet jeśli dziś nie mają one znanych podatności HIGH/CRITICAL). Obraz produkcyjny backendu działa jako użytkownik appuser z serwerem gunicorn; wszystkie jego podatności pochodzą z obrazu bazowego python:3.12-slim (Debian 13), a nie z kodu aplikacji. Oba obrazy przebudowano z --pull: 47 z 56 podatności backendu nie ma jeszcze poprawki w Debianie, więc nie da się ich usunąć przebudową - pozostaje ocena ich wpływu albo zmiana obrazu bazowego (np. distroless); 9 ma poprawkę w Debianie, ale nie trafiła ona jeszcze do opublikowanego obrazu python:3.12-slim. 3 podatności frontendu pochodzą z obrazu bazowego nginx:alpine. Skan będzie powtarzany co tydzień (najbliższy: 2026-12-18) oraz po każdej zmianie Dockerfile lub obrazu bazowego.