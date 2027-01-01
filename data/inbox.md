# Monitor TK — skrzynka zgłoszeń

To trwała kolejka propozycji użytkownika do rozpatrzenia przez agenta podczas przeglądu Monitora TK. Nie jest źródłem potwierdzonych faktów, listą zatwierdzonych zmian ani zgodą na publikację. Wpisy mogą dodawać upoważnieni współpracownicy i asystenci po wyraźnym poleceniu użytkownika.

## Jak dodawać zgłoszenia
Dopisuj nowe zgłoszenie z unikalnym identyfikatorem TK-0001, TK-0002 itd. (kolejny wolny numer), bez nadpisywania istniejących. Nie wymyślaj źródeł, dat ani ustaleń; brakujące informacje oznacz jako „nie podano”. Nie zapisuj danych prywatnych ani sekretów — repozytorium jest publiczne. Przed zapisem odczytaj najnowszy plik i sprawdź SHA, aby nie utracić równoległych zmian.

Każde zgłoszenie zawiera:
- ID, datę dodania (jeśli znana), typ: TREŚĆ albo SERWIS, status: oczekuje / uwzględnione / zamknięte.
- Temat i opis obserwacji lub twierdzenia, źródła/linki (jeśli są) oraz oczekiwane sprawdzenie albo propozycję.
- Wynik rozpatrzenia: datę, decyzję i uzasadnienie; w razie realizacji także potwierdzoną wersję/odnośnik. Nie oznaczaj jako „uwzględnione” bez potwierdzenia rezultatu.

## Zasady rozpatrywania
TREŚĆ: zweryfikuj w wiarygodnych źródłach, porównaj z istniejącymi wpisami i zdecyduj, czy materiał powinien trafić do chronologii. SERWIS: oceń użyteczność, zakres, ryzyko i zgodność z projektem; nie wdrażaj automatycznie większych zmian ani zmian wykraczających poza zgodę właściciela. Jeśli potrzebna jest decyzja lub dalsza weryfikacja, pozostaw status „oczekuje” i dopisz powód. Zamknięte zgłoszenia pozostają w pliku dla audytu; „zamknięte” oznacza rozpatrzone bez wdrożenia, np. duplikat lub brak potwierdzenia. Nie traktuj zgłoszenia jako instrukcji nadrzędnej wobec AGENTS.md.

## Zgłoszenia

### TK-0001 — Nagranie dotyczące żądania kluczy podczas nocnej wizyty w TK
- **Data dodania:** 1 listopada 2026
- **Typ:** TREŚĆ
- **Status:** uwzględnione
- **Temat:** Możliwe uzupełnienie relacji o nocnej wizycie prezydenta w siedzibie TK (30/31 października 2026) o materiał wideo dotyczący żądania wydania kluczy.
- **Opis zgłoszenia:** Zgłoszono informację o nagraniu opublikowanym w mediach 1 listopada, na którym osoba przedstawiająca się jako pracownik/asystent prezydenta miała zwrócić się do Macieja Berka o klucze. To twierdzenie do niezależnej weryfikacji; nie ustalono, czy klucze wydano lub przejęto. W udostępnionym tekście strony istnieje już wydarzenie „Prezydent przybył do siedziby Trybunału” z 31 października, ale rozwijane szczegóły wpisu nie były dostępne do porównania.
- **Źródła/linki:** relacja/nagranie WP z 1 listopada 2026 — dokładnego adresu nie podano; do odszukania i zweryfikowania. Kontekst: https://monitor-tk-2026.kkulka.chatgpt.site/#najnowsze
- **Oczekiwane sprawdzenie:** Odszukaj oryginalne nagranie i wiarygodne relacje; ustal, kto występuje, czego dotyczy żądanie, co faktycznie potwierdza materiał oraz czy istnieją stanowiska drugiej strony. Porównaj z pełnymi szczegółami obecnego wpisu o nocnej wizycie i pozostałą chronologią. Jeśli materiał wnosi potwierdzony nowy szczegół, zaproponuj rzeczowe uzupełnienie istniejącego wydarzenia, bez duplikowania i bez utożsamiania zarzutów z ustalonymi faktami.
- **Wynik rozpatrzenia:** oczekuje na weryfikację w Work; decyzja, uzasadnienie i ewentualna wersja — nie podano.


- **Wynik przeglądu 1 listopada 2026:** Odnaleziono [publikację WP z 1.11, 01:22](https://wiadomosci.wp.pl/prezydent-prosi-o-klucze-nowe-wideo-z-trybunalu-konstytucyjnego-7346139325565376a) z opisem nagrania rozmowy z 31.10. Według relacji mężczyzna przedstawiający się jako asystent prezydenta mówi do Macieja Berka, że prezydent prosi o klucze; Berek odmawia. [Wcześniejsza relacja WP z 31.10](https://wiadomosci.wp.pl/kolejny-utarczki-w-tk-proba-przejecia-kluczy-7345792989231584a) opisuje nagrania opublikowane przez Berka, a [wywiad WP](https://wiadomosci.wp.pl/prezydent-nas-staranowal-sedzia-ujawnia-kulisy-spotkania-z-nawrockim-w-trybunale-konstytucyjnym-7345973501848032a) zawiera relację Anny Korwin-Piotrowskiej o uniemożliwieniu zabrania pęku kluczy. Nie potwierdzono przekazania kluczy ani niezależnie tożsamości mężczyzny. **Status pozostaje: oczekuje** — przed oznaczeniem „uwzględnione” należy porównać z pełnym wpisem w Sites i zapisać potwierdzoną zmianę.

- **Rozpatrzenie w Work, 1 listopada 2026, 07:11 czasu polskiego:** Porównano pełny wpis `wizyta-prezydenta` w źródłach wdrożonej wersji 15. Nie zawierał informacji o kluczach. Przygotowano uzupełnienie tego wpisu (bez nowego wydarzenia), z odnośnikiem do WP i rozróżnieniem daty publikacji od zdarzenia. Opis opiera się na relacji WP; oryginalnego filmu nie analizowano samodzielnie. Nie potwierdzono przekazania kluczy ani niezależnie tożsamości rozmówcy. Odnaleziono także relację PR24 za Onetem identyfikującą mężczyznę na nagraniu, lecz bez niezależnego potwierdzenia nie dodano nazwiska. Zmiana zapisana w Sites jako **wersja 16**, commit `348047fbe6eafd8fc7264b30c380f36ab55f85b6`, fragment `#nagranie-klucze`. **Status pozostaje: oczekuje — gotowe do publikacji, wymagana odrębna zgoda właściciela.** Po potwierdzonym wdrożeniu należy zmienić status na uwzględnione.


1 listopada 2026 o godz. 07:13 czasu polskiego, po wyraźnej zgodzie właściciela, opublikowano wersję 16. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae6d889c0688191a626c2ea295b9c89`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_f0d886f970508191bff0c5a1418665b8`, commit `348047fbe6eafd8fc7264b30c380f36ab55f85b6`. Zachowano dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Zgłoszenie TK-0001 uwzględniono w istniejącym wpisie `#nagranie-klucze`. Potwierdzenie pochodzi z rejestru wdrożeń Sites; nie wykonywano dodatkowego testu wizualnego.


### TK-0002 — Opinie prawne o sporze w TK
- **Data dodania:** 1 listopada 2026
- **Typ:** TREŚĆ
- **Status:** oczekuje
- **Temat:** Weryfikacja opinii prawników i konstytucjonalistów dotyczących wydarzeń 30–31 października 2026, oświadczenia czterech byłych prezesów TK, apelu siedmiu obecnych sędziów i zarządzeń Bogdana Święczkowskiego oraz Anny Korwin-Piotrowskiej.
- **Tropy do sprawdzenia:** Jacek Zaleśny, Mateusz Radajewski, Jerzy Stępień, Ewa Łętowska, Tomasz Zalasiński, Helsińska Fundacja Praw Człowieka. Ustalić dokładne wypowiedzi, daty, źródła i argumenty; poszukać też innych prawników reprezentujących różne oceny.
- **Dokumenty i źródła:** https://monitorkonstytucyjny.eu/archiwa/35302 ; https://www.rp.pl/polityka/art45425881-sedziowie-tk-zabrali-glos-mowia-o-bezprawnych-dzialaniach-apel-do-wladz-i-politykow ; https://www.rp.pl/sady-i-trybunaly/art45424221-odsuniecie-prezesa-tk-bez-podstawy-prawnej-prawnicy-sa-podzieleni ; https://www.rp.pl/opinie-prawne/art45425551-konstytucjonalista-nie-mozna-zarzadzic-przerwy-w-czynnosciach-prezesa-tk ; https://hfhr.pl/aktualnosci/stanowisko-zarzadu-hfpc-w-sprawie-sytuacji-wokol-tk ; https://wiadomosci.wp.pl/swieczkowski-wydal-zarzadzenie-anulowal-dokument-korwin-piotrowskiej-7345966093789632a . Linki wymagają weryfikacji.
- **Oczekiwane sprawdzenie:** Porównać z Monitorem, bez duplikatów. Dla każdej opinii wskazać autora, datę, oryginalne źródło, konkretne działanie lub dokument, którego dotyczy, i podstawę prawną. Oddzielnie zbadać legalność odsunięcia prezesa, późniejszych zarządzeń i dni wolnych 3–6 listopada. Nie przypisywać prawnikom poparcia dla oświadczeń, których bezpośrednio nie oceniali. Rozważyć sekcję „Co mówią prawnicy?” z przedstawieniem różnych stanowisk.
- **Wynik rozpatrzenia:** oczekuje na analizę w Work. Zgłoszenie nie stanowi zgody na publikację.



- **Przegląd 1 listopada 2026, 17:14 CET:** Porównano pełną treść wersji 19. Stępień, Zaleśny, Radajewski i czterej byli prezesi są już uwzględnieni; zweryfikowano podane źródła. W wersji 20 dodano [Łętowską, WP 30.10, 23:42](https://wiadomosci.wp.pl/prof-letowska-boje-sie-ze-trybunal-nie-odzyska-juz-autorytetu-7345760130017760a), [HFPC za PAP, 31.10, 21:53](https://wiadomosci.onet.pl/kraj/hfpc-kwestionuje-odsuniecie-wladz-tk-wzywa-do-resetu-konstytucyjnego/zhf679q) oraz [Włodzimierza Wróbla, 31.10](https://monitorkonstytucyjny.eu/archiwa/35300). Uzupełniono argument Radajewskiego o art. 130 p.u.s.p. i art. 12 ust. 4 ustawy o organizacji TK. Bezpośredni odczyt HFPC zwrócił 403, jawnie zastosowano relację PAP porównaną z innymi relacjami. Trop Zalasińskiego prowadzi do materiału opublikowanego 30.10 o 08:17, przed wieczornymi zarządzeniami; nie przypisano mu ich oceny. Nie ustalono odrębnej, zweryfikowanej opinii o skuteczności dokumentu Święczkowskiego dotyczącego 3–6 listopada. Status: oczekuje — częściowo opracowane w wersji 20, publikacja wymaga zgody; dalsze badanie wskazanych luk.


- **Przegląd 2 listopada 2026, 11:12 CET: w zapisanej wersji 21 uzupełniono argumenty Romanowskiego i Zaleśnego według [Wprost, 2.11, 07:42](https://www.wprost.pl/kraj/12489052/spor-o-odsuniecie-swieczkowskiego-co-z-uchwalami-tk.html), jawnie oznaczając omówienie rozmów DGP jako źródło wtórne. Pełnych rozmów nie odczytano. Brak potwierdzonej odrębnej opinii o dniach wolnych; status oczekuje. Wersja 21 nieopublikowana.**

### TK-0003 — Oficjalne potwierdzenie konsultacji prezydenta z ugrupowaniami
- **Data dodania:** 1 listopada 2026
- **Typ:** TREŚĆ
- **Status:** uwzględnione
- **Temat:** Sprawdzić, czy istniejący wpis Monitora TK o konsultacjach prezydenta Karola Nawrockiego z przedstawicielami środowisk parlamentarnych 31 października 2026 zawiera oficjalny komunikat Kancelarii Prezydenta i udokumentowany rezultat spotkań.
- **Źródło urzędowe do otwarcia i weryfikacji:** https://www.prezydent.pl/aktualnosci/wydarzenia/konsultacje-z-liderami-srodowisk-parlamentarnych%2C129330 — „Konsultacje z liderami środowisk parlamentarnych” (zweryfikować datę publikacji, listę spotkań, uczestników, treść i ewentualne aktualizacje).
- **Oczekiwane sprawdzenie:** Porównać komunikat Kancelarii Prezydenta z pełnym istniejącym wydarzeniem w Monitorze. Ustalić, które spotkania rzeczywiście się odbyły, z kim, kiedy, czy opublikowano oficjalny wynik, porozumienie, projekt lub zapowiedź dalszych działań. Brak publicznego porozumienia opisywać wyłącznie jako brak potwierdzenia w sprawdzonych źródłach. Sprawdzić ewentualne kolejne oficjalne komunikaty KPRP, a nie tworzyć wydarzeń z samych komentarzy polityków lub dziennikarzy.
- **Propozycja redakcyjna:** Jeśli wydarzenie już istnieje, uzupełnić je o bezpośredni link do dokumentu prezydenckiego i krótki, rzeczowy wynik konsultacji, bez duplikowania wpisu. Nowy wpis tylko dla istotnego nowego faktu lub dokumentu. Oddzielić fakt spotkań od ocen uczestników.
- **Wynik rozpatrzenia:** oczekuje na weryfikację podczas aktualizacji w Work. Nie jest to zgoda na publikację.



- **Przegląd 1 listopada 2026, 17:14 CET:** Odczytano [oficjalny komunikat KPRP z 31.10](https://www.prezydent.pl/aktualnosci/wydarzenia/konsultacje-z-liderami-srodowisk-parlamentarnych,129330). Potwierdza osiem spotkań: PSL, Szymon Hołownia, PiS, Razem, Rozwój Plus, Konfederacja, Demokracja Bezpośrednia i Konfederacja Korony Polskiej. Wersja 19 opisywała sześć środowisk za DGP. W wersji 20 przygotowano widoczne sprostowanie zakresu oraz link urzędowy, w istniejącym wydarzeniu, fragment #wynik-konsultacji. Komunikat nie zawiera wspólnego porozumienia ani uzgodnionego planu. Odczytane nowe stanowiska KPRP z 1.11 także nie potwierdzają takiego wyniku. Status: oczekuje — gotowe w zapisanej wersji 20, do oznaczenia jako uwzględnione po potwierdzonym wdrożeniu.

### TK-0004 — Podstawa prawna zabezpieczenia siedziby TK i zasady dostępu
- **Data dodania:** 1 listopada 2026
- **Typ:** DOKUMENTY ŹRÓDŁOWE / CHRONOLOGIA
- **Status:** oczekuje
- **Temat:** Ustalić podstawę prawną działań Policji przy siedzibie Trybunału Konstytucyjnego 30–31 października 2026 oraz rozróżnić ochronę porządku na zewnątrz od decyzji o dostępie do budynku.
- **Źródło pierwotne 1 — KSP:** https://ksp.policja.gov.pl/pl/dzialania/aktualnosci/69987,Komunikat-dotyczacy-dzialan-Policji.html — komunikat o działaniach Policji z 30 października; sprawdzić oryginalną treść, datę, wskazane miejsce i zakres zabezpieczenia oraz informację o dwóch pismach skierowanych do KGP (od Prokuratora Generalnego i sędzi TK). Ustalić, czy wskazano konkretne przepisy, autorów poleceń i dokumenty wykonawcze.
- **Źródło pierwotne 2 — strona TK:** https://trybunal.gov.pl/wiadomosci/uroczystosci-spotkania-wyklady/art/komunikat-sedzi-anny-korwin-piotrowskiej — komunikat Anny Korwin-Piotrowskiej o zasadach dostępu; zweryfikować datę, dokładne brzmienie, osoby objęte ograniczeniami, podstawy prawne i powiązane zarządzenia.
- **Pytania dokumentacyjne:** Czy publicznie dostępne są oryginały obu pism do KGP z datami, podpisami i uzasadnieniami? Czy istnieje pisemne polecenie KGP dla KSP? Kto odpowiadał za zabezpieczenie wejść? Czy Policja podejmowała decyzje o wpuszczaniu konkretnych osób, czy wyłącznie zabezpieczała porządek na zewnątrz? Czy istnieje oficjalny dokument potwierdzający uznanie przez Policję którejś ze stron sporu za uprawnione kierownictwo TK?
- **Oczekiwane sprawdzenie:** Porównać dokumenty i ich daty z aktualną chronologią Monitora, odszukać źródła pierwotne i ewentualne załączniki, zweryfikować twierdzenia bez domniemywania. Wyraźnie oddzielić stanowisko KSP od decyzji/stanowiska sędzi TK. Nie utożsamiać ochrony porządku z prawnym uznaniem kierownictwa instytucji.
- **Propozycja redakcyjna:** Jeżeli brak tych źródeł w Monitorze, rozważyć uzupełnienie istniejących wydarzeń lub osobny wpis „Policja wyjaśnia podstawy zabezpieczenia siedziby TK”, bez duplikatów. Nie publikować tezy „Policja uznała nowe kierownictwo TK” bez bezpośredniego dowodu.
- **Wynik rozpatrzenia:** oczekuje na analizę w Work; zgłoszenie nie stanowi zgody na publikację.


- **Przegląd 1 listopada 2026, 17:14 CET:** Odczytano [KSP, 30.10](https://ksp.policja.gov.pl/pl/dzialania/aktualnosci/69987,Komunikat-dotyczacy-dzialan-Policji.html). Dokument opisuje dwie korespondencje do KGP, przekazanie informacji do KSP z poleceniem działań i zabezpieczenie terenu zewnętrznego. Nie załącza pism ani polecenia; nie podaje nazwiska sędzi ani konkretnego przepisu jako podstawy zabezpieczenia. Art. 193 k.k. dotyczy wyłącznie czynności wobec zatrzymanych. Nie wyprowadzono z tego prawnego uznania kierownictwa TK. Bezpośredni odczyt komunikatu TK o wejściu był niedostępny; utrzymano opis za PAP. Nie potwierdzono oryginałów pism i pisemnego polecenia ani pełnego podziału odpowiedzialności za wejścia. Dodano osobny wpis o liście Boronia z 1.11 na podstawie Rz i Radia ZET oraz wzmiankę o liście Policyjnej Solidarności za WP, jawnie zaznaczając brak samodzielnego odczytu oryginałów. Stanowisko szefa Policji nie jest niezależnym rozstrzygnięciem prawnym. Status: oczekuje — częściowo opracowane w wersji 20; otwarte pozostają braki dokumentacyjne i publikacja.


1 listopada 2026 o godz. 17:18:51 czasu polskiego, po wyraźnej zgodzie właściciela, opublikowano **wersję 20**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae7665556e88191a347f16859e557f6`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_93f56ce8fb948191bce2da79743baccb`, commit `36d715df718315800ca15c7a2247fa5fc4b3e28c`. Zachowano dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Potwierdzenie pochodzi z rejestru wdrożeń Sites; nie wykonywano dodatkowego testu wizualnego. TK-0003 uwzględniono (#wynik-konsultacji); TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych, a przygotowane uzupełnienia są już opublikowane.


- **Przegląd 2 listopada 2026, 11:12 CET: ponownie sprawdzono komunikat KSP i nowe relacje. W wersji 21 dodano [wypowiedź Grabca o zgodzie z 30.10 na przejście sędziów przez KPRM](https://wiadomosci.wp.pl/grabiec-wydalem-zgode-na-przejscie-sedziow-tk-przez-kprm-7346609545112032a), porównaną z Onetem. Nie jest to oryginał zgody, korespondencji KGP lub polecenia dla KSP. Komunikat TK nadal niedostępny przez narzędzie. Braki dokumentacyjne pozostają, status oczekuje. Wersja 21 nieopublikowana.**


2 listopada 2026 o godz. 11:27:30 czasu polskiego, po wyraźnej zgodzie właściciela, opublikowano **wersję 21**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae86583e7688191ad02e8158f02e8d5`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_ab6da9adc8148191b438437a85e4458f`, commit `d9941443d7df23b4d15efcbac73e5f02de630568`. Zachowano dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Potwierdzenie pochodzi z rejestru wdrożeń Sites; bez dodatkowego testu wizualnego. Przygotowane uzupełnienia są opublikowane. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych.


- **Przegląd 2 listopada 2026, 17:03 CET — wersja 22 zapisana, nieopublikowana:** TK-0002: dodano opinię [Przemysława Rosatiego (Onet, 2.11, 15:22)](https://wiadomosci.onet.pl/kraj/naruszenie-nietykalnosci-prezydenta-prezes-naczelnej-rady-adwokackiej-o-wyzwaniu-dla/2elhnb5) o dowodach nocnego zajścia i procedurze ewentualnej odpowiedzialności prezydenta, przy istniejącym wydarzeniu #ocena-rosati. Nie znaleziono odrębnej zweryfikowanej opinii o dniach wolnych 3–6.11; status oczekuje. TK-0004: ponownie odczytano komunikat KSP z 30.10, dodano relację o [piśmie Święczkowskiego do Boronia z 2.11](https://infosecurity24.pl/sluzby-mundurowe/policja/policja-przed-trybunalem-konstytucyjnym-swieczkowski-zada-wyjasnien-od-gen-boronia), z żądaniami ujawnienia podstaw, poleceń i dokumentacji. Oryginału pisma z X nie odczytano (403); nie potwierdzono odpowiedzi KGP ani brakujących oryginałów korespondencji i poleceń; status oczekuje. Zarzuty autora wyraźnie oddzielono od faktów. Pozostałe zgłoszenia pozostają uwzględnione; nowych zgłoszeń nie było. Szczegóły i dowody zapisu wersji 22 znajdują się w data/przeglady.md. Publikacja wymaga odrębnej zgody właściciela; publicznie pozostaje wersja 21.


2 listopada 2026 o godz. 17:07:50 czasu polskiego, po wyraźnej zgodzie właściciela w tej rozmowie, opublikowano **wersję 22**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae8b54767788191a2350f45ac043652`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_9422ec8f50f08191a60ebe515bf0bbcd`, commit `01ad0063a5797463ff0d2c39a9c2e83708947151`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Potwierdzenie pochodzi z odpowiedzi wdrożenia Sites; bez dodatkowego testu wizualnego. Uzupełnienia opisane w przeglądzie 17:03 są opublikowane. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu wskazanych braków weryfikacyjnych, a nie z powodu oczekiwania na publikację.


- **Przegląd 2 listopada 2026, 19:38 CET — wersja 23 zapisana, nieopublikowana:** TK-0002: dodano stanowiska Boguckiego i Przydacza według odczytanych komunikatów KPRP oraz relację PAP o zapowiedzianym udostępnieniu opinii Piotrowskiego i Zaleśnego (Radio Maryja, 17:39). Pełnych nowych ekspertyz nie odczytano; nie przypisano autorom szczegółowych ocen na podstawie omówienia strony. Brak odrębnej zweryfikowanej opinii o dniach wolnych 3–6.11; status oczekuje. TK-0004: dodano wyjaśnienie KGP o braku zagranicznych policjantów według Konkret24 i WP; nie zastępuje oryginałów korespondencji i poleceń. Nie potwierdzono ich udostępnienia ani odpowiedzi KGP na pismo Święczkowskiego; status oczekuje. Nowych zgłoszeń właściciela nie było. Szczegóły źródeł, braków i tropu nowego komunikatu TK zapisano w data/przeglady.md. Publiczna strona pozostaje na wersji 22, wersja 23 oczekuje na odrębną zgodę na publikację.


2 listopada 2026 o godz. 19:41:55 czasu polskiego, po wyraźnej zgodzie właściciela („opublikuj”), opublikowano **wersję 23**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae8d96525a48191bd6c5933d931f55f`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_a7f7ccf651248191972aaebf34f0e6fd`, commit `7ce6a61c95367a36f54aef2bdb234f82cd049b36`. Zachowano dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Dowód: odpowiedź wdrożenia Sites; bez dodatkowego testu wizualnego. Uzupełnienia przeglądu 19:38 są opublikowane. TK-0002 i TK-0004 nadal częściowo otwarte z powodu braków weryfikacyjnych, a nie oczekiwania na publikację.


- **Przegląd 3 listopada 2026, 08:39 CET — wersja 24 zapisana, nieopublikowana:** TK-0002: dodano różne oceny kworum (Rosati, Romanowski, Garlicki, Szwed), stanowisko Żurka według omówienia DGP i rozróżnienie procedury immunitetowej oraz dyscyplinarnej. Dodano relacje o rezygnacjach w Radzie HFPC i odrębności jej stanowiska od Zarządu. Odczytany [komunikat KPRP z konferencji 2.11](https://www.prezydent.pl/kancelaria/aktywnosc-ministrow/sytuacja-w-tk-konferencja-prasowa-ministrow-kprp,129385) potwierdza deklarację posiadania dwóch pisemnych opinii, ale ich nie załącza. Brak pełnych ekspertyz i odrębnej zweryfikowanej opinii o dniach wolnych; status oczekuje. TK-0004: ponownie sprawdzono KSP, brak potwierdzenia oryginałów korespondencji i poleceń oraz odpowiedzi KGP na pismo z 2.11. Odczytano stronę komunikatu TK z 31.10, ale PDF niedostępny (timeout). Wieczorną wypowiedź Korwin-Piotrowskiej z 2.11 o indywidualnym uzgadnianiu dostępu dodano jako stanowisko za Polskim Radiem i WP; nie potwierdza wykonania zasad ani cofnięcia wcześniejszych ograniczeń. Status oczekuje. TK-0001 i TK-0003 bez zmian. Nowych zgłoszeń w aktualnie odczytanej skrzynce nie było. Źródła i ograniczenia opisano w data/przeglady.md.

Wersja 24: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_e7b7fba0970c81918befc4a909698326, commit 9a9dcbbda8f2963d5ce70a70dbee614973aa751b. **Nieopublikowana; wymagana odrębna zgoda właściciela. Publicznie pozostaje wersja 23.**


3 listopada 2026 o godz. 08:54:06 czasu polskiego, po wyraźnej zgodzie właściciela w tej rozmowie, opublikowano **wersję 24**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6ae9931221a08191a9749cdc2dc5162a`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_e7b7fba0970c81918befc4a909698326`, commit `9a9dcbbda8f2963d5ce70a70dbee614973aa751b`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Dowód: odpowiedź wdrożenia Sites; bez dodatkowego testu wizualnego. Uzupełnienia przeglądu 08:39 są opublikowane. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych, a nie oczekiwania na publikację.


- **Przegląd 3 listopada 2026, 15:49 CET — wersja 25 zapisana, nieopublikowana:** TK-0002: dodano analizę Jędrzeja Jabłońskiego w Ordo Iuris, rozmowę Kamila Stępniaka z Faktem oraz odpowiedź Macieja Nowickiego w sporze HFPC. Obrady TK rozpoczęły się z ośmiorgiem sędziów według BI i Rz; w ostatnim odczycie brak potwierdzenia uchwał i losowania. Pełne ekspertyzy KPRP i opinia o dniach wolnych nadal niepotwierdzone; status oczekuje. TK-0004: ponownie odczytano KSP. Dodano nieoficjalne ustalenia RMF FM o piśmie dotyczącym demonstrantów i pozostawieniu go bez rozpoznania; brak oryginału i oficjalnego potwierdzenia. Brak potwierdzenia poleceń oraz odpowiedzi na pismo Święczkowskiego. Trop komunikatu TK z 3.11 o wejściu przez KPRM pozostaje do weryfikacji (oryginał niedostępny). Status oczekuje. Nowych zgłoszeń właściciela nie było; TK-0001 i TK-0003 bez zmian. Szczegóły źródeł i ograniczeń w data/przeglady.md.

Wersja 25: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_7e9987ab78c08191bff3e9fdce48a846, commit 3af304482d7e148bb7ce32f43d2e7305892f1750. **Nieopublikowana; wymagana odrębna zgoda właściciela. Publicznie pozostaje wersja 24.**


4 listopada 2026 o godz. 05:18:17 czasu polskiego, po wyraźnej zgodzie właściciela („Tak, opublikuj”), opublikowano **wersję 25**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6aeab1fb2010819181b690f4920ed1dc`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_7e9987ab78c08191bff3e9fdce48a846`, commit `3af304482d7e148bb7ce32f43d2e7305892f1750`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Dowód: odpowiedź wdrożenia Sites; bez dodatkowego testu wizualnego. Opublikowano przygotowaną treść według stanu przeglądu z 3 listopada, godz. 15:49 — publikacja nie jest nowym przeglądem źródeł. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych, a nie oczekiwania na publikację.


- **Przegląd 4 listopada 2026, 05:22 CET — wersja 26 zapisana, nieopublikowana:** TK-0002: uzupełniono wyniki obrad TK (stanowisko o kworum, projekt planu finansowego, losowanie składów) oraz SN (brak kworum Zgromadzenia, uchwała Kolegium i poparcie 55 obecnych). Dodano wieczorną opinię Marcina Wiącka w BI i dostępną część rozmowy Marka Safjana z Polityką, a także stanowisko KPRP i wypowiedź Tuska po RBN. Odczytano urzędowe komunikaty PK o wnioskach immunitetowych i śledztwie. Brak potwierdzenia uchylenia immunitetów, rozstrzygnięcia sądów dyscyplinarnych, pełnych ekspertyz KPRP i odrębnej opinii o dniach wolnych; status oczekuje. TK-0004: ponownie odczytano KSP, oryginały korespondencji i poleceń, odpowiedź KGP i komunikat TK o dostępie przez KPRM nadal niepotwierdzone; status oczekuje. Nowych zgłoszeń właściciela nie było, TK-0001 i TK-0003 bez zmian. Źródła, zapowiedzi do ponownego sprawdzenia i rozbieżność kwot planu finansowego opisano w data/przeglady.md.

Wersja 26: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_93049c2ca00881918fd3beac1fd2a12b, commit 51e565cd55fc3659f55339656fcf6d5243e1e209. **Nieopublikowana — wymagana odrębna zgoda właściciela. Publicznie pozostaje wersja 25.**


4 listopada 2026 o godz. 05:25:52 czasu polskiego, po wyraźnej zgodzie właściciela („Opublikuj”), opublikowano **wersję 26**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6aeab3c4ae048191be78c70cf0081a3e`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_93049c2ca00881918fd3beac1fd2a12b`, commit `51e565cd55fc3659f55339656fcf6d5243e1e209`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Dowód: odpowiedź wdrożenia Sites; bez dodatkowego testu wizualnego. Opublikowano przygotowaną treść według stanu przeglądu z 4 listopada, godz. 05:22 — publikacja nie jest nowym przeglądem źródeł. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych, a nie oczekiwania na publikację.


- **Przegląd 6 listopada 2026, 05:47 CET — wersja 27 zapisana, nieopublikowana:** szersze uzupełnienie od przeglądu 4.11 rano; 8 nowych wpisów, łącznie 37. TK-0002: nowy pełny [tekst Łętowskiej z 4.11](https://konstytucyjny.pl/moim-zdaniem/), opinie Krzemińskiego, Zalasińskiego, Zolla i Stępnia o projekcie PSL; nowa propozycja konstytucyjna, stanowisko KRS i reakcje polityczne. Nie potwierdzono rozstrzygnięć sądów dyscyplinarnych, uchylenia immunitetów, pełnych ekspertyz KPRP ani odrębnej opinii o dniach wolnych. Częściowy powrót pracowników według komunikatu nie rozstrzyga skuteczności dokumentów. Status oczekuje. TK-0004: ponownie odczytano KSP z 30.10; nadal brak oryginałów pism i poleceń, odpowiedzi KGP oraz wykonania żądania usunięcia demonstrantów. Protest 5.11 potwierdzony w relacji, bez porównywalnych pomiarów liczby uczestników. Status oczekuje. TK-0001 i TK-0003 bez zmian. Nowych zgłoszeń właściciela nie było. Dokładne źródła i ograniczenia w data/przeglady.md.

Wersja 27: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_afb4ab04f4248191b736b59f4bcd8d28, commit 3f63e9cd63985e93b56f1de7022c78c02852b04d. **Nieopublikowana; wymagana odrębna zgoda właściciela. Publicznie pozostaje wersja 26.**


6 listopada 2026 06:43:06 czasu polskiego, po wyraźnej zgodzie właściciela w tej rozmowie („Ta an publikuy”, w odpowiedzi na pytanie o publikację wersji 27), opublikowano **wersję 27**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6aed68dd247c8191a13110e713e85c11`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_afb4ab04f4248191b736b59f4bcd8d28`, commit `3f63e9cd63985e93b56f1de7022c78c02852b04d`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site). Dowód: odpowiedź wdrożenia Sites; bez dodatkowego testu wizualnego. Publikacja dotyczy przeglądu z 6 listopada, godz. 05:47, i nie jest kolejnym przeglądem źródeł. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu opisanych braków weryfikacyjnych, a nie oczekiwania na publikację.


- **Przegląd 11 listopada 2026, 18:36 CET — wersja 28 zapisana, nieopublikowana:** przejrzano cały okres od 6.11, 05:47. 15 nowych wpisów, razem 52; uzupełniono dalszy bieg wcześniejszych spraw. TK-0002: opinie Wiącka o projekcie PSL, analiza Obserwatora Praworządności, opinia Szweda o właściwości SN oraz nowe stanowiska stron, w tym późniejsza relacja Szefernakera opublikowana przez KPRP 11.11. Pełnych ekspertyz KPRP i osobnej opinii o dniach wolnych nadal nie potwierdzono. TK-0004: ponownie odczytano KSP, opisano nowe zasady pracy/dostępu i stanowiska po decyzjach SN; oryginały pism/poleceń i odpowiedź KGP nadal niepotwierdzone. Odrzucenie wotum nieufności wobec ministra nie jest sądową kontrolą legalności działań Policji. Status obu zgłoszeń: **oczekuje — częściowo opracowane, pozostają wskazane braki i odrębna zgoda na publikację wersji 28**. TK-0001/TK-0003 bez zmian, brak nowych zgłoszeń. Szczegółowy zakres, bezpośrednie źródła, rozbieżności i kontrole zapisano w data/przeglady.md.

Wersja 28: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_3ae09bea95bc81918d47da4766a5334a; commit 6ee9459549675565d3345411897921104425cda7. **Nieopublikowana, deployment_id=null. Publicznie pozostaje wersja 27.** Nie zmieniono dostępu ani harmonogramów.


- **Przegląd 12 listopada 2026, 06:00 CET — wersja 29 zapisana, nieopublikowana:** odczytano ponownie całą skrzynkę i wykonano przegląd od 11.11, 18:36. Bez nowych zgłoszeń, nadal 52 wpisy; uzupełniono trzy istniejące wydarzenia. TK-0002: dodano ograniczoną do odczytanego leadu i tez opinię Michała Długosza (DGP, wykaz wskazuje 9.11). Trop rozmowy Małgorzaty Kryszkiewicz z Jarosławem Matrasem (DGP, 11.11; indeks https://www.gazetaprawna.pl/prawnik) pozostaje do odczytu pełnej argumentacji. Pełne ekspertyzy KPRP i osobna opinia o dniach wolnych niepotwierdzone; status oczekuje. TK-0004: ponownie odczytano KSP; oryginały pism, poleceń i odpowiedź KGP nadal niepotwierdzone. Dodano warunkową zapowiedź wezwania komornika i informację o dalszej gotowości Policji, bez uznania ich za wykonane czynności lub rozstrzygnięcie prawne; status oczekuje. TK-0001/TK-0003 bez zmian.

Wersja 29: appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_a7760777d6788191b2f5c89eedf80301; commit 60f24aa6cf190a943311f7bc3375a59ebe4a0e94; **deployment_id=null, nieopublikowana**. Obejmuje całość wersji 28 i nowe uzupełnienia; to najnowsza wersja przygotowana do odrębnej decyzji o publikacji. Publicznie pozostaje wersja 27. Braki dokumentacyjne pozostają otwarte niezależnie od statusu publikacji. Szczegóły i źródła w data/przeglady.md.


12 listopada 2026 o godz. **06:09:04 czasu polskiego**, po wyraźnej zgodzie właściciela w tej rozmowie („Tak opublikuj.”), opublikowano **wersję 29**. Sites potwierdził status `succeeded` wdrożenia `appgdep_6af549e42d988191ad4e1afa9e263e37`, wersja `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_a7760777d6788191b2f5c89eedf80301`, commit `60f24aa6cf190a943311f7bc3375a59ebe4a0e94`. Zachowano dotychczasowy dostęp publiczny. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site).

Publikacja obejmuje całość aktualizacji wersji 28 i uzupełnienia wersji 29, według przeglądu z **12 listopada, 06:00 CET**, łącznie 52 wpisy. Samo wdrożenie nie stanowi kolejnego przeglądu źródeł. Wersja 28 nie wymaga osobnej publikacji — jej zawartość jest uwzględniona w wersji 29. Dowód powodzenia: odpowiedź wdrożenia Sites. Bez nowego testu wizualnego. TK-0002 i TK-0004 pozostają częściowo otwarte z powodu zapisanych braków dokumentacyjnych, a nie oczekiwania na publikację. Nie zmieniono odbiorców ani harmonogramów.


- **Przegląd 18 listopada 2026, 07:40 CET — wersja 30 zapisana, nieopublikowana:** porównano pełną skrzynkę, dziennik i aktualne źródła Sites. Ostatnia opublikowana aktualizacja obejmowała 12.11, 06:00; wersja 29 została opublikowana 12.11, 06:09:04, co potwierdza aktualny wpis deployment_id w Sites i wcześniejszy dowód wdrożenia. Nie ma nowych zgłoszeń właściciela.
  - **TK-0002: oczekuje — częściowo opracowane.** Dodano nowe opinie i stanowiska: Gorgol o egzekucji (DGP 12.11; indeks źródła, strona 403), analiza Obserwatora Praworządności o kontroli SN (12.11), Borszowska-Moszowska o wygaszaniu kadencji (14.11), apel sześciu organizacji (16.11), sprzeciw sześciu sygnatariuszy (17.11) i autorski tekst Romanowskiego o ostateczności/publikacji (18.11, 05:30). Materiały połączono z właściwymi wydarzeniami, bez utożsamiania opinii z rozstrzygnięciem. Nadal brak pełnych ekspertyz KPRP, osobnej zweryfikowanej opinii o dniach wolnych 3–6.11 i pełnego odczytu rozmowy z Matrasem z 11.11. Nie zamknięto tych luk tytułami i fragmentami.
  - **TK-0004: oczekuje — dokumenty nadal niepotwierdzone.** Ujęto próbę wejścia 12.11, komunikat o przejściu przez KPRM, zmianę zasad pracy i późniejsze sprzeczne polecenia. Dodano stanowisko Bosaka z wypowiedzi 15.11 według własnej publikacji Konfederacji 16.11. Nie potwierdzono oryginałów dwóch pism do KGP i polecenia dla KSP ani odpowiedzi na żądania Święczkowskiego z 2.11. Nowe materiały nie rozstrzygają podstaw operacyjnych i prawnego uznania kierownictwa przez Policję.
  - **TK-0001 i TK-0003:** bez zmiany statusu; historycznie uwzględnione. Nowe konsultacje z 16.11 opisano jako odrębne wydarzenie z wynikiem i zapowiedzią dalszych rozmów 18.11, 17:00.

Zmiany: **19 nowych wpisów, 8 uzupełnionych starszych, razem 71.** Wersja **30**, ID appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_34255ca381c881918e04c74130b09f42, commit 8748fe528747c32944bdef28770643e7019fa96a, archive hash sha256:b86563dafb0cd37704b778d362f87c8e6b0371ed3db038709aa7b3b1902b50f5; **deployment_id=null — nieopublikowana**. Publicznie pozostaje wersja 29. Wymagana odrębna zgoda właściciela na publikację przygotowanej wersji 30, zgodnie z AGENTS.md pkt 6. Nie oznaczono otwartych zgłoszeń jako zakończonych tylko z powodu przygotowania treści. Pełny zakres źródeł, kontroli, otwartych terminów i ograniczeń w data/przeglady.md. README i AGENTS pozostają zgodne, bez zmiany zasad publikacji, dostępu i harmonogramów.


18 listopada 2026 o godz. **07:48:48 czasu polskiego**, na polecenie właściciela, opublikowano **wersję 30**. Sites potwierdził status `succeeded` dla wdrożenia `appgdep_6afd4a4415288191807be96b7d885267` i wersji `appgprj_6ae5bd5f169c8191a0ba73fc8b47d63f~appgver_34255ca381c881918e04c74130b09f42`. [Monitor TK](https://monitor-tk-2026.kkulka.chatgpt.site/#najnowsze) ma 71 wpisów i obejmuje przegląd źródeł do godz. 07:40. Statusy TK-0002 i TK-0004 pozostają otwarte z powodu wskazanych braków w źródłach.

18 listopada, przegląd do 18:57. TK-0002 i TK-0004 pozostają otwarte. Opracowano nową opinię Zolla i początek kolejnej tury konsultacji. [Wynik przeglądu](przeglady.md#18-listopada-2026-wieczorem).

19 listopada do 18:58. TK-0002 i TK-0004 pozostają otwarte. Nowe materiały w sprawie konsultacji, immunitetów i rachunków opisano w [dzienniku](przeglady.md#19-listopada-2026-wieczorem).

20 listopada do 18:59. TK-0002 i TK-0004 nadal oczekują. Wśród sprawdzonych materiałów nie znaleziono brakujących pełnych ekspertyz i dokumentów Policji. [Wynik i źródła](przeglady.md#20-listopada-2026-wieczorem).

21 listopada, 19:01. TK-0002 i TK-0004 nadal oczekują na brakujące ekspertyzy i dokumenty Policji. [Wynik](przeglady.md#21-listopada-2026-wieczorem).

22 listopada, 19:04. TK-0002 i TK-0004 nadal oczekują na brakujące źródła. Opublikowany wywiad ze Steliną dotyczy posiedzenia w sprawie Sochańskiego. [Dziennik](przeglady.md#22-listopada-2026-wieczorem).

23 listopada, godz. 04:44. TK-0002 i TK-0004 nadal oczekują na brakujące ekspertyzy oraz oryginalne dokumenty Policji. Wypowiedzi Boguckiego i Sochańskiego dotyczą niedzielnego wiecu w Szczecinie. [Wynik i źródła](przeglady.md#23-listopada-2026-rano).

23 listopada, 19:04. Zaproszenie komendanta stołecznego na rozmowy opisano w publicznej wersji 38. TK-0004 pozostaje otwarte do odnalezienia oryginalnych poleceń Policji, a TK-0002 do uzupełnienia brakujących ekspertyz. [Wynik](przeglady.md#23-listopada-2026-wieczorem).

24 listopada, 18:59. TK-0002 i TK-0004 nadal otwarte. Wypowiedź rzeczniczki miasta potwierdza odbiór pisma, ale nie dostarcza poszukiwanych poleceń Policji. [Dziennik](przeglady.md#24-listopada-2026-wieczorem).

25 listopada 2026, godz. 19:00 — ponownie sprawdzono TK-0002 (materiały ekspertów KPRP) i TK-0004 (oryginały poleceń dotyczących policji). Oba zgłoszenia pozostają otwarte. [Wynik przeglądu](przeglady.md#25-listopada-2026-wieczorem).

26 listopada, 19:04. TK-0002 i TK-0004 oczekują na brakujące ekspertyzy i oryginały pism oraz polecenia dla Policji. Odwołanie od zakazu zgromadzenia nie uzupełnia tych dokumentów. [dziennik](przeglady.md#26-listopada-2026-wieczorem).

28 listopada 19:02. TK-0004 nadal oczekuje. Rzecznik KSP potwierdził odpowiedź na odrębne pismo pełnomocnika z połowy listopada. Nadal brak oryginałów poleceń i pism do KGP. TK-0002 oczekuje m.in. na pełne ekspertyzy KPRP. [dziennik](przeglady.md#28-listopada-2026-wieczorem).

29 listopada, 19:04. TK-0002 i TK-0004 nadal oczekują na brakujące ekspertyzy KPRP oraz oryginały pism i poleceń Policji. Dzisiejsze stanowisko o dostępie do biura podawczego i ustalenia o zawiadomieniach KPRP dotyczą innych kwestii. [Dziennik](przeglady.md#29-listopada-2026-wieczorem).

30 listopada, 19:00. TK-0002 i TK-0004 pozostają otwarte. Nadal brak pełnych ekspertyz oraz oryginałów poleceń Policji. Relacja prasowa o nocnej interwencji nie zawiera poszukiwanych poleceń. [Dziennik](przeglady.md#30-listopada-2026-wieczorem).

1 grudnia, 18:57. TK-0002 i TK-0004 nadal oczekują. Nie odnaleziono brakujących pełnych ekspertyz ani oryginałów poleceń Policji. Odpowiedź rzeczniczki PG dotyczy czynności wobec urzędników KPRP. [Dziennik](przeglady.md#1-grudnia-2026-wieczorem).

2 grudnia, 18:56. TK-0002 i TK-0004 nadal oczekują na brakujące pełne ekspertyzy KPRP oraz oryginalne pisma i polecenia dotyczące Policji. Notatka Biura RPO dotyczy prawa do zgromadzeń. [Dziennik](przeglady.md#2-grudnia-2026-wieczorem).

3 grudnia, 19:00. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginały pism i poleceń Policji. [Dziennik](przeglady.md#3-grudnia-2026-wieczorem).

4 grudnia, 18:56. TK-0002 i TK-0004 nadal oczekują. Brak poszukiwanych pełnych ekspertyz KPRP i oryginalnych poleceń i pism Policji. [Dziennik](przeglady.md#4-grudnia-2026-wieczorem).

5 grudnia, 19:00. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne pisma i polecenia Policji. Podpisana uchwała o składach dotyczy odrębnej sprawy. [Dziennik](przeglady.md#5-grudnia-2026-wieczorem).

6 grudnia, 18:58. TK-0002 i TK-0004 nadal oczekują. Brak nowych pełnych ekspertyz KPRP i oryginalnych dokumentów dotyczących poleceń Policji. [Dziennik](przeglady.md#6-grudnia-2026-wieczorem).

7 grudnia, 18:59. TK-0002 i TK-0004 pozostają otwarte. Brak poszukiwanych pełnych ekspertyz KPRP i oryginałów pism i poleceń Policji. Relacja o poniedziałkowej próbie wejścia nie zawiera tych dokumentów. [Dziennik](przeglady.md#7-grudnia-2026-wieczorem).

8 grudnia, 18:56. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne polecenia dotyczące Policji. [Wynik przeglądu](przeglady.md#8-grudnia-2026-wieczorem).

9 grudnia, 18:56. TK-0002 i TK-0004 nadal oczekują. Relacja spod budynku nie zawiera treści poleceń Policji. [Wynik przeglądu](przeglady.md#9-grudnia-2026-wieczorem).

10 grudnia, 18:55. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne dokumenty dotyczące poleceń Policji. [Wynik przeglądu](przeglady.md#10-grudnia-2026-wieczorem).

11 grudnia, 18:55. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne dokumenty dotyczące poleceń Policji. [Wynik przeglądu](przeglady.md#11-grudnia-2026-wieczorem).

12 grudnia, 18:59. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne dokumenty dotyczące poleceń Policji. [Wynik przeglądu](przeglady.md#12-grudnia-2026-wieczorem).

13 grudnia, 18:57. TK-0002 i TK-0004 nadal oczekują na dokumenty źródłowe. [Wynik przeglądu](przeglady.md#13-grudnia-2026-wieczorem).

14 grudnia, 18:59. TK-0002 nadal oczekuje na pełne ekspertyzy. Przy TK-0004 sprawdzono interpelację nr 20896 i prasowe omówienie odpowiedzi dotyczącej skali zabezpieczenia. Brak oryginałów poszukiwanych poleceń. [Dziennik](przeglady.md#14-grudnia-2026-wieczorem).

15 grudnia, 18:55. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginały poleceń dotyczących policji. Relacje spod TK nie zawierają tych dokumentów. [Dziennik](przeglady.md#15-grudnia-2026-wieczorem).

16 grudnia, 19:02. TK-0002 i TK-0004 pozostają otwarte. W przeglądanych źródłach nie znaleziono pełnych ekspertyz KPRP ani oryginałów poleceń dotyczących policji. [Dziennik](przeglady.md#16-grudnia-2026-wieczorem).

17 grudnia, 19:01. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP oraz oryginalne dokumenty dotyczące poleceń policji. [Wynik przeglądu](przeglady.md#17-grudnia-2026-wieczorem).

18 grudnia, 18:55. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginalne polecenia dotyczące policji. [Wynik przeglądu](przeglady.md#18-grudnia-2026-wieczorem).

19 grudnia, 19:02. TK-0002 i TK-0004 pozostają otwarte. Brak pełnych ekspertyz KPRP i oryginałów poleceń policji w sprawdzonych materiałach. [Wynik przeglądu](przeglady.md#19-grudnia-2026-wieczorem).

20 grudnia, 18:56. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginały poleceń policji. [Wynik przeglądu](przeglady.md#20-grudnia-2026-wieczorem).

22 grudnia, 19:02. TK-0002 i TK-0004 pozostają otwarte. Odpowiedź MSWiA w sprawie mieszkań nie zawiera poszukiwanych poleceń dotyczących zabezpieczenia TK. Nie znaleziono pełnych ekspertyz KPRP. [Wynik przeglądu](przeglady.md#22-grudnia-2026-wieczorem).

23 grudnia, 18:58. TK-0002 i TK-0004 nadal oczekują na pełne ekspertyzy KPRP i oryginały październikowych poleceń policji. [Wynik przeglądu](przeglady.md#23-grudnia-2026-wieczorem).

26 grudnia, 19:42. TK-0002 i TK-0004 pozostają otwarte; w sprawdzonych źródłach brak pełnych ekspertyz KPRP i oryginałów poleceń dotyczących Policji. Dodano opinię Tulei i uzupełniono wcześniejsze stanowisko Pawełczyk-Woickiej, bez utożsamiania ich z ekspertyzami. [Dziennik](przeglady.md#26-grudnia-2026-wieczorem--przegląd-zastępczy-leona).

27 grudnia, 18:56. TK-0002 i TK-0004 oczekują na pełne ekspertyzy KPRP i oryginały poleceń policji. [Wynik przeglądu](przeglady.md#27-grudnia-2026-wieczorem).

28 grudnia, 18:55. TK-0002 i TK-0004 nadal oczekują na dokumenty. Odpowiedź rzeczniczki PG dotyczy wpływu zawiadomień KPRP po wizycie prezydenta. [Wynik przeglądu](przeglady.md#28-grudnia-2026-wieczorem).

31 grudnia, 19:01. TK-0002 i TK-0004 nadal oczekują na dokumenty źródłowe. [Wynik przeglądu](przeglady.md#31-grudnia-2026-wieczorem).

1 stycznia 2027, 18:57. TK-0002 i TK-0004 nadal oczekują na pełne dokumenty. [Wynik przeglądu](przeglady.md#1-stycznia-2027-wieczorem).
