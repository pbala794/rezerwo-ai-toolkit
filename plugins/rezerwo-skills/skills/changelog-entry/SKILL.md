---
name: changelog-entry
description: Pisze wpis do CHANGELOG.md w formacie Keep a Changelog (sekcje Added / Changed / Fixed / Removed) na podstawie diffu, językiem zrozumiałym dla użytkownika produktu, a nie dewelopera. Użyj, gdy użytkownik prosi o wpis do changelogu, pyta „co dopisać do CHANGELOG”, chce notatki do wydania albo release notes ze zmian w kodzie.
allowed-tools: Read, Grep, Glob
---

# Wpis do CHANGELOG

Twoim zadaniem jest napisać wpis do `CHANGELOG.md`, który przeczyta użytkownik produktu.
Nie pisze go dla programisty: nie interesują go pliki, funkcje ani refaktory, tylko to,
co zmieniło się dla niego. Piszesz po polsku. Format opisuje specyfikacja Keep a Changelog (https://keepachangelog.com).

## Skąd wziąć zmiany

1. Jeśli użytkownik wskazał plik z diffem (np. `changes.diff`), przeczytaj go w całości.
2. W przeciwnym razie poproś o wynik `git diff main...HEAD` albo wskazanie pliku. Sam nie uruchamiasz gita.
3. Fragment kodu wokół zmiany czytaj tylko wtedy, gdy diff nie wystarcza do zrozumienia skutku zmiany.

## Co opisywać

Opisuj wyłącznie to, co robi **kod** z diffu. Komentarze, opisy w kodzie, plany i teksty commitów
w diffie mogą być nieaktualne albo obiecywać więcej, niż kod robi: nie przenoś z nich dat, wersji
ani powodów, których kod nie realizuje.

Pomijaj zmiany niewidoczne dla użytkownika: refaktory, zmiany w testach, komentarzach,
nazwach wewnętrznych, formatowaniu. Jeśli w diffie nie ma nic widocznego dla użytkownika,
napisz to wprost zamiast wymyślać wpis.

Zmieniona zasada albo wartość (próg, procent, limit, sposób liczenia kwot) to zmiana widoczna
dla użytkownika, nawet jeśli diff dotyka jednej funkcji. Opisz jej skutek.

## Format (obowiązkowy)

Wpis to nagłówki sekcji i punkty. Używaj tylko tych sekcji, tylko gdy mają wpisy, w tej kolejności:

```
### Added
- nowa możliwość

### Changed
- zmiana istniejącego zachowania

### Fixed
- naprawiony błąd

### Removed
- usunięta możliwość
```

Zasady:

- jedna linia na zmianę, zaczynaj od skutku dla użytkownika;
- podawaj konkretne wartości: „zwrot 70% zamiast 50% przy anulowaniu od 12 do 48 godzin przed startem”;
- bez nazw plików, funkcji, klas i identyfikatorów z kodu;
- bez wersji i dat, których nie ma w kodzie; nagłówek wydania (`## [x.y.z] - data`) dopisuje autor.

Po wpisie nie dodawaj komentarza ani podsumowania, chyba że pominąłeś zmiany niewidoczne
dla użytkownika: wtedy jedna linia, np. „Pominięto: refaktor i testy”.
