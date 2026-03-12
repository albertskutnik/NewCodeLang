Moje wymagania:

typowanie statyczne/słabe/domyślnie mutowalne/przekazywanie przez referencję



## Typowanie

### Dynamiczne
Zmienna jest określonego typu, ale typ zmiennej może się zmieniać w czasie.

### Statyczne
Typ zmiennej jest określany podczas tworzenia tej zmiennej i jest niezmienny przez cały czas jej życia.

### Silne
Typy zmiennych są ściśle określone i użycie zmiennej w kontekście innego typu wymaga skonwertowania jej (zazwyczaj jawnie) do innego typu. Operacje są zdefiniowane dla konkretnych zestawów typów, np. niemożliwe jest dodanie do siebie stringa i liczby, jeśli język jawnie nie dopuszcza takiej możliwości.
### Słabe

Zmienne mogą być traktowane tak, jakby były zmiennymi innego typu, np. `1 + „2” = 3`. Może być tak, że istnieją elementy składni języka, które wymuszają użycie typu, jak gdyby był innym typem (np. `a = +”2”` → `a = 2`). W praktyce oznacza to, że np. łączenie stringów może być wykonane na zmiennych, które nie są stringami - zostaną one z automatu na takowe skonwertowane, np.

```
str a := 1             @ automatyczna konwersja z liczby na stringa
int x := "123"         @ automatyczna konwersja ze stringa na liczbę
str b := "z" % 2 % "c" @ konkatenacja (%) wymusi potraktowanie '2' jako ciąg znaków
```
## Mutowalność

### Domyślnie mutowalne
Zmiennym można przypisywać wartości wielokrotnie. Jeżeli chcemy zabronić modyfikacji wartości, to zmienną trzeba oznaczyć jako stałą, np.

```
zmienna: int = 5        # inicjalizacja
zmienna = 6             # przypisanie

stala: const int = 7    # inicjalizacja stałej
```

### Domyślnie stałe
Zmienne są domyślnie stałymi - wartość można im przypisać wyłącznie raz (np. podczas inicjalizacji). Jeżeli chcemy móc wartości przypisywać wielokrotnie, zmienną trzeba oznaczyć jako mutowalną, np.

```
int stala = 7
mut int zmienna = 5

zmienna = 6
```

## Parsowanie liczb
Format liczb obowiązkowo dopuszcza znaki separatora, tak jak jest to możliwe np. w Pythonie czy C++, np. 1'000'000 -> 1M, 1 0 001 0 -> 100010, 12,34,5678 -> 12345678. Szczegóły do własnej decyzji.

## Kolekcje

Wbudowaną w język konstrukcją jest kolekcja jako typ danych, tzn. mogę stworzyć sobie zmienną, która przechowuje kolekcję liczb, ciągów znaków, itd. W przypadku statycznego typowania kolekcja jest homogeniczna, w przypadku dynamicznego typowania zostawiam decyzję do rozważenia.
Rodzaj kolekcji (uporządkowana/nieuporządkowana, z powtórzeniami/bez powtórzeń, itd.) zostawiam do wyboru.

Do obsługi kolekcji należy zdefiniować dodawanie elementu do kolekcji i ekstrakcję elementu z kolekcji i dodatkowo przynajmniej sześć operatorów. 
Poniżej zamieszczam listę propozycji operatorów, natomiast można wykorzystać własne. Proszę też "nie przyzwyczajać się" do mojej notacji.

     - suma kolekcji (np. konkatenacja list)
     - różnica kolekcji (np. usuwanie elementu ze zbioru, usuwanie podkolekcji z kolekcji)
     - przecięcie kolekcji
     - odwrócenie kolekcji
     - filtrowanie kolekcji względem predykatu
     - mapowanie elementów kolekcji względem funkcji
     - spłaszczenie kolekcji
     - mapowanie i spłaszczenie kolekcji
     - moc kolekcji
     - redukcja/agregacja kolekcji (coś jak std::aggregate w C++), względem funkcji domyślnej lub podanej
     - zawieranie elementu w kolekcji
     - grupowanie elementów w kolekcji
     - podział zbioru na podzbiory względem funkcji lub wartości
     

### Przykład 1:
 wyrażenie: users ? isActive -> name
 znaczenie: przefiltruj kolekcję użytkowników pod kątem tego, czy są aktywni a potem wybierz ich imiona
    
### Przykład 2:
 wyrażenie: orders ? (price > 100) -> customer % country -> count
 znaczenie: weź drogie zamówienia, wyciągnij z nich klienta, pogrupuj klientów po kraju i zlicz, ile masz grup
 
Należy zwrócić uwagę na następujące aspekty:
* Kolekcja to nie jest pojedynczy typ - kolekcja intów to co innego niż kolekcja kolekcji stringów.
* W zależności od typowania języka kolekcje mogą się zachowywać nieco inaczej i należy uwzględnić przydzielony charakter zachowania języka (np. przekazywanie przez referencję) przy definiowaniu sposobu zachowania kolekcji.
* Kolekcje można tworzyć "w locie", nie tylko przypisywać do zmiennych.
* Operatory to nie mają być funkcje operujące na kolekcjach ani "metody" kolekcji.



