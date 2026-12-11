\# Zadanie 7 – Wiktor Pesiek



Uwaga: skany wykonano narzędziem Docker Scout (docker scout cves) zamiast Trivy - z powodu braku miejsca na dysku pobranie bazy Trivy zakończyło się awarią Docker Desktop. Odpowiednikiem opcji --ignore-unfixed jest --only-fixed.



\## 1. Raport podatności (obrazy :prod po --pull)



frontend:prod - bez --only-fixed:

```

9 vulnerabilities found in 5 packages

&#x20; CRITICAL  1

&#x20; HIGH      8

```

frontend:prod - z --only-fixed:

```

9 vulnerabilities found in 5 packages

&#x20; CRITICAL  1

&#x20; HIGH      8

```

backend:prod - bez --only-fixed:

```

3 vulnerabilities found in 1 package

&#x20; CRITICAL  0

&#x20; HIGH      3

```

backend:prod - z --only-fixed:

```

3 vulnerabilities found in 1 package

&#x20; CRITICAL  0

&#x20; HIGH      3

```



\--pull praktycznie nie zmienił wyników: dla backendu obraz bazowy python:3.12-slim miał ten sam digest co wcześniej, więc wynik jest identyczny jak dla :dev (3 × openssl). Dla frontendu --pull pobrał nowszy digest nginx:alpine, ale wersje podatnych pakietów (openssl, zlib, musl, busybox, libxml2) pozostały te same - poprawki istnieją w repozytoriach dystrybucji, ale nie zostały jeszcze wbudowane w opublikowane obrazy bazowe. Duża różnica między frontend :przed a :prod wynika z multi-stage (usunięcie Node.js), a nie z --pull.



\## 2. Utwardzenie kontenera w działaniu



(uzupełnimy)



\## 3. Sekret w usuniętym pliku



(uzupełnimy)

