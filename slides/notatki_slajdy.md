# Notatki do slajdów

Źródło: tmp.html

Liczba slajdów z notatkami: **18**

## 1. SIFT, SuperPoint, SuperGlue i LightGlue

Dzień dobry wszystkim. Witam na prezentacji poświęconej jednemu z najbardziej fascynujących i fundamentalnych zagadnień w wizji komputerowej, czyli dopasowywaniu cech obrazu. Temat naszego dzisiejszego spotkania to: "SIFT, SuperPoint, SuperGlue i LightGlue – od klasycznych cech do głębokiego dopasowywania obrazów".

Zastanowimy się dzisiaj, jak komputery "widzą" i – co ważniejsze – jak rozpoznają te same fragmenty świata na zupełnie różnych zdjęciach. Jest to kluczowa umiejętność dla autonomicznych samochodów, dronów, czy systemów rozszerzonej rzeczywistości (AR). Przejdziemy drogę od algorytmu SIFT, który zrewolucjonizował tę dziedzinę na przełomie wieków, opierając się na sprytnej matematyce, aż po najnowsze rozwiązania oparte na głębokich sieciach neuronowych, takie jak SuperPoint czy LightGlue.

Zobaczycie, jak ewoluowało podejście inżynierów – od ręcznego projektowania detektorów do trenowania sztucznej inteligencji, która sama uczy się, co na obrazie jest ważne. Nie martwcie się, jeśli nie jesteście ekspertami od deep learningu – będziemy używać prostego języka i skupimy się na intuicji, a nie na skomplikowanych wzorach. [Pauza] Zapraszam do wspólnej podróży przez historię i nowoczesność computer vision.

---

## 2. Motywacja: po co nam cechy?

Zanim przejdziemy do skomplikowanych algorytmów, zadajmy sobie proste pytanie: po co w ogóle to robimy? Dlaczego tak bardzo zależy nam na znajdowaniu "cech" na obrazach?

Wyobraźcie sobie, że chcecie skleić panoramę z kilku zdjęć z wakacji. [Wskazanie na obrazek po prawej] Macie zdjęcie A i zdjęcie B, które częściowo się pokrywają. Dla nas, ludzi, to oczywiste: "O, tu jest ten sam róg dachu, a tu to samo okno". Ale komputer widzi tylko miliony pikseli o różnych wartościach kolorów.

Aby komputer mógł "zrozumieć", że te dwa obrazy przedstawiają to samo miejsce, musimy znaleźć na nich punkty wspólne. I tu wchodzą dwa kluczowe pojęcia, które będą się przewijać przez całą prezentację.

Pierwsze to **Punkt Kluczowy (Keypoint)**. To po prostu charakterystyczne miejsce – róg budynku, czubek góry, krawędź znaku drogowego. Coś, co wyróżnia się z tła.

Drugie pojęcie to **Deskryptor**. Sam punkt to tylko współrzędne (x, y). Deskryptor to jego "cyfrowy odcisk palca". To matematyczny opis tego, jak wygląda otoczenie punktu. Dzięki deskryptorom komputer może porównać punkt ze zdjęcia A z punktem ze zdjęcia B i powiedzieć: "Tak, to ten sam fragment rzeczywistości", mimo że zdjęcie zostało zrobione pod innym kątem lub przy innym świetle.

To właśnie na tym mechanizmie opiera się nie tylko tworzenie panoram, ale też nawigacja robotów, systemy AR nakładające filtry na twarz czy mapowanie terenu przez drony.

---

## 3. Pipeline dopasowywania

Spójrzmy teraz na to, jak wygląda typowy proces – czyli "pipeline" – łączenia dwóch obrazów. Niezależnie od tego, czy używamy starego algorytmu sprzed 20 lat, czy najnowszej sieci neuronowej, logika pozostaje podobna, choć zmieniają się narzędzia.

Proces zaczyna się od **Detekcji**. [Wskazanie na pierwszy blok] Komputer przeszukuje obraz w poszukiwaniu "interesujących" miejsc. Nie chcemy analizować nieba czy gładkiej ściany – szukamy rogów, krawędzi, kontrastowych plam.

Kiedy mamy już punkty, przechodzimy do **Opisu**. [Wskazanie na drugi blok] Dla każdego punktu tworzymy deskryptor. To tak, jakbyśmy każdemu punktowi przypisali unikalny kod kreskowy opisujący jego wygląd. W tradycyjnym SIFT te dwa etapy (Detekcja i Opis) są kluczowe. Robi to też sieć SuperPoint.

Następnie mamy **Dopasowanie (Matching)**. [Wskazanie na środkowy blok] Bierzemy "kody kreskowe" z jednego obrazu i szukamy najbardziej podobnych na drugim. To proste porównywanie: "Kto jest moim bliźniakiem?".

Ale uwaga – ten proces jest omylny! Często okno w jednym budynku wygląda tak samo jak okno w innym. Dlatego kluczowy jest krok czwarty: **Weryfikacja i odrzucenie błędów**. Tutaj używamy statystyki (np. algorytmu RANSAC), żeby wyrzucić pary, które "nie pasują" do ogólnego ruchu kamery. To właśnie w tych dwóch krokach (3 i 4) błyszczą SuperGlue i LightGlue – robią to znacznie inteligentniej niż prosta matematyka.

Na samym końcu, gdy mamy już pewne pary, możemy obliczyć **Geometrię** – czyli matematycznie określić, jak przesunęła się kamera.

---

## 4. Homografia: intuicja

Słowo "homografia" może brzmieć groźnie, ale intuicja, która za nim stoi, jest bardzo prosta i spotykacie się z nią na co dzień.

[Pokaż na slajdzie obraz po lewej (pomarańczowy)]
Wyobraźcie sobie kartkę papieru A4 leżącą na biurku. Jeśli zrobicie jej zdjęcie pod kątem, na obrazie nie będzie ona prostokątem, ale jakimś dziwnym czworokątem. Boki, które w rzeczywistości są równoległe, na zdjęciu zbiegają się gdzieś w perspektywie.

[Pokaż na macierz H]
Homografia to właśnie ten "matematyczny przepis" – macierz 3 na 3 – który mówi nam, jak przekształcić ten "kopnięty" widok z powrotem w idealny prostokąt, tak jakbyśmy patrzyli na kartkę prosto z góry [wskazanie na obraz niebieski].

To dokładnie ten mechanizm, który działa w aplikacjach typu "skaner w telefonie". Gdy robicie zdjęcie dokumentu pod kątem, a aplikacja go "prostuje" i wycina, w tle obliczana jest właśnie homografia.

W naszych algorytmach (SIFT czy SuperPoint) homografia pełni rolę "sędziego". Jeśli znajdziemy grupę punktów na jednym obrazie i odpowiadającą im grupę na drugim, to jeśli te punkty leżą na płaskiej powierzchni (np. ścianie budynku), muszą dać się połączyć jedną macierzą homografii. Jeśli się nie dają – to znaczy, że nasze dopasowania są błędne.

---

## 5. Gradient i jego kierunek

Przejdźmy teraz do absolutnych podstaw tego, jak komputer "rozumie" kształty. Dla nas krawędź stołu czy framuga okna to po prostu linia. Dla komputera, który widzi tylko siatkę liczb (pikseli), krawędź to nagła, gwałtowna zmiana wartości.

Spójrzcie na ten schemat po prawej. Mamy tu wycinek obrazu. Po lewej stronie wartości są niskie, bliskie zeru – to ciemny obszar. Po prawej wartości są wysokie, bliskie 255 – to jasny obszar. Przejście między nimi to nasza krawędź.

Tu wchodzi pojęcie **gradientu**. Gradient to po prostu matematyczny opis tej zmiany. To wektor, strzałka, która mówi nam dwie rzeczy:
Po pierwsze: **jak mocna** jest zmiana (czyli jak duży jest kontrast). To długość wektora.
Po drugie: **w którą stronę** robi się jaśniej. To zwrot wektora. Gradient zawsze "celuje" w stronę wyższych wartości.

Dlaczego to takie ważne dla SIFT? Bo kolory mogą się zmieniać – wystarczy, że słońce zajdzie za chmurę. Ale **kierunek zmian** (czyli to, że nos jest jaśniejszy od cienia pod nim, albo że niebo jest jaśniejsze od góry) pozostaje zazwyczaj taki sam. Dlatego deskryptory oparte na gradientach są tak odporne na zmiany oświetlenia. SIFT nie zapamiętuje "koloru piksela", ale "kierunek, w którym piksel sąsiaduje z jaśniejszym kolegą".

---

## 6. Różnica Gaussów (DoG)

Przejdźmy teraz do serca algorytmu SIFT, czyli metody, w jaki sposób komputer w ogóle zauważa, że w danym miejscu jest coś ciekawego. Nazywa się to Różnicą Gaussów, w skrócie DoG (Difference of Gaussians).

Na pewno kojarzycie filtr Gaussa z programów graficznych – służy do rozmywania obrazu. Matematycznie jest to splot obrazu z funkcją Gaussa. Ale po co mielibyśmy psuć ostrość zdjęcia?

Otóż wyobraźcie sobie, że bierzemy to samo zdjęcie i rozmywamy je dwa razy. Raz leciutko (sigma), a drugi raz trochę mocniej (k razy sigma). [Wskazanie na schemat po prawej]. Mamy więc obraz A, który jest trochę nieostry, i obraz B, który jest bardzo nieostry.

Genialny, a zarazem prosty pomysł polega na tym, żeby odjąć te dwa obrazy od siebie. Co wtedy zostaje? Znikają jednolite płaszczyzny (bo rozmycie ich nie zmienia), znika szum, a zostają tylko miejsca, gdzie nastąpiła zmiana – krawędzie i tak zwane "bloby", czyli plamy jasności.

To działanie jest w rzeczywistości bardzo sprytną aproksymacją bardziej skomplikowanego operatora zwanego Laplacian of Gaussian (LoG). SIFT używa DoG, ponieważ odejmowanie pikseli jest dla komputera błyskawiczne, dużo szybsze niż liczenie drugich pochodnych. Dzięki temu algorytm może szybko przeskanować cały obraz w poszukiwaniu stabilnych punktów.

---

## 7. SIFT: Przegląd

Przejdźmy teraz do algorytmu, który przez lata był absolutnym królem w tej dziedzinie. Mowa o SIFT, czyli Scale-Invariant Feature Transform. Został opublikowany przez Davida Lowe'a w 2004 roku i z miejsca stał się standardem przemysłowym.

Dlaczego SIFT był tak rewolucyjny? [Wskazanie na pierwszy punkt] Przede wszystkim ze względu na swoją niezmienniczość na skalę. To oznacza, że SIFT potrafi rozpoznać ten sam róg budynku zarówno na zdjęciu zrobionym z odległości 5 metrów, jak i 50 metrów. Wcześniejsze algorytmy gubiły się, gdy obiekt zmieniał swój rozmiar na obrazie. SIFT "widzi" struktury niezależnie od powiększenia.

Druga kluczowa cecha to odporność na obrót. [Wskazanie na drugi punkt] Możecie obrócić zdjęcie o 90, 180 czy dowolną liczbę stopni, a deskryptor SIFT pozostanie taki sam. Algorytm "ustawia się" względem lokalnego kierunku krawędzi, co czyni go niewrażliwym na rotację kamery.

Trzecia sprawa to oświetlenie. [Wskazanie na trzeci punkt] SIFT radzi sobie całkiem nieźle, gdy jedno zdjęcie jest jasne, a drugie ciemne, dzięki sprytnemu normalizowaniu wektorów.

Chociaż dzisiaj mamy sieci neuronowe, SIFT wciąż jest używany jako solidny punkt odniesienia (baseline). Jest to algorytm "ręcznie zaprojektowany" – to znaczy, że jego twórca, David Lowe, wymyślił każdy krok matematyczny, opierając się na wiedzy o przetwarzaniu sygnałów, a nie na uczeniu maszynowym. To klasyka, którą warto znać.

---

## 8. SIFT: Kroki Algorytmu

Przejdźmy teraz do konkretów – jak dokładnie działa algorytm SIFT? To klasyk, który wyznaczył standardy na lata. Cały proces składa się z czterech głównych etapów, które możecie zobaczyć na schemacie.

[Pauza, wskazanie na lewą stronę]
Zaczynamy od **Ekstremów w przestrzeni skali**. Używamy do tego wspomnianej wcześniej Różnicy Gaussów (DoG). Wyobraźcie sobie piramidę obrazów – od ostrych do bardzo rozmytych. SIFT szuka punktów, które są wyraźne ("ekstremalne") na każdym poziomie tej piramidy. To zapewnia niezmienniczość na skalę – nieważne czy obiekt jest blisko, czy daleko.

Krok drugi to **Precyzyjna lokalizacja**. Surowe punkty z pierwszego kroku są często niedokładne. Tutaj matematycznie doprecyzowujemy ich pozycję z dokładnością do ułamka piksela i – co ważne – bezlitośnie wyrzucamy punkty leżące na prostych krawędziach (bo są mylące) oraz te o zbyt małym kontraście. Zostają tylko najlepsi kandydaci.

[Przejście do prawej strony, niebieskie bloki]
Trzeci etap to **Przypisanie orientacji**. Aby algorytm działał nawet jak obrócimy zdjęcie do góry nogami, każdy punkt dostaje swój "kierunek północny" na podstawie lokalnych gradientów. Wszystkie kolejne obliczenia są wykonywane względem tego kierunku, co daje nam niezmienniczość na rotację.

I finał – **Budowa deskryptora**. Wokół punktu bierzemy wycinek obrazu, dzielimy go na siatkę 4 na 4 i w każdym okienku zliczamy kierunki gradientów. Wynikiem jest wektor 128 liczb. To jest właśnie ten słynny deskryptor SIFT – unikalny "odcisk palca" fragmentu obrazu, który pozwala nam go rozpoznać na innym zdjęciu.

---

## 9. SuperPoint: Pomysł

Przejdźmy teraz do nowoczesnego podejścia. Po latach dominacji algorytmów ręcznych, w 2018 roku zespół MagicLeap zaprezentował SuperPoint. To był przełom.

[Wskazanie na schemat po prawej] Spójrzcie na ten diagram. Głównym pomysłem SuperPoint jest użycie Głłębokiej Sieci Neuronowej (CNN), która robi wszystko "za jednym zamachem". W SIFT mieliśmy osobne etapy: najpierw szukaliśmy punktów, potem je opisywaliśmy. Tutaj mamy jedną sieć - tak zwany "Wspólny Enkoder" (Shared Encoder).

Ten enkoder pobiera obraz i przetwarza go na mapę cech. Następnie sieć rozdziela się na dwie "głowy".
[Wskazanie na lewą głowę na schemacie] Pierwsza to głowa detekcji. Odpowiada na pytanie "Gdzie są punkty?". Tworzy mapę prawdopodobieństwa dla każdego piksela.
[Wskazanie na prawą głowę] Druga to głowa opisu. Odpowiada na pytanie "Jaki to punkt?". Generuje unikalny wektor (deskryptor) dla każdego punktu.

Dlaczego to jest lepsze? [Punkt 3] Ponieważ sieć "uczy się" na milionach przykładów. SIFT został zaprojektowany przez człowieka, który musiał przewidzieć, jak wygląda "dobry punkt". SuperPoint sam odkrywa, jakie cechy są najbardziej powtarzalne i odporne na zmiany oświetlenia czy perspektywy.

Co więcej, mimo że to sieć neuronowa, jest bardzo lekka i szybka. Działa w czasie rzeczywistym na kartach graficznych, co sprawia, że idealnie nadaje się do dronów czy autonomicznych samochodów. To kompletna zmiana paradygmatu – od inżynierii cech do uczenia cech (feature learning).

---

## 10. SuperPoint: uczenie self-supervised

Przejdźmy teraz do tego, co czyni SuperPoint tak przełomowym – czyli sposobu, w jaki został nauczony.
Wszyscy wiemy, że sieci neuronowe potrzebują danych. Ale skąd wziąć miliony zdjęć z idealnie zaznaczonymi punktami kluczowymi? Czy ktoś siedział i ręcznie klikał w każdy róg okna na tysiącach zdjęć? To byłoby niemożliwe i bardzo nieprecyzyjne.

Twórcy SuperPointa zastosowali sprytne podejście zwane "Self-Supervised Learning", które odbywa się w dwóch etapach. Spójrzcie na schemat.

Pierwszy krok [wskazanie na kartę 1] to "MagicPoint". Stworzono prostą sieć i nauczono ją na danych syntetycznych – zwykłych trójkątach, kwadratach i liniach generowanych komputerowo. Tam komputer zna idealną pozycję każdego rogu co do piksela. To daje solidną bazę, ale taka sieć gubi się na skomplikowanych, prawdziwych zdjęciach.

Tutaj wchodzi magia etapu drugiego. Używamy techniki zwanej "Homographic Adaptation".
Bierzemy jedno surowe zdjęcie ze świata rzeczywistego i [wskazanie na kartę 2] deformujemy je na wiele sposobów – obracamy, ściskamy, zmieniamy perspektywę (czyli nakładamy losowe homografie).

Następnie [wskazanie na kartę 3] przepuszczamy te wszystkie wersje przez nasz prosty detektor i sumujemy wyniki. Jeśli punkt jest "prawdziwym" rogiem, powinien zostać wykryty na większości deformacji. To pozwala odsiać szum i stworzyć tak zwane "Pseudo-Etykiety" (Pseudo-Ground Truth).

Na samym końcu [wskazanie na kartę 4] trenujemy właściwą sieć SuperPoint na tych prawdziwych zdjęciach, każąc jej naśladować te wygenerowane etykiety. W ten sposób sieć "uczy się sama", bez ręcznej ingerencji człowieka, i potrafi działać na dowolnych obrazach.

---

## 11. Klasyczne dopasowanie: NN + RANSAC

Przejdźmy teraz do klasycznego sposobu łączenia tych punktów, który był standardem przez ostatnie 20 lat. Mamy zbiór punktów na obrazie A i zbiór na obrazie B. Jak je sparować?

Pierwszy krok to **Nearest Neighbor (Najbliższy Sąsiad)**. Dla każdego punktu z pierwszego obrazka szukamy w bazie drugiego obrazka takiego, który ma najbardziej podobny deskryptor matematyczny. To proste, ale... często zawodne. Wyobraźcie sobie zdjęcie drzewa – jeden liść wygląda prawie tak samo jak inny.

Dlatego stosujemy filtr, tzw. **Lowe's Ratio Test** (Test ilorazu). Jeśli najlepsze dopasowanie jest prawie tak samo dobre jak drugie najlepsze (np. 90% podobieństwa vs 89%), to znaczy, że system "zgaduje". Wtedy odrzucamy taki punkt całkowicie. Interesują nas tylko pewne, jednoznaczne dopasowania.

Mimo to, nadal zostają błędy – tzw. **Outliery** (na schemacie czerwone linie). Na przykład system połączył okno z jednego budynku z podobnym oknem drugiego budynku w tle.

Tutaj wchodzi **RANSAC** (Random Sample Consensus). To algorytm, który działa trochę jak demokracja. Losuje małą grupę dopasowań, buduje na ich podstawie model geometryczny (np. "jak przesunąć obraz A, żeby pasował do B") i sprawdza, czy reszta punktów "głosuje" na ten model. Jeśli większość punktów pasuje do modelu, uznajemy je za **Inliery** (zielone linie), a resztę wyrzucamy jako błędy.

---

## 12. SuperGlue: Sieciowy Matcher

Teraz przechodzimy do prawdziwej rewolucji ostatnich lat – SuperGlue. O ile SuperPoint był "lepszym SIFTem" (czyli lepszymi oczami), o tyle SuperGlue to zupełnie nowy "mózg" do łączenia punktów.

Do tej pory używaliśmy metody Najbliższego Sąsiada (NN). To działało tak: biorę punkt z obrazka A i szukam najbardziej podobnego na obrazku B. To podejście jest bardzo "krótkowzroczne" – patrzy tylko na wygląd jednego punktu, ignorując resztę sceny.

SuperGlue (opracowane m.in. przez Paula-Edouarda Sarlina z MagicLeap) zmienia zasady gry. To sieć neuronowa typu GNN (Graph Neural Network), która wykonuje dopasowanie w sposób globalny.

[Wskazanie na diagram po prawej] Zobaczcie na ten schemat. SuperGlue bierze punkty z obu obrazów i przepuszcza je przez warstwy Attention. Co to znaczy? Że punkty "rozmawiają" ze sobą. Punkt mówi do sąsiada: "Hej, ja jestem rogiem okna, a ty jesteś klamką, więc musimy być blisko siebie". Dzięki temu sieć rozumie strukturę obiektu.

Kluczową innowacją jest to, że SuperGlue rozwiązuje problem dopasowania jako problem optymalizacyjny (Optimal Transport). W jednym kroku decyduje, które punkty do siebie pasują, A TAKŻE które punkty NIE MAJĄ pary (bo np. zniknęły z kadru). Te niepasujące punkty trafiają do "kosza" (sink). Dzięki temu wynik jest od razu przefiltrowany i znacznie czystszy niż w klasycznych metodach, często eliminując potrzebę stosowania RANSACa na wczesnym etapie.

---

## 13. SuperGlue: idea działania

Przejdźmy teraz do serca SuperGlue – czyli jak on to właściwie robi, że "rozumie" scenę. Cały sekret tkwi w mechanizmie zwanym "Attention" (uwaga), który SuperGlue pożyczył z modeli językowych takich jak GPT.

Proces przebiega w czterech głównych krokach, które widzicie na górze slajdu.
Po pierwsze, **Enkoder**. SuperGlue bierze punkty kluczowe i ich deskryptory, ale – co ważne – dodaje do nich informację o ich położeniu. Dzięki temu punkt "wie", gdzie się znajduje na obrazie.

Następnie dzieje się magia, którą widać na dolnym schemacie (pomarańczowe strzałki). To **Self-Attention**. Punkty na tym samym obrazie "rozmawiają" ze sobą. Punkt w rogu okna "dowiaduje się", że obok jest framuga i szyba. Dzięki temu przestaje być tylko zlepkiem pikseli, a staje się częścią większej struktury – zyskuje kontekst.

Gdy punkty zrozumieją już swoje otoczenie, następuje **Cross-Attention** (niebieskie strzałki). Punkty z obrazu A "pytają" punkty z obrazu B: "Hej, czy wyglądasz tak jak ja i czy masz podobnych sąsiadów?". To nie jest proste porównanie 1 do 1, to raczej rozmowa dwóch grup punktów.

Na samym końcu mamy **Matching**. Sieć tworzy macierz prawdopodobieństwa i rozwiązuje problem przydziału (Optimal Transport). Co ciekawe, SuperGlue ma specjalny "kosz na śmieci" (dustbin), do którego wrzuca punkty, które nie mają pary – na przykład te, które zniknęły za krawędzią kadru. Dzięki temu unika wymuszania błędnych dopasowań.

---

## 14. LightGlue: Szybszy następca

Przejdźmy teraz do najnowszej gwiazdy w tym zestawieniu, czyli LightGlue. Jak sama nazwa wskazuje, jest to "lżejszy" następca omawianego przed chwilą SuperGlue, zaprezentowany na konferencji ICCV w 2023 roku.

Co czyni go tak wyjątkowym? [Wskazanie na pierwszy punkt] To przede wszystkim adaptacyjna głębokość. Wyobraźcie sobie, że SuperGlue to bardzo pilny uczeń, który zawsze czyta podręcznik od deski do deski, niezależnie od pytania. LightGlue jest sprytniejszy – jeśli zadanie jest proste (np. obrazy są bardzo podobne), odpowiada od razu po pierwszym rozdziale i nie marnuje czasu na dalsze czytanie. Jeśli zadanie jest trudne, wtedy angażuje pełną moc obliczeniową.

[Wskazanie na drugi punkt] Dzięki temu mechanizmowi "wczesnego wyjścia" (early exit), LightGlue jest znacznie szybszy i zużywa mniej pamięci. To kluczowe, jeśli chcemy uruchomić taki algorytm np. na dronie albo w okularach AR, gdzie bateria i procesor są ograniczone.

Co ciekawe, mimo bycia "lżejszym", LightGlue często osiąga lepsze wyniki niż jego poprzednik. Jest też łatwiejszy w trenowaniu, co sprawia, że badacze i inżynierowie chętniej po niego sięgają w nowych projektach. To obecnie State-of-the-Art w kategorii wydajnych matcherów.

---

## 15. LightGlue vs SuperGlue

Przejdźmy teraz do bezpośredniego starcia dwóch nowoczesnych gigantów: SuperGlue i jego następcy, LightGlue. Dlaczego w ogóle powstało coś nowego, skoro SuperGlue było tak dobre? Odpowiedź brzmi: wydajność i elastyczność.

Spójrzcie na lewą stronę slajdu. SuperGlue [wskazanie na szary boks] działa trochę "sztywno". Niezależnie od tego, czy dajemy mu dwa prawie identyczne zdjęcia, czy bardzo trudną parę, algorytm zawsze wykonuje pełną procedurę, przechodząc przez wszystkie warstwy swojej sieci neuronowej. To jak czytanie całej książki od deski do deski, żeby znaleźć odpowiedź na proste pytanie w pierwszym rozdziale.

LightGlue [wskazanie na pomarańczowy boks] wprowadza rewolucyjną zmianę: adaptacyjność. Ten algorytm potrafi "ocenić", czy zadanie jest trudne. Jeśli po kilku pierwszych warstwach sieci jest już "pewny" dopasowań, przerywa pracę (tzw. early stopping). Dzięki temu oszczędza mnóstwo czasu i mocy obliczeniowej.

Na wykresie po prawej widzicie tę różnicę. Oś pozioma to czas – im bardziej w lewo, tym szybciej. Oś pionowa to jakość. Zobaczcie, gdzie jest LightGlue (trójkąt) w porównaniu do SuperGlue (kwadrat). Jest znacznie szybszy (bardziej w lewo), a przy tym utrzymuje, a często nawet przewyższa jakość dopasowania (wyżej na osi Y).

To sprawia, że LightGlue jest idealny do urządzeń mobilnych, dronów czy okularów AR, gdzie każda milisekunda baterii i czasu procesora jest na wagę złota. To obecnie standard "State-of-the-Art" w lekkim dopasowywaniu cech.

---

## 16. Porównanie Technologii

Podsumujmy teraz wszystkie technologie, o których mówiliśmy, na jednym slajdzie. To zestawienie pomoże wam zrozumieć, kiedy czego używać.

Na górze mamy **SIFT** – klasyka gatunku. Jest to algorytm "wszystko w jednym" (detektor i deskryptor). Jego wielką zaletą jest to, że nie potrzebuje potężnych kart graficznych (GPU), działa na zwykłym procesorze. Jest bardzo stabilny, ale bywa wolny i gubi się przy drastycznych zmianach oświetlenia.

Poniżej mamy **SuperPoint**. To nowoczesny odpowiednik SIFT-a oparty na sieciach neuronowych. Jest niesamowicie szybki (na GPU) i bardzo powtarzalny – czyli częściej znajduje te same punkty na różnych zdjęciach.

Dalej przechodzimy do matcherów, czyli algorytmów, które łączą kropki. **SuperGlue** to potężne narzędzie, które "myśli" o całej scenie, a nie tylko o pojedynczych punktach. Daje fantastyczne wyniki, ale jest "ciężkie" – zużywa dużo zasobów.

I na końcu **LightGlue** – nasz nowy faworyt. Robi to samo co SuperGlue, ale sprytniej. Dzięki mechanizmom uwagi (attention) i adaptacyjnej głębokości jest lżejszy i szybszy, zachowując przy tym wysoką jakość.

W praktyce często łączy się te metody w pary: na przykład SuperPoint wykrywa punkty, a LightGlue je łączy. To obecnie jeden z najpotężniejszych zestawów w wizji komputerowej.

---

## 17. Kombinacje w praktyce

Spójrzmy na to, jak te klocki składa się w całość w prawdziwym świecie. W inżynierii rzadko używamy jednego algorytmu w izolacji – budujemy całe "pipeline'y", czyli rurociągi przetwarzania danych. Oto trzy najpopularniejsze zestawy, z którymi możecie się spotkać.

Po lewej [wskazanie na szarą kolumnę] mamy "Klasyka". To zestaw, na którym wychowało się całe pokolenie inżynierów. SIFT znajduje punkty, potem prosty algorytm Najbliższego Sąsiada (NN) je łączy, a na końcu RANSAC wyrzuca śmieci. To solidne rozwiązanie, działa na każdym procesorze, ale bywa wolne i zawodne w trudnych warunkach.

W środku [wskazanie na niebieską kolumnę] mamy "Ciężką Artylerię". SuperPoint jako oczy i SuperGlue jako mózg. SuperGlue jest tak inteligentny, że w zasadzie zastępuje te wszystkie skomplikowane filtry i RANSAC-a z klasycznego podejścia. Jeśli macie potężny komputer i zależy wam na maksymalnej precyzji – np. przy tworzeniu map 3D miast – to jest wasz wybór.

Po prawej [wskazanie na pomarańczową kolumnę] mamy "Nowoczesną Szybkość". To zestaw SuperPoint + LightGlue. Dzięki temu, że LightGlue potrafi "wyjść wcześniej", gdy zadanie jest łatwe, ten zestaw jest idealny do dronów czy okularów rozszerzonej rzeczywistości. Daje jakość zbliżoną do środkowej kolumny, ale działa ułamek sekundy szybciej, co w systemach czasu rzeczywistego jest kluczowe.

Wybór zależy więc od waszego "budżetu" obliczeniowego. Masz tylko CPU? Bierz SIFT. Masz GPU i dużo czasu? Bierz SuperGlue. Masz GPU i musisz działać szybko? Bierz LightGlue.

---

## 18. Zastosowania i kierunki rozwoju

Dobrnęliśmy do końca naszej podróży przez algorytmy dopasowywania. Na ostatnim slajdzie chciałbym, żebyście zobaczyli szerszy obrazek – po co my się w ogóle tym zajmujemy? Gdzie te algorytmy "żyją" poza laboratoriami?

[Wskazanie na ikonę robota] Po pierwsze: Robotyka i SLAM, czyli Simultaneous Localization and Mapping. Odkurzacz autonomiczny czy dron musi wiedzieć, gdzie jest. Nie ma GPS-a wewnątrz budynku, więc patrzy na charakterystyczne punkty (narożniki mebli, wzory na dywanie) i dopasowuje je klatka po klatce, żeby zbudować mapę. Bez SIFT-a czy SuperPointa te roboty byłyby ślepe.

[Wskazanie na AR] Po drugie: Rzeczywistość Rozszerzona. Każdy z was widział filtry na Instagramie czy grał w Pokemon GO. Żeby wirtualny Pikachu stał stabilnie na trawie i nie "pływał", telefon musi w czasie rzeczywistym śledzić punkty kluczowe terenu. Tutaj szybkość LightGlue jest kluczowa.

[Wskazanie na kostki 3D] Po trzecie: Fotogrametria i SfM (Structure from Motion). Robicie serię zdjęć zabytku telefonem, a oprogramowanie skleja je w model 3D. To wymaga znalezienia tysięcy wspólnych punktów na setkach zdjęć.

Jaki jest trend na przyszłość? [Wskazanie na dolną strzałkę ewolucji] Zdecydowanie idziemy w stronę uczenia maszynowego. Odchodzimy od "ręcznych" reguł (jak w SIFT) na rzecz sieci, które same uczą się, co jest ważne na obrazie. Nowoczesne systemy są trenowane "end-to-end" – wrzucamy pary obrazów, a sieć wypluwa gotową pozę kamery, pomijając tradycyjne etapy. Ale pamiętajcie – fundamenty, o których mówiliśmy (homografia, gradienty), pozostają te same. Dziękuję za uwagę!

---
