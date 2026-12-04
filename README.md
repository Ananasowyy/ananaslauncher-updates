# AnanasLauncher — aktualizacje

Instalator Windows i paczka Linux są dostępne w [najnowszym wydaniu](https://github.com/timmiskiewicz-lab/ananaslauncher-updates/releases/latest).

Repozytorium przechowuje dystrybucje aplikacji, sumy SHA-256 i automatyzację publikacji. Źródła launchera są utrzymywane w oddzielnym repozytorium. Publiczne wydanie zawiera tylko instalator Windows, paczkę Linux i `SHA256SUMS.txt`.

Instalator aktualizuje istniejącą aplikację w jej dotychczasowym katalogu. Konta, profile, ustawienia i światy są zachowywane. Klienta w istniejącym profilu zaktualizujesz w zakładce AnanasClient przyciskiem „Aktualizuj / włącz klienta”; poprzedni JAR otrzyma kopię zapasową.

## Publikacja dla właściciela

Workflow **Publish launcher binary update** importuje oznaczone `build-N`, przetestowane wydanie z repozytorium launchera. Przed publikacją weryfikuje sumy i ogranicza listę plików do dwóch paczek oraz ich sum kontrolnych. Publikuje z własnym `GITHUB_TOKEN` tego repozytorium, z uprawnieniem `contents: write`.

Ręczne uruchomienie: **Actions → Publish launcher binary update → Run workflow → tag**. Jeżeli repozytorium źródłowe jest prywatne, pobieranie wymaga sekretu Actions `SOURCE_RELEASE_READ_TOKEN` z dostępem **Contents: Read** wyłącznie do repozytorium źródłowego. Ten sekret służy tylko do odczytu paczek. Żaden token nie jest umieszczany w launcherze ani w plikach aktualizacji.
