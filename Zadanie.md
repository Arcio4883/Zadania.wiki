Najprostszym i najbardziej prymitywnym sposobem na debugowanie kodu jest poprzez korzystanie z funkcji wypisania. W języku c++ będzie to funkcja std::cout znajdująca się w bibliotece iostream. Jest to przydatny sposób gdy nasz kod nie jest na tyle złożony i debugujemy konkretną wartość. Weźmy kod obliczający silnie z liczby. Kod będziemy debugować dla liczby 20.

``` cpp

#include <iostream>
#include <string>

using namespace std;

int silnia(int liczba) {
    if (liczba <= 1) {
        return 1;
    }
    return liczba * silnia(liczba - 1);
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