# FreeArc DW

Natywny archiwizer dla MX Linux z interfejsem GTK3 i narzędziem CLI, rozwijany na bazie FreeArc-ex oraz FreeArc 0.67.

Repozytorium zawiera kompletną znalezioną paczkę źródeł **FreeArc MX E1-REP2 join-fast30**. Nazwa projektu na GitHubie to FreeArc DW; istniejące nazwy programu, katalogów i wersji FreeArc MX pozostają zachowane.

## Możliwości tej wersji

- Tworzenie, przeglądanie, testowanie i wypakowywanie ARC; aktualizacja, komentarze, blokady oraz rekordy naprawcze.
- Łączenie i rekompresja archiwów, wspólne pakowanie źródeł z wielu dysków.
- Profile kompresji i edytor parametrów, w tym UltraMax.
- Odczyt ZIP, 7z i RAR oraz konwersja do ARC, także dla obsługiwanych archiwów wieloczęściowych.
- Szyfrowanie, pliki kluczowe i obsługa YubiKey z wymaganym dotknięciem; join-fast30 poprawia okno autoryzacji.
- Pakowanie do AppImage dla MX Linux 23 x86_64.

**To nadal rozwijany port, a nie deklaracja pełnej zgodności ze wszystkimi funkcjami FreeArc 0.67.** Zakres i ograniczenia: [STAN_PORTU_PL.md](STAN_PORTU_PL.md). Przed pracą na ważnych danych należy korzystać z kopii. Wydanie Windows wymaga osobnego przygotowania i testów; nie jest nowym wynikiem tego importu.

## Budowa na MX Linux / Debian 12

Zależności:

```bash
sudo apt install build-essential cmake pkg-config python3 libgtkmm-3.0-dev libssl-dev libykpers-1-dev
```

Z katalogu repozytorium:

```bash
bash buduj_mx.sh
```

Sam CLI i testy bez GTK:

```bash
bash buduj_mx.sh --cli
```

Skrypt tworzy osobny katalog pracy i wynik w `~/FreeArc-MX`; odmawia nadpisania istniejącego wyniku. Ścieżki można ustawić zmiennymi opisanymi w skrypcie. Instrukcja AppImage: [APPIMAGE_PL.md](APPIMAGE_PL.md).

## Dokumentacja

- [Szczegóły wersji i wcześniejsze zmiany](README_PL.md)
- [Zmiany join-fast30](POPRAWKI_JOIN_FAST30_PL.md)
- [Lista źródeł z wielu dysków](LISTA_ZRODEL_PL.md)
- [Parametry kompresji](PARAMETRY_KOMPRESJI_PL.md)
- [YubiKey i pliki kluczowe](YUBIKEY_I_PLIKI_KLUCZOWE_PL.md)
- [Historyczna weryfikacja](WERYFIKACJA_PL.md)
- [Informacje o imporcie i kontrolach](IMPORT_GITHUB_PL.md)

## Układ repozytorium

- `zrodla/` — projekt CMake, CLI, GUI, kodeki, biblioteki i testy.
- `oryginal_FreeArc_067/` — dołączone źródła referencyjne oryginału.
- `testy/`, `narzedzia/` — dodatkowe kontrole i narzędzia portu.
- `appimage/` — pliki pakowania AppImage.
- `raporty/` — zachowane historyczne wyniki; nie oznaczają wykonania tych testów na nowo.

## Pochodzenie i licencje

Projekt rozwija [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex) oraz [FreeArc](https://sourceforge.net/projects/freearc/). Zachowano oryginalne pliki źródłowe, informacje o autorach i licencje. Główna licencja dołączonego projektu to [GNU GPL v2](LICENSE). Biblioteki zewnętrzne i pozostałe komponenty zachowują własne dołączone warunki; plik główny nie zastępuje ich licencji.
