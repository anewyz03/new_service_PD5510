#Dokumentacja wdrożenia usługi medycznej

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

cat > README.md << 'EOF'
#Dokumentacja wdrożenia usługi medycznej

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


