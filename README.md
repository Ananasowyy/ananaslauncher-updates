# AnanasLauncher — aktualizacje

Instalator Windows i paczka Linux są dostępne w [najnowszym wydaniu](https://github.com/Ananasowyy/ananaslauncher-updates/releases/latest).

Repozytorium przechowuje dystrybucje aplikacji, sumy SHA-256 i automatyzację publikacji. Źródła launchera są utrzymywane w oddzielnym repozytorium. Publiczne wydanie zawiera tylko instalator Windows, paczkę Linux i `SHA256SUMS.txt`.

Instalator aktualizuje istniejącą aplikację w jej dotychczasowym katalogu. Konta, profile, ustawienia i światy są zachowywane. Klienta w istniejącym profilu zaktualizujesz w zakładce AnanasClient przyciskiem „Aktualizuj / włącz klienta”; poprzedni JAR otrzyma kopię zapasową.

## AnanasClient .11

Wbudowany klient **0.37.0+ananas.11** dla **Fabric Minecraft 1.21.11** zawiera:

- **Shuffle Protect / Combat** — odtwarzanie kolejności hotbara po jego dokładnym przetasowaniu przez serwer. Pomija otwarte kontenery i zajęty kursor. Nie wykonano testu Rubik Cube na Craftcube.
- **Discord** — klient nie wysyła już aktywności LiquidBounce, także przy starym ustawieniu Enabled=true. Pozostaje status AnanasLauncher i jego przełącznik Discord. Po aktualizacji klienta uruchom Minecraft ponownie.
- **StreamProof / Render** — poprawki uruchamiania nakładek Windows i X11 oraz trzy tryby opisane poniżej.
- **Mob Tracers / Render** — wybór typów mobów, linie, ESP, nazwy, kolor, grubość, limit widocznych i zasięg 4–512.

**Desktop (Windows)** wymaga Windows 10 2004+ z DWM i gry w oknie lub bezramkowym oknie (F11 wyłączone). Nakładka jest wyłączona z przechwytywania pulpitu przez API respektujące WDA_EXCLUDEFROMCAPTURE.

**Clarity Overlay (Linux X11/XWayland)** działa przy udostępnianiu zwykłego **okna Minecrafta**. Przechwytywanie całego monitora nadal pokazuje nakładkę. Po zmianie z natywnego Wayland wymagany jest restart gry.

**Clean Window** tworzy osobne okno **Minecraft - Clean Stream**, które wybierasz w Discord/OBS; pozostaje domyślne na Linuksie. StreamFPS (5–120, domyślnie 30) ogranicza częstotliwość czystego obrazu. Dodatkowy render może obniżyć FPS.

Bez świata lub przy błędzie czyste wyjście jest czarne albo zamknięte. Po użyciu XRay w danym świecie pozostaje czarne do ponownego wejścia z wyłączonym XRay. Ukrywanie nakładek nie cofa zmian stanu gry ani działań gracza.

CI sprawdza klasy z dystrybuowanego JAR-a i rzeczywiste piksele na Windows/DWM oraz Linux/Xvfb z Mesa: osobne okno, czarny obraz awaryjny, wykluczenie nakładki z przechwytywania pulpitu Windows i czyste okno XComposite na Linuksie. Testy obejmują zmianę rozmiaru, ukrycie i przywrócenie. Nie wykonano testu sceny Minecrafta, transmisji ani profilu w Discordzie.

Test instalatora obejmuje aktualizację build-13 do nowego wydania, migrację klienta .7 → .11, ponowną instalację bez utraty danych oraz instalację klienta przez interfejs gotowego EXE na czystym profilu. W istniejącym profilu po aktualizacji launchera wybierz **AnanasClient → Aktualizuj / włącz klienta**.

## Aktualizacje w launcherze

Przy starcie launcher sprawdza nowe wydania i pobiera je w tle. Na Windows aktualizację uruchamia przycisk **Ustawienia → Aktualizacje launchera → Zainstaluj i uruchom ponownie**. Na Linux dostępny jest folder pobranej paczki.

Po zmianie nazwy konta GitHub na `Ananasowyy` użytkownicy build-10 i starszych powinni jednorazowo pobrać nowszy instalator ręcznie. Od build-11 launcher obsługuje przekierowania GitHuba po zmianie nazwy repozytorium.

## Publikacja dla właściciela

Każdy udany build z gałęzi `main` w repozytorium [ananaslauncher](https://github.com/Ananasowyy/ananaslauncher) publikuje instalator Windows, paczkę Linux i `SHA256SUMS.txt`. W repozytorium **z kodem** musi być ustawiony sekret Actions `UPDATE_RELEASE_TOKEN`: fine-grained token z uprawnieniem **Contents: Read and write** wyłącznie do **ananaslauncher-updates**. Token nie trafia do launchera ani plików aktualizacji. Publikowanie w ten sposób działa również wtedy, gdy repozytorium z kodem jest prywatne.

Po publikacji CI używa mechanizmu aktualizacji launchera bez tokenu do pobrania i zweryfikowania obu paczek. Błąd publikacji lub weryfikacji oznacza nieudany workflow. Aby sprawdzić samą konfigurację, uruchom **Actions → Publish public installer updates → Run workflow** w repozytorium z kodem i wskaż istniejący tag `build-N`.

## Zapasowy import ręczny

Workflow **Publish launcher binary update** w tym repozytorium umożliwia ręczny import przetestowanego wydania `build-N`. Przed publikacją weryfikuje sumy i ogranicza listę plików do dwóch paczek oraz ich sum kontrolnych. Publikuje z własnym `GITHUB_TOKEN`.

Uruchomienie: **Actions → Publish launcher binary update → Run workflow → tag**. Jeżeli repozytorium źródłowe jest prywatne, ten dodatkowy wariant wymaga sekretu `SOURCE_RELEASE_READ_TOKEN` w repozytorium **ananaslauncher-updates**, z uprawnieniem **Contents: Read** do repozytorium źródłowego. Nie jest on potrzebny do standardowej publikacji po buildzie.
