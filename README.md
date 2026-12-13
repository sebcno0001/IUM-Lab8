# Laboratorium 8 - Jenkins Pipeline

Pipeline CI dla projektu klasyfikacji zbioru Wine zapisany w pliku `Jenkinsfile`.

## Zadanie 1 - szkielet pipeline'u

Pipeline korzysta z obrazu `ium-lab8:1.0` i rozpoczyna pracę od pobrania kodu. Etap `Checkout` musi być pierwszy, ponieważ kolejne etapy używają plików z repozytorium.

```bash
docker build -t ium-lab8:1.0 .
```

## Zadanie 2 - instalacja zależności

Projekt korzysta z pliku `requirements.txt`, dlatego etap `Build` tworzy środowisko poleceniem `uv venv` i instaluje pakiety przez `uv pip install`. Narzędzie `uv` wykonuje to samo zadanie co `pip`, ale szybciej rozwiązuje i instaluje zależności.

## Zadanie 3 - lint i testy

Etap `Lint` sprawdza formatowanie i reguły Ruff przed uruchomieniem testów. Umieszczenie go wcześniej pozwala szybko zatrzymać pipeline przy prostym błędzie stylu, bez wykonywania dłuższych testów.

## Zadanie 4 - job Pipeline

Job `lab8-pipeline` jest typu Pipeline i pobiera definicję z pliku `Jenkinsfile` przez opcję `Pipeline script from SCM`.

## Zadanie 5 - zatrzymanie po błędzie

Sprawdziłem działanie zasady fail-fast przez dwa osobne uruchomienia. Błąd formatowania zatrzymał wykonanie na etapie `Lint`, więc testy nie zostały uruchomione. Po poprawieniu formatowania dodałem błędną asercję w teście. W drugim uruchomieniu `Lint` zakończył się poprawnie, a pipeline zatrzymał się na etapie `Test`. Dzięki temu błąd jest widoczny od razu w etapie, którego dotyczy.

## Zadanie 6 - archiwizacja modelu

Po poprawnym przejściu testów uruchamiany jest trening i zapisywany plik `model.pkl`. Blok `post` z warunkiem `success` archiwizuje model tylko wtedy, gdy wszystkie etapy zakończą się powodzeniem. Niepoprawny build nie udostępnia więc pliku, którego wyniku nie można uznać za wiarygodny.

## Uruchomienie lokalne

```bash
python -m pip install -r requirements.txt
pytest
python src/train.py
```
