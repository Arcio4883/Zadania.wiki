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