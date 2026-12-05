# AnanasLauncher — aktualizacje

Instalator Windows i paczka Linux są dostępne w [najnowszym wydaniu](https://github.com/Ananasowyy/ananaslauncher-updates/releases/latest).

Repozytorium przechowuje dystrybucje aplikacji, sumy SHA-256 i automatyzację publikacji. Źródła launchera są utrzymywane w oddzielnym repozytorium. Publiczne wydanie zawiera tylko instalator Windows, paczkę Linux i `SHA256SUMS.txt`.

Instalator aktualizuje istniejącą aplikację w jej dotychczasowym katalogu. Konta, profile, ustawienia i światy są zachowywane. Klienta w istniejącym profilu zaktualizujesz w zakładce AnanasClient przyciskiem „Aktualizuj / włącz klienta”; poprzedni JAR otrzyma kopię zapasową.

## Aktualizacje w launcherze

Przy starcie launcher sprawdza nowe wydania i pobiera je w tle. Na Windows aktualizację uruchamia przycisk **Ustawienia → Aktualizacje launchera → Zainstaluj i uruchom ponownie**. Na Linux dostępny jest folder pobranej paczki.

Po zmianie nazwy konta GitHub na `Ananasowyy` użytkownicy build-10 i starszych powinni jednorazowo pobrać nowszy instalator ręcznie. Od build-11 launcher obsługuje przekierowania GitHuba po zmianie nazwy repozytorium.

## Publikacja dla właściciela

Każdy udany build z gałęzi `main` w repozytorium [ananaslauncher](https://github.com/Ananasowyy/ananaslauncher) publikuje instalator Windows, paczkę Linux i `SHA256SUMS.txt`. W repozytorium **z kodem** musi być ustawiony sekret Actions `UPDATE_RELEASE_TOKEN`: fine-grained token z uprawnieniem **Contents: Read and write** wyłącznie do **ananaslauncher-updates**. Token nie trafia do launchera ani plików aktualizacji. Publikowanie w ten sposób działa również wtedy, gdy repozytorium z kodem jest prywatne.

Po publikacji CI używa mechanizmu aktualizacji launchera bez tokenu do pobrania i zweryfikowania obu paczek. Błąd publikacji lub weryfikacji oznacza nieudany workflow. Aby sprawdzić samą konfigurację, uruchom **Actions → Publish public installer updates → Run workflow** w repozytorium z kodem i wskaż istniejący tag `build-N`.

## Zapasowy import ręczny

Workflow **Publish launcher binary update** w tym repozytorium umożliwia ręczny import przetestowanego wydania `build-N`. Przed publikacją weryfikuje sumy i ogranicza listę plików do dwóch paczek oraz ich sum kontrolnych. Publikuje z własnym `GITHUB_TOKEN`.

Uruchomienie: **Actions → Publish launcher binary update → Run workflow → tag**. Jeżeli repozytorium źródłowe jest prywatne, ten dodatkowy wariant wymaga sekretu `SOURCE_RELEASE_READ_TOKEN` w repozytorium **ananaslauncher-updates**, z uprawnieniem **Contents: Read** do repozytorium źródłowego. Nie jest on potrzebny do standardowej publikacji po buildzie.
