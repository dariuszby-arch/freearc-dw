# FreeArc DW – metoda Single EXE (Windows x64)
Data: 15.12.2026

## Wersja referencyjna
DW8 Single EXE FIX1, potwierdzona przez użytkownika jako działająca prawidłowo. Publikowana jako [FreeArc-DW8-Single.exe](https://github.com/dariuszby-arch/freearc-dw/releases/download/join-fast30-DW8-windows/FreeArc-DW8-Single.exe). Pełny ZIP DW8 pozostaje alternatywą; MX Linux DW1 pozostaje bez zmian.

## Konstrukcja potwierdzona analizą lokalnych plików
- Natywny launcher Windows PE + dołączone na końcu niezmienione archiwum ZIP DW8 (Deflate).
- FIX1: launcher 14 848 bajtów, ZIP 37 857 522 bajtów, razem 37 872 370 bajtów.
- ZIP zawiera 3998 wpisów. Porównanie bajtowe potwierdziło identyczność całego osadzonego ZIP z oryginałem.
- SHA-256 lokalnego FIX1: ed9d2116e375c95505748f9dc0a56d2f3f9f8aca40d53d18a427b4f92bc3f77d
- SHA-256 ZIP: f09cf038bc719abb3096eb91a5bcd2057b73bd485e7caafdeddc8b20659fb260
- W launcherze znaleziono odwołanie do systemowego WindowsPowerShell\\v1.0\\powershell.exe oraz FREEARC_SINGLE_SOURCE.
- Nie jest to statyczne linkowanie DLL ani wykonywanie całego programu bez rozpakowania.

## Zachowanie wymagane przy odtwarzaniu
1. Ustalić pełną ścieżkę zewnętrznego EXE (np. GetModuleFileNameW).
2. Odczytać osadzony ZIP i automatycznie rozpakować komplet zasobów do wersjonowanej pamięci podręcznej użytkownika (%LOCALAPPDATA%\\FreeArc-DW\\runtime według wcześniejszych ustaleń).
3. Przy kolejnych uruchomieniach wykorzystać poprawną, kompletną pamięć podręczną; przy zmianie wersji lub uszkodzeniu odtworzyć ją. Zalecane: identyfikator SHA-256, blokada równoległego rozpakowania i atomowa publikacja katalogu.
4. Uruchomić wewnętrzny FreeArc-DW.exe, zachowując mechanizm lokalizacji bibliotek GTK i zasobów. Katalog początkowy przeglądarki archiwizera ma być katalogiem ZEWNĘTRZNEGO EXE, nie katalogiem runtime. Przekazać argumenty użytkownika. Zalecane użycie szerokich ścieżek Windows.
5. Bez instalatora i bez uprawnień administratora. Zachować pełny ZIP, wszystkie DLL, ikony, motywy, czcionki, licencje i silnik.
6. Przy budowaniu nowego wydania dołączyć pełny ZIP do nowego launchera binarnie (launcher || ZIP), zgodnie z mechanizmem lokalizacji archiwum w launcherze; nie zakładać stałego offsetu 14848 dla przyszłych buildów.

## Historia
- Slim 1 i Slim 2 odrzucono; Slim 2 powodował nieprawidłowe rozmiary ikon. Nie usuwać zasobów.
- Pierwszy Single EXE działał, ale pokazywał wewnętrzny katalog roboczy.
- FIX1 zmienił katalog początkowy na lokalizację zewnętrznego EXE. Użytkownik potwierdził: „teraz dziala super”.
- Wersja Single EXE jest zalecanym pobraniem Windows.

## Testy następnych wydań
Porównać osadzony ZIP z wejściowym SHA-256; sprawdzić pierwsze i kolejne uruchomienie, ścieżki ze spacjami i polskimi znakami, uruchomienie z innego katalogu roboczego, prawidłowe ikony, kompresję i dekompresję, wiele źródeł, aktualizację archiwum, szyfrowanie i funkcje YubiKey (test sprzętowy osobno). Zachować działające wydanie jako fallback.

## Ograniczenia dokumentacji
To zapis metody i potwierdzonych właściwości binarnych, a nie odzyskany oryginalny kod źródłowy launchera. Dokładna implementacja PowerShell, mechanizm cache i przekazywanie katalogu wymagają odzyskania źródeł lub ponownej implementacji zgodnej z powyższymi wymaganiami. Nie potwierdzono ponownie SHA-256 zdalnego pliku wydania, jedynie lokalnego FIX1. Nie zmieniano kodu silnika ani opublikowanych plików.
