# zad-3
system bankowy
1. Klasy i Obiekty

Klient: Główny aktor w systemie.

Konto: Reprezentuje miejsce przechowywania środków.

2. Właściwości, Metody i Identyfikatory

Identyfikatory: Unikalne dane pozwalające odróżnić obiekty od siebie (np. idKlienta dla osoby, numerKonta dla konta).

Właściwości: Stan przypisany do obiektu (np. saldo, oprocentowanie).

Metody: Akcje wykonywane na obiektach (np. wplata(kwota), wyplata(kwota)).

3. Abstrakcja

Konto jest klasą abstrakcyjną (szablonem). Nie można utworzyć ogólnego "konta", klient zawsze otwiera konkretny rodzaj rachunku.

4. Dziedziczenie

Z klasy bazowej Konto dziedziczą wyspecjalizowane klasy pochodne, takie jak KontoOsobiste, KontoOszczednosciowe czy KontoFirmowe. Przejmują one podstawowe cechy (jak saldo), dodając własne (jak odsetki).

5. Polimorfizm

Ta sama metoda może działać inaczej w różnych klasach. Na przykład metoda wyplata w KoncieOszczednosciowym może dodatkowo pobierać prowizję, a w KoncieOsobistym nie.

6. Enkapsulacja (Hermetyzacja)

Właściwość saldo jest ukryta wewnątrz klasy, aby zapobiec jej niekontrolowanej zmianie. Pieniądze można modyfikować tylko przez metody wplata i wyplata, które sprawdzają warunki (np. czy na koncie jest wystarczająca ilość środków).

7. Relacje między klasami

Klasa Klient posiada właściwość przechowującą listę należących do niego kont (relacja "jeden do wielu").

8. Konstruktory

Specjalne metody uruchamiane w momencie tworzenia obiektu, służące do ustawiania wartości początkowych (np. w momencie utworzenia nowego konta, konstruktor ustawia jego saldo na 0).

9. Zasada Jednej Odpowiedzialności (SRP)

Klient zarządza wyłącznie swoimi danymi osobowymi i autoryzacją, natomiast Konto skupia się wyłącznie na operacjach finansowych.
