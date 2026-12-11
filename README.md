# Dokumentacja wdrożenia usługi medycznej

Repozytorium dokumentuje rozwój nowej usługi medycznej (mobilne pobieranie krwi w domu pacjenta) z użyciem systemu kontroli wersji Git i platformy GitHub.

Przedmiot: System kontroli wersji | Autorka: Aneta Wyzga | Numer słuchacza: 5510

## Opis usługi i dokumenty w projekcie

Usługa umożliwia pacjentom wykonanie badań krwi w domu, bez wizyty w punkcie pobrań. Dokumenty w repozytorium:
- `opis_uslugi.txt` - opis usługi, cele i korzyści dla pacjentów,
- `plan_wdrozenia.txt` - etapy wdrożenia usługi,
- `ryzyka.txt` - potencjalne ryzyka,
- `kampania_marketingowa.txt` - plan kampanii (powstał w gałęzi `marketing`),
- `ankieta_pacjentow.txt` - ankieta dla pacjentów (gałąź `marketing`),
- `images/logo.png` - logo usługi (plik binarny).

## Instrukcje pracy z repozytorium

Pobranie repozytorium:

`git clone git@github.com:anewyz03/new_service_PD5510.git`

Nawigowanie po gałęziach: `git branch` (lista), `git switch marketing` (przełączenie), `git switch main` (powrót).

Przywracanie wcześniejszych wersji: `git log --oneline` (historia), `git restore --source=<hash> -- plik.txt` (przywrócenie pliku), `git switch --detach v1.0` (przejście do oznaczonej wersji v1.0).

## Uzyte polecenia Git

- `git init`, `git clone` - tworzenie i pobieranie repozytorium,
- `git add`, `git commit` - dodawanie plików do indeksu i zatwierdzanie zmian,
- `git status`, `git log` - sprawdzanie stanu i historii,
- `git switch -c`, `git merge` - tworzenie i scalanie gałęzi,
- `git tag -a` - oznaczenie wersji v1.0,
- `git remote add`, `git push` - połączenie z GitHubem i wysyłanie zmian.

## Napotkane problemy

- **Błąd przy tworzeniu pliku w terminalu** Wpisywanie treści pliku poleceniem `cat` z `EOF` nie kończyło się, bo znacznik końca nie został wpisany poprawnie. Rozwiązałam to przerwaniem polecenia skrótem Ctrl+C, usunięciem plików z błędnymi nazwami i ponownym wklejeniem całej komendy.
- **Błąd `outside repository` przy `git add`.** Przyczyną była literówka w nazwie pliku (`/gitignore` zamiast `.gitignore`). Po poprawieniu nazwy polecenie zadziałało.
- **Błąd `Repository not found` przy `git push`.** Przyczyną był nieprawidłowy adres zdalnego repozytorium (błędny login w adresie URL). Poprawiłam go poleceniem `git remote set-url origin` i ponownie wykonałam `git push`.

## Tryb scalenia gałęzi marketing

Gałąź `marketing` została scalona z `main` w trybie **fast-forward**. Git przesunął wskaźnik `main` na ostatni commit gałęzi `marketing` i nie utworzył osobnego commita scalającego, a historia pozostała liniowa. W zadaniu GIT_7 obie gałęzie miały własne, różne commity (zmiany w `README.md`), więc Git musiał wykonać scalenie trójstronne z commitem scalającym i konfliktem do rozwiązania. Tutaj na `main` nie pojawiły się żadne nowe commity po utworzeniu gałęzi `marketing`, więc fast-forward był możliwy, a Git wybiera go domyślnie, gdy się da.



## Napotkane problemy


