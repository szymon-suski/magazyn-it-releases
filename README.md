# Magazyn IT — wydania Ubuntu

To repozytorium służy wyłącznie do pobierania gotowych paczek linuksowych. Nie zawiera danych, konfiguracji żadnej organizacji ani kodu źródłowego aplikacji.

Otwórz [instalator 1.0.2](https://github.com/szymon-suski/magazyn-it-releases/releases/tag/installer-v1.0.2) dla osobnej VM Ubuntu Server 24.04 albo 26.04 LTS x64. Opcja `--update-local` aktualizuje pilota i prowadzi przez konfigurację HTTPS oraz pierwszego konta lokalnego bez AD. Instalator weryfikuje SHA-256 [paczki aplikacji 1.0.0-pilot.4](https://github.com/szymon-suski/magazyn-it-releases/releases/tag/v1.0.0-pilot.4).

Pilot nie jest aktualizacją wdrożenia produkcyjnego. Nie zamieszczaj w zgłoszeniach baz, haseł, certyfikatów prywatnych, keytabów ani konfiguracji organizacji.

**Produkcja:** [instalator 1.0.0](https://github.com/szymon-suski/magazyn-it-releases/releases/tag/installer-production-v1.0.0) oraz [paczka 1.0.0](https://github.com/szymon-suski/magazyn-it-releases/releases/tag/v1.0.0). Produkcja używa HTTPS **443**; pilot pozostaje na **8443**. Usługi, katalogi, bazy i kopie obu środowisk są osobne.
