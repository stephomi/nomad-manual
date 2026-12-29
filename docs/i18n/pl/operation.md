# ![](/icons/operation.webp) Operacja {#operation}

To menu stosuje operację do całej powierzchni zaznaczonych obiektów naraz: wygładzanie, łagodzenie, polerowanie, napełnianie, korektę kolorów, rozmycie lub wyostrzenie malowania i maski.

![](/images/operation_overview.webp)

## Przegląd {#overview}

Pędzel działa tam, gdzie prowadzisz pociągnięcie, a operacja działa jednocześnie na każdy wierzchołek zaznaczonych obiektów. Tytuł pokazuje nazwę obiektu albo liczbę obiektów, gdy zaznaczonych jest kilka.

Każda operacja to suwak: przeciągnij go w prawo, aby zastosować więcej, w lewo, aby zastosować mniej (albo operację przeciwną, w przypadku suwaków ze strzałką po obu stronach). Po puszczeniu suwak wraca do zera, a każde przeciągnięcie to jeden krok w [Historii](history.md), więc możesz stosować operację kilka razy, w małych dawkach.

::: tip
Operacje to szybki sposób na wyczyszczenie całej siatki po przebudowie wokselowej lub operacji logicznej: odrobina `Złagodź` wyrównuje trójkąty, odrobina `Gładkie` usuwa szum, i nie musisz szukać każdego miejsca pędzlem.
:::

## Filtry {#filters}

Przyciski u góry ograniczają obszar działania operacji:

* `Maska` - Zamaskowane obszary pozostają nietknięte.
* `Ukryj` - Ukryte obszary pozostają nietknięte.
* `Przesunięcie` - (Gdy zaznaczona jest [warstwa](layers.md)) Zmieniają się tylko obszary, w których aktywna warstwa zawiera rzeźbienie, więc możesz wygładzić lub napełnić zawartość warstwy bez naruszania reszty.

## Wygładzanie {#smoothing}

Przyciski u góry zmieniają działanie suwaków pod nimi:

* `Zachowaj granicę` - Wierzchołki na granicy siatki (krawędzi otworu) pozostają nieruchome.
* `Ostra granica` - Granice między [grupami powierzchni](tools.md#facegroup) przesuwają się tylko wzdłuż siebie, więc każda grupa zachowuje swój kontur.
* `Równomierne` - Skaluje wygładzanie według lokalnego rozmiaru wielokątów, więc rzadkie obszary nie wygładzają się szybciej niż gęste. Używaj, gdy gęstość wielokątów jest bardzo zróżnicowana.
* `Zachowaj narożniki` - Gdy włączona jest `Ostra granica`, granice pozostają nieruchome tam, gdzie skręcają bardziej niż o ten kąt, więc narożniki zostają ostre, a boki się wygładzają. Włączasz to jego polem wyboru.

Następnie przeciągnij suwak:

* `Gładkie` - Wygładza powierzchnię. Przeciągnij w lewo, aby zamiast tego użyć `Wyostrzenie`.
* `Zachowaj objętość` - Wygładza bez kurczenia powierzchni. Przeciągnij w lewo, aby zamiast tego użyć `Wyostrzenie`.
* `Złagodź` - Wyrównuje wielokąty, zachowując kształt.

## Poleruj {#polish}

Spłaszcza powierzchnię w czyste fasety, jak narzędzie [Poleruj](tools.md#polish). `Kąt` określa, które ścianki spłaszczają się razem: ścianki zagięte o mniej niż ten kąt tworzą jedną fasetę. Mniejszy kąt zachowuje więcej zagięć i mniejsze fasety.

## Napełnij {#inflate}

* `Napełnij` - Wypycha powierzchnię na zewnątrz wzdłuż jej normalnych albo do środka, gdy przeciągasz w lewo.
* `Balon` - Napełnia w bardziej zaokrąglony, miękki sposób, jakbyś wdmuchiwał powietrze do obiektu. Przeciągnij w lewo, aby obiekt skurczyć: cienkie części, takie jak ręce, kurczą się wolniej niż duże bryły, więc przetrwają dłużej. Wymaga włączonej opcji `Normalna (Złagodź)`.
* `Normalna (Złagodź)` - Wygładza kierunek, w którym porusza się powierzchnia, więc drobne detale nie rozbiegają się na wszystkie strony. Zwiększ wartość, aby uzyskać bardziej równomierny wynik, albo wyłącz tę opcję jej polem wyboru.

## Korekta kolorów {#color-adjustments}

Wybierz kanał do korekty: `Kolor`, `Chropowatość`, `Metaliczność`, `Krycie`, `Gęstość` (malowanie gęstości dla [Quad Remesher](tools.md#quad-remesher), jeśli obiekt je ma) lub `Maska`, a następnie:

* `Ekspozycja` - Rozjaśnia lub przyciemnia wartości.
* `Nasycenie` - (Tylko `Kolor`) Kolory bardziej lub mniej żywe.
* `Kontrast` - Oddala wartości od siebie albo je do siebie zbliża.
* `Odcień` - Przesuwa kolory po kole barw.

## Rozmycie {#blur}

Rozmywa wybrane kanały na całej powierzchni: włącz `Kolor`, `Chropowatość`, `Metaliczność`, `Krycie`, `Gęstość` lub `Maska`, a potem przeciągnij `Rozmycie`. Przeciągnij w lewo, aby zamiast tego użyć `Wyostrzenie`.

W przypadku maski działa to tak samo jak suwak `Rozmycie` narzędzia [Maska](tools.md#mask). Tutaj możesz jednak rozmywać także kanały malowania.
