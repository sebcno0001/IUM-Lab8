# Laboratorium 8 - Jenkins Pipeline

Pipeline CI dla projektu klasyfikacji zbioru Wine zapisany w pliku `Jenkinsfile`.

## Zadanie 1 - szkielet pipeline'u

Pipeline korzysta z obrazu `ium-lab8:1.0` i rozpoczyna pracę od pobrania kodu. Etap `Checkout` musi być pierwszy, ponieważ kolejne etapy używają plików z repozytorium.

```bash
docker build -t ium-lab8:1.0 .
```

## Uruchomienie lokalne

```bash
python -m pip install -r requirements.txt
pytest
python src/train.py
```
