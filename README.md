Prototyp działa w 100% lokalnie — żadne dane nie wychodzą poza Twój komputer. Pierwsza konfiguracja zajmuje ok. 5 minut, a każde kolejne uruchomienie kilkanaście sekund.

Czego potrzebujesz na start
Zainstalowany Python (wersja 3.10 lub nowsza) oraz Visual Studio Code (jeśli ich nie masz, zazwyczaj są dostępne w firmowym Centrum Oprogramowania / Software Center bez praw administratora).

Folder z prototypem centrum_dokumentow zawierający dokładnie taki układ plików:
centrum_dokumentow/
├── prototyp.py
└── .streamlit/
    └── config.toml

Pierwsze uruchomienie (krok po kroku):
Zapisz folder lokalnie — poza OneDrive

Wciśnij jednocześnie klawisze Windows + R, wpisz dokładnie %USERPROFILE% i naciśnij Enter.

Rozpakuj lub wklej folder centrum_dokumentow bezpośrednio w otwartym oknie (obok folderów Dokumenty, Pulpit i OneDrive, a nie w ich środku — synchronizacja OneDrive potrafi blokować pliki podczas instalacji).

Weryfikacja: Kliknij pusty obszar na pasku adresu u góry okna — ścieżka powinna wyglądać jak C:\Users\TwojLogin\centrum_dokumentow i nie zawierać słowa OneDrive.

Otwórz folder i terminal w Visual Studio Code

Uruchom Visual Studio Code, wybierz z górnego menu File → Open Folder... i wskaż C:\Users\TwojLogin\centrum_dokumentow.

Jeśli pojawi się pytanie „Do you trust the authors...”, kliknij Yes, I trust the authors.

Otwórz dolny terminal: z górnego menu wybierz Terminal → New Terminal (lub wciśnij Ctrl + ~).

Weryfikacja: Na dole ekranu widać wiersz poleceń zakończony ścieżką ...\centrum_dokumentow>.

Sprawdź, jaką komendą reaguje Python (test PATH)

Wpisz w terminalu i naciśnij Enter:
python --version

Jeśli wyświetli się numer wersji (np. Python 3.13.0), używaj dalej słowa python.

Jeśli wyskoczy czerwony błąd (Python nie jest dodany do zmiennej PATH), wpisz zamiast tego:
py --version

Weryfikacja: Terminal wypisał napis Python 3.x.x. Jeśli zadziałało dopiero py, w kolejnym kroku użyj py zamiast python. (Jeśli obie komendy zawiodły, zobacz punkt 1 w sekcji „Rozwiązywanie problemów” poniżej).

Utwórz lokalne środowisko wirtualne (.venv)

Środowisko .venv to izolowany podfolder na biblioteki potrzebne wyłącznie temu prototypowi — nie zmienia żadnych ustawień na laptopie.

Wpisz w terminalu i naciśnij Enter (poczekaj kilkanaście sekund):
python -m venv .venv
(albo py -m venv .venv, jeśli w kroku 3 zadziałało py).

Weryfikacja: W lewym panelu VS Code pojawił się nowy folder .venv, a terminal wrócił do gotowości wpisywania poleceń bez czerwonego błędu.

Aktywuj środowisko .venv

Wpisz poniższą komendę i naciśnij Enter:
.\.venv\Scripts\Activate.ps1

Jeśli na firmowym laptopie pojawi się czerwony komunikat o blokadzie skryptów PowerShell, wpisz najpierw tę komendę (działa tylko dla bieżącego okna i nie wymaga praw administratora), a potem powtórz aktywację:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1

Weryfikacja: Na samym początku linii w terminalu pojawił się napis (.venv).

Zainstaluj wymagane biblioteki (streamlit i pandas)

To jedyne dwie biblioteki potrzebne do działania prototypu (wszystkie zależności pomocnicze zainstalują się automatycznie). Wpisz w terminalu i naciśnij Enter:
python -m pip install streamlit pandas

Poczekaj 1–2 minuty, aż pobieranie i instalacja się zakończą.

Weryfikacja: Na końcu logów widać komunikat Successfully installed ..., a kursor wrócił do nowej linii z (.venv).

Uruchom prototyp

Wpisz w terminalu i naciśnij Enter:
python -m streamlit run prototyp.py

Uwaga przy pierwszym starcie: Jeśli terminal wyświetli pytanie o adres e-mail (Email:), zostaw pole puste i po prostu naciśnij Enter.

Weryfikacja: W terminalu pojawił się adres Local URL: http://localhost:8501, a przeglądarka otworzyła stronę z prototypem.

Wyłączanie i kolejne uruchomienia
Wyłączanie: Kliknij w okno terminala w VS Code i wciśnij Ctrl + C (lub zamknij VS Code).

Kolejne uruchomienie (nie instalujesz już nic ponownie):

Otwórz folder centrum_dokumentow w VS Code i włącz Terminal → New Terminal.

Wpisz kolejno dwie komendy:
.\.venv\Scripts\Activate.ps1
python -m streamlit run prototyp.py

Rozwiązywanie najczęstszych problemów na laptopie służbowym
Ani python, ani py nie działa (brak Pythona w PATH):
Sprawdź, czy Python jest zainstalowany na dysku, wpisując w terminalu:
dir "$env:LOCALAPPDATA\Programs\Python\Python*\python.exe"

Jeśli terminal zwróci ścieżkę (np. C:\Users\TwojLogin\AppData\Local\Programs\Python\Python313\python.exe), użyj jej w cudzysłowie tylko raz w kroku 4 do utworzenia .venv:
& "C:\Users\TwojLogin\AppData\Local\Programs\Python\Python313\python.exe" -m venv .venv

Blokada PowerShell nie pozwala uruchomić Activate.ps1:
Pomiń całkowicie aktywację i wywołuj Pythona bezpośrednio z folderu .venv:
.\.venv\Scripts\python.exe -m pip install streamlit pandas
.\.venv\Scripts\python.exe -m streamlit run prototyp.py

Błąd certyfikatu SSL lub sieci przy pip install (firmowe proxy):
Uruchom instalację z flagami zaufanych hostów PyPI:
python -m pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org streamlit pandas

Przeglądarka nie otworzyła się automatycznie:
Skopiuj z terminala adres http://localhost:8501 i wklej go ręcznie do paska adresu w Edge lub Chrome.
