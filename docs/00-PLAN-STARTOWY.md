# Odtworzenie laptopshop.pl — plan startowy

Data: 2026-12-03 (Europe/Warsaw). Status: **PLANOWANIE — wykonanie czeka na zatwierdzenie użytkownika**.

## Cel

Odtworzyć publiczną treść historycznego sklepu laptopshop.pl z Internet Archive / Wayback Machine w utrzymywanym silniku sklepu na istniejącym NAS Synology. Udostępnić jeden sklep pod domenami laptopshop.pl i laptop-shop.com. Publiczne repozytorium będące forkiem ma przechowywać plan, indeks źródeł, treści Markdown, kolejkę zadań i automatyzację GitHub Actions.

## Uprawnienia w tej fazie

Użytkownik zlecił utworzenie repozytorium, zapisanie planu, mapowanie dostępnych podstron oraz przedstawienie dopracowanego planu do zatwierdzenia. Rozpoznanie źródeł, pojedyncze próbki stron i odczyt stanu infrastruktury są częścią planowania. Masowe pobieranie treści, uruchamianie crawlerów i konstruktora, wdrożenie kontenerów oraz zmiany DNS wymagają zatwierdzenia tego planu w następnej fazie.

## Kolejność

1. Utworzyć publiczny fork i zapisać ten dokument; utrzymać Actions wyłączone w fazie planowania.
2. Sprawdzić dostęp do Wayback/CDX, okresy historii i rzeczywiste adresy kategorii, produktów, stron informacyjnych i zasobów. Oznaczyć granice kompletności.
3. Porównać PrestaShop, Magento Open Source i uzasadnioną alternatywę pod kątem NAS, importu danych oraz utrzymania oficjalnego rdzenia.
4. Odczytać dostępne środowisko Synology/Portainer, publiczne wejście HTTPS i stan DNS obu domen. Ustalić jeden docelowy NAS i jeden stos.
5. Zaprojektować crawlers → Markdown + metadane pochodzenia → konstruktor → import danych → sklep.
6. Zaprojektować plan maszynowy: stabilne identyfikatory punktów, idempotentne generowanie zadań, wykonanie partiami, retry i archiwizacja zakończonych zadań.
7. Opisać orkiestrację GitHub Actions, rzeczywiste limity runnerów, trwałe przechowywanie wyników i bezpieczny kanał wdrożenia na NAS.
8. Przeprowadzić niezależny przegląd dokumentacji, zapisać końcowy projekt i plan wykonawczy w repozytorium oraz przedstawić użytkownikowi zakres akceptacji.

## Warunki projektu

- Crawlery mają działać jako zwykłe, wznawialne zadania Actions. LLM/subagenci nie są wymagani do pobierania ani do deterministycznego importu.
- Nie zmieniać rdzenia wybranego silnika; integrację implementować modułem, motywem i konfiguracją.
- Odróżniać odzyskane fakty od braków. Każda treść ma wskazywać oryginalny URL, migawkę i sumę kontrolną.
- Przyjąć jeden spójny okres odtworzenia; późniejsze i wcześniejsze migawki mogą uzupełniać braki z wyraźnym pochodzeniem.
- Historyczne ceny, stany magazynowe i dane firmy nie są automatycznie aktualną ofertą. Pierwsze wdrożenie proponowane jako katalog z wyłączonymi zamówieniami do ustalenia bieżącej oferty.
- Publiczne repozytorium nie zawiera sekretów, dumpów produkcyjnej bazy ani prywatnych danych klientów. Pliki graficzne i oryginalne HTML przechowywać poza historią Git, z manifestem sum kontrolnych w repo.
- Bezpłatne standardowe runnery publicznych repozytoriów nie oznaczają VM bez limitów. Zweryfikować obowiązujące limity i nie projektować obejść.

## Stan początkowy rozpoznania

- Konto GitHub dostępne do odczytu: `elconcept`.
- Admin Tools zgłosił wymóg ponownego uwierzytelnienia; wysłano panel odnowienia połączenia. Nie odczytano jeszcze autorytatywnego stanu Synology/DNS i nie utworzono zdalnego repo przez ten konektor.
- Admin Apps odpowiada; jego obecnie dostępne narzędzia nie udostępniają zarządzania Synology/DNS/GitHub.
- Ten dokument jest szkicem początkowym. Fakty z rozpoznania i ostateczne rekomendacje zostaną dopisane do osobnych dokumentów z adresami źródeł.

## Zatwierdzenie

`approved: false`. Samo utworzenie repozytorium i aktualizacja dokumentacji nie stanowią zgody na uruchomienie prac wykonawczych.
