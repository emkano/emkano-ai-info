# EMKANO-AI

**Cel.** Prywatny program używany wyłącznie w naszej firmie do przygotowywania własnych ofert na Allegro.

**Funkcje.** Odczyt danych konta, pobieranie kategorii i parametrów, a docelowo przygotowywanie szkiców ofert. Publikację każdej oferty zatwierdza człowiek.

**Połączenie z Allegro.** Allegro REST API, OAuth 2.0 (Device Flow).

| Uprawnienie | Do czego służy |
|---|---|
| allegro:api:profile:read | Sprawdzenie, które konto jest połączone |
| allegro:api:sale:offers:read | Odczyt własnych ofert i katalogu produktów |
| allegro:api:sale:offers:write | Tworzenie szkiców ofert (planowane) |
| allegro:api:sale:settings:read | Odczyt cenników dostawy i warunków zwrotów (planowane) |

**Bezpieczeństwo.** Program działa lokalnie na jednym komputerze. Tokeny są zaszyfrowane mechanizmem Windows DPAPI i nie są udostępniane innym podmiotom.

**Kontakt:** kontakt@emkano.pl
