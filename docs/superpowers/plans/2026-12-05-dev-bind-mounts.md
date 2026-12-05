# LaptopShop DEV — plan naprawy bind mountów i wdrożeń z obrazów

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:executing-plans; weryfikacja: superpowers:verification-before-completion.

**Goal:** Doprowadzić infrastrukturę DEV do rozdzielenia repozytorium i danych wdrożenia, bez zmiany zawartości sklepu.
**Architecture:** Fork PrestaShop/docker w elconcept/prestashop, lokalny klon wyłącznie do pracy nad źródłami na /volume1/workspace/prestashop, Actions co 6 h i na push, Docker Hub concept5400/laptopshop-prestashop:latest, jeden stack Portainer laptopshop (95) na Synology (endpoint 3). Dane hosta w /volume2/docker/prestashop.
**Spec:** docs/00-PLAN-STARTOWY.md oraz dyspozycje właściciela z 3 i 5 grudnia 2026.
**Tech stack:** Docker Engine, Portainer, MariaDB 11.4.14, PrestaShop 9.2.1, GitHub Actions, Docker Hub.

## Global constraints
- Status DEV, nie PROD; odbiór sklepu wyłącznie przez właściciela.
- Nie edytować kodu aplikacji ani treści w środowisku uruchomieniowym. Zmiany kodu wyłącznie w repozytorium po wyraźnej zgodzie właściciela, przed budową obrazu.
- Nie dopisywać własnych treści, nie zmieniać wyglądu ani nie zastępować źródeł bez zgody. Nie zatwierdzać wcześniej dodanych treści.
- Nie publikować sekretów, bazy, prywatnych danych ani niezatwierdzonego motywu w publicznym repozytorium/obrazie.
- Nie usuwać źródłowych wolumenów w ramach migracji; nie zmieniać DNS ani innych stacków.

## Diagnoza 2026-12-05
- Stack 95 ma named volumes laptopshop_shop -> /var/www/html oraz laptopshop_database -> /var/lib/mysql, a nie bind mounty. Docker zapisuje je w /volume2/@docker/volumes. Katalog docelowy nie był wymagany przez Compose.
- Workflow run 47209280640 zakończył się success; git-b1bcbe3f0b9c i latest opublikowane z digest sha256:59329000cd5bb484cca738221655f39597f3416a37bd8edf20e67ad3afd2f23a.
- Aktualny kontener korzystał z obrazu oficjalnego, nie z obrazu forka.
- Upstream docker_run.sh kopiuje pliki z /tmp/data-ps/prestashop tylko przy pierwszym uruchomieniu, a po wykryciu konfiguracji nie aktualizuje istniejącego webroot. Pełny bind webroot jest dopuszczalny tylko jako przejściowa migracja zachowująca dotychczasowe bajty; nie realizuje docelowej aktualizacji kodu z obrazu.

## Review focus
- Brak katalogu hosta: potwierdzić istnienie i prawa obu ścieżek przed redeploy.
- Niespójna kopia DB: kopiować fizycznie wyłącznie po zatrzymaniu obu kontenerów, porównać pliki.
- Maskowanie kodu przez webroot: nie nazywać docelowym rozwiązaniem; osobny etap po zatwierdzeniu motywu.
- Brak obrazu lub niezgodna wersja: przed przełączeniem potwierdzić publikację i pobranie obrazu.
- Sekrety i niezatwierdzona treść: zachować dotychczasowe zmienne stacka, nie umieszczać w Git ani logach.

## Task 1 — audyt i katalogi
- [ ] Zweryfikować origin/upstream klonu oraz obecny Compose i mounty przez Portainer.
- [ ] Odczytać status run 47209280640 i digest opublikowanego obrazu.
- [ ] Utworzyć /volume2/docker/prestashop/shop oraz /volume2/docker/prestashop/database z pomocniczego kontenera montującego katalog nadrzędny; nie edytować plików sklepu.
- [ ] Sprawdzić dostępność obu katalogów jako bind mountów.

## Task 2 — przeniesienie stanu DEV
- [ ] Zatrzymać laptopshop-web, następnie laptopshop-db. Zweryfikować stan obu.
- [ ] Skopiować istniejące wolumeny tylko do pustych katalogów docelowych, zachowując właścicieli, tryby, czasy i symlinki (cp -a lub tar). Źródła montować read-only.
- [ ] Porównać liczby plików i sumy SHA-256 źródła i kopii. Nie zmieniać treści.
- [ ] Zmienić wyłącznie konfigurację stacka: /volume2/docker/prestashop/shop:/var/www/html oraz /volume2/docker/prestashop/database:/var/lib/mysql; obraz web concept5400/laptopshop-prestashop:latest. Zachować zmienne, wersję MariaDB, sieci, HTTPS, nazwy usług, DNS i oryginalne wolumeny.
- [ ] Zweryfikować Docker inspect: Type=bind i Source=obie wskazane ścieżki, obraz latest, status kontenerów, połączenie z DB i HTTP z DEV. Zgłosić techniczne wyniki, nie ogłaszać odbioru.

## Task 3 — docelowe obrazy i zatwierdzenie kodu (osobny etap)
- [ ] Właściciel zatwierdza dokładną treść i motyw; nie przenosić obecnych niezatwierdzonych dodatków do obrazu automatycznie.
- [ ] W repozytorium opracować zatwierdzony Dockerfile/entrypoint tak, aby kod PrestaShop i motyw pochodziły z obrazu, a konfiguracja, media i dane DB były trwałe i wyodrębnione. Ustalić migrację bazy przy aktualizacji wersji.
- [ ] Test odtworzenia kontenera z dwóch różnych image digestów: plik kodu i motyw odpowiadają obrazowi, zachowane dane i konfiguracja; brak runtime patchowania.
- [ ] Po zatwierdzeniu rozdzielenia usunąć pełny bind webroot z definicji, zachowując dane w /volume2/docker/prestashop. Testy i publikacja wyłącznie przez CI.
- [ ] Przegląd workflow: harmonogram 0 */6 * * *, merge bez force push; build aktualnego wybranego stabilnego upstream i tag SHA + latest; potwierdzić synchronizację w przebiegu schedule. Nie utożsamiać samego push z automatycznym redeploy.
- [ ] DoD końcowe: właściciel akceptuje wierną stronę główną, reszta vanilla, kod z obrazu, repozytorium poza środowiskiem uruchomieniowym.

## Stan akceptacji
Użytkownik zlecił naprawę bind mountów DEV. Nie stanowi to akceptacji treści ani statusu PROD. Etap 3 wymaga wyraźnej zgody na zmiany kodu.