# Agency Lite — pilotaż Enigma Guard Suite

Cztery role w .codex/agents:
- enigma2_engineer: Enigma2, małe zmiany, migawki źródła i diagnostyka.
- regression_guardian: testy i dowody.
- security_auditor: kontrola prywatności, WebUI i aktualizacji.
- release_manager: weryfikacja wersji i przygotowanie IPK (bez automatycznej publikacji).

W trybie ECO pracuje jedna rola, pozostałe na żądanie. Definicje TOML nie są samodzielnymi procesami, nie pobierają API i nie wchodzą do paczki tunera.

Przykład zlecenia: „ECO. Użyj roli enigma2_engineer. Sprawdź źródło i zaproponuj najmniejszą poprawkę. Nie buduj ani nie publikuj IPK bez zgody.”

## Wstępny stan
Przy zakładaniu pilotażu main zawiera tylko README.md, a ostatnie wydanie v1.4.1 zawiera EnigmaGuardSuite_1.4.1_all.ipk. Nie jest to dowód dostępności źródła ani działania kodu. Pliki pilotażu są wyłącznie instrukcjami i konfiguracjami.

## Kryteria przed pierwszym wydaniem
- [ ] Autoryzowany kod źródłowy, ustalona wersja i zgodność z wydaniem.
- [ ] Kopia ustawień, bukietów i lamedb przed zmianami.
- [ ] Testy parserów, diagnostyki i ograniczenia restartów, w tym brak sieci i fałszywe alarmy.
- [ ] Test GUI i WebUI na Ustym 4K Pro/OpenPLi 10; standby, PVR, SAT i IPTV.
- [ ] Pomiary CPU/RAM w spoczynku i pod obciążeniem (na tym samym tunerze).
- [ ] Walidacja paczki IPK, aktualizacji, integralności i rollbacku; nie usuwać poprzednich wydań.
- [ ] Changelog, wynik PASS/FAIL/NOT RUN i akceptacja właściciela.

Status pilotażu: konfiguracja do przeglądu, brak wykonanych testów aplikacji.
