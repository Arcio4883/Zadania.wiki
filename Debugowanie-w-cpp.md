Najprostszym i najbardziej prymitywnym sposobem na debugowanie kodu jest poprzez korzystanie z funkcji wypisania. W języku c++ będzie to funkcja std::cout znajdująca się w bibliotece iostream. Jest to przydatny sposób gdy nasz kod nie jest na tyle złożony i debugujemy konkretną wartość. Weźmy kod obliczający silnie z liczby. Kod będziemy debugować dla liczby 20.

``` cpp

#include <iostream>

using namespace std;

int silnia(int liczba) {
    int wynik = 1;
    for (int i=1; i<=liczba; i++) {
        wynik *= i;
    }
    return wynik;
}

int main() {
    int liczba;
    cin>>liczba;
    cout<<silnia(liczba);
}

```

Widzimy, że przy wejściu 20 nasz program wyrzuca:
`
-2102132736
`
Zaobserwujmy wartości zmiennej wynik:
``` cpp
#include <iostream>

using namespace std;

int silnia(int liczba) {
    int wynik = 1;
    for (int i=1; i<=liczba; i++) {
        wynik *= i;
        cout<<"Iteracja nr. " << i << " Wynik - ";
        cout<<wynik<<endl;
    }
    return wynik;
}

int main() {
    int liczba;
    cin>>liczba;
    cout<<silnia(liczba);
}
```
Wynik programu to:

```
Iteracja nr. 1 Wynik - 1
Iteracja nr. 2 Wynik - 2
Iteracja nr. 3 Wynik - 6
Iteracja nr. 4 Wynik - 24
Iteracja nr. 5 Wynik - 120
Iteracja nr. 6 Wynik - 720
Iteracja nr. 7 Wynik - 5040
Iteracja nr. 8 Wynik - 40320
Iteracja nr. 9 Wynik - 362880
Iteracja nr. 10 Wynik - 3628800
Iteracja nr. 11 Wynik - 39916800
Iteracja nr. 12 Wynik - 479001600
Iteracja nr. 13 Wynik - 1932053504
Iteracja nr. 14 Wynik - 1278945280
Iteracja nr. 15 Wynik - 2004310016
Iteracja nr. 16 Wynik - 2004189184
Iteracja nr. 17 Wynik - -288522240
Iteracja nr. 18 Wynik - -898433024
Iteracja nr. 19 Wynik - 109641728
Iteracja nr. 20 Wynik - -2102132736
-2102132736
```
Widzimy, że od pewnych wartości nasza zmienna się przekręca, naruszyliśmy limit inta, zatem prostym rozwiązaniem problemu może być ustawienie zmiennym odpowiedniego typu, żeby wytrzymał wejście dla 20. Z kolei dla coraz większego wejścia niestety będziemy mieli problemy dla typu danych nawet unsigned long long. Będziemy musieli zmienić sposób obliczania tej silni, ponieważ w odróżnieniu od pythona, c++ ma limity dla liczb.
``` cpp
#include <iostream>

using namespace std;

unsigned long long silnia(unsigned long long liczba) {
    unsigned long long wynik = 1;
    for (int i=1; i<=liczba; i++) {
        wynik *= i;
        cout<<"Iteracja nr. " << i << " Wynik - ";
        cout<<wynik<<endl;
    }
    return wynik;
}

int main() {
    int liczba;
    cin>>liczba;
    cout<<silnia(liczba);
}
```
Po korekcie kodu wynik programu dla wejścia 20 wygląda tak:
```
Iteracja nr. 1 Wynik - 1
Iteracja nr. 2 Wynik - 2
Iteracja nr. 3 Wynik - 6
Iteracja nr. 4 Wynik - 24
Iteracja nr. 5 Wynik - 120
Iteracja nr. 6 Wynik - 720
Iteracja nr. 7 Wynik - 5040
Iteracja nr. 8 Wynik - 40320
Iteracja nr. 9 Wynik - 362880
Iteracja nr. 10 Wynik - 3628800
Iteracja nr. 11 Wynik - 39916800
Iteracja nr. 12 Wynik - 479001600
Iteracja nr. 13 Wynik - 6227020800
Iteracja nr. 14 Wynik - 87178291200
Iteracja nr. 15 Wynik - 1307674368000
Iteracja nr. 16 Wynik - 20922789888000
Iteracja nr. 17 Wynik - 355687428096000
Iteracja nr. 18 Wynik - 6402373705728000
Iteracja nr. 19 Wynik - 121645100408832000
Iteracja nr. 20 Wynik - 2432902008176640000
2432902008176640000
```
