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