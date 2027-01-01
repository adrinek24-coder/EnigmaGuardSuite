# Enigma Guard Suite — Agency Lite v1.0

## Zakres
Repozytorium wydań Enigma2 / OpenPLi. Nie zakładaj obecności źródeł: sprawdź drzewo, wersję, architekturę i pochodzenie IPK. Jeśli źródło nie jest dostępne, zgłoś blokadę zmian kodu; nie odtwarzaj implementacji z README.

## Tryby pracy
- ECO (domyślnie): jeden specjalista, mały zakres, tylko celowane odczyty i testy. Nie uruchamiaj automatycznie pozostałych.
- PRO: specjalista Enigma2 + niezależna weryfikacja (regresja lub bezpieczeństwo).
- RELEASE: weryfikacja, bezpieczeństwo oraz przygotowanie wydania wyłącznie po osobnej zgodzie. Nigdy nie usuwaj istniejących wydań.
- Subagentów uruchamiaj tylko na wyraźne polecenie i jeśli środowisko ich obsługuje. W przeciwnym razie używaj ról sekwencyjnie. Nie ustawiaj modelu ani globalnych limitów.

## Zasady projektu
- Zachowaj działające funkcje, ustawienia, kolejność kanałów i kompatybilność OpenPLi 9/10. Przed zmianami zidentyfikuj wersję i stan repo; pracuj na osobnej gałęzi, minimalny diff, nie nadpisuj zmian użytkownika.
- Priorytet: niski narzut CPU/RAM, brak blokowania GUI, ograniczone logi i odczyty, nie restartuj Wi-Fi/softcam bez potwierdzonej potrzeby. Respektuj standby, PVR i IPTV.
- Nie ujawniaj sekretów, danych dostępowych, adresów serwerów ani kluczy. Panel WebUI w LAN nie powinien być udostępniany publicznie; operacje zmieniające stan wymagają świadomego działania.
- Zmiana bukietów/lamedb wymaga kopii, podglądu i odwracalnej operacji. Picony: bezpieczne ścieżki i limity.
- Testy: PASS / FAIL / NOT RUN z dowodami. Nie twierdź, że testy na tunerze wykonano bez urządzenia. Publikacja, aktualizacja tunera i zmiana main tylko na odrębne polecenie.
- Nie instaluj agentów na tunerze. Pliki konfiguracyjne AI należą wyłącznie do procesu deweloperskiego i nie wchodzą do IPK.
