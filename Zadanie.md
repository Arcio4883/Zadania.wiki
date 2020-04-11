# Debugowanie w językach - Python, JavaScript, C++, HTML
W przykładach będę korzystał z lekkiego edytora, Visual Studio Code. Moim zdaniem jest to bardzo dobry wybór, sam edytor zawiera wtyczkę, która umożliwia debugowanie większości języków programowania.
 
# Python
Rozważmy następujący kod w pythonie.
```python
 
 
LISTA = []
 
def pobierz_z_bazy():
    if len(LISTA) == 0:
        return None
    return LISTA
 
def zaczynajace_na(wzor):
    """ Funkcja zwraca tylko napisy zaczynające się określonym wzorem """
    lista = pobierz_z_bazy()
    pomocnicza = []
    for napis in lista:
        if napis.startswith(wzor):
            pomocnicza.append(napis)
    return pomocnicza
 
def dodaj_do_bazy(napis):
    LISTA.append(napis)
    print('Dodano do listy!')
 
 
if __name__ == "__main__":
    ab_slowa = zaczynajace_na('ab')
    dodaj_do_bazy('abba')
    dodaj_do_bazy('baba')
    dodaj_do_bazy('amba')
    dodaj_do_bazy('batalion')
    ba_slowa = zaczynajace_na('ba')
 
```
Niestety gdy go odpalimy uzyskamy:
```
Traceback (most recent call last):
  File "/home/adamco/PythonBuilds/jezyki/program.py", line 24, in <module>
    ab_slowa = zaczynajace_na('ab')
  File "/home/adamco/PythonBuilds/jezyki/program.py", line 13, in zaczynajace_na
    for napis in lista:
TypeError: 'NoneType' object is not iterable
```
Wszystko wskazuje na to, że problem zaczyna się w w pierwszym wywołaniu funkcji zaczynajace_na. Wybieramy z lewego menu: ![](https://i.imgur.com/1aiWULw.png)
 
Ustawiamy zatem tak zwane breakpointy w poszczególnych operacjach tej funkcji.
Powinniśmy otrzymać coś takiego.
![](https://i.imgur.com/KpUfogP.png)
Następnie odpalamy Debug and Run. Procedure te będziemy powtarzać także w innych językach tutaj zaprezentowanych.
Otrzymujemy widok:
![](https://i.imgur.com/azAZpsC.png)
Po lewej stronie dostajemy listę zmiennych, ustawione breakpointy. Z kolei do góry możemy przewijać działanie naszego programu. Przewijamy aż do momentu wykrzaczenia się.
![](https://i.imgur.com/fGKbUMw.png)
Mamy to! W momencie fora, liste którą chcemy przejść jest Nonem. Wychodzi na to, że funkcja pobierz_z_bazy zwraca Nona bo nie ma elementów, zatem musimy się zabezpieczyć przed Nonem w funkcji zaczynajace_na. Bardzo łatwo rozwiązaliśmy problem naszego programu.
Poprawiamy kod:
``` python
 
LISTA = []
 
def pobierz_z_bazy():
    if len(LISTA) == 0:
        return None
    return LISTA
 
def zaczynajace_na(wzor):
    """ Funkcja zwraca tylko napisy zaczynające się określonym wzorem """
    lista = pobierz_z_bazy()
    if lista is None:
        return []
    pomocnicza = []
    for napis in lista:
        text = '  ' + napis
        if text.startswith(wzor):
            pomocnicza.append(napis)
    return pomocnicza
 
def dodaj_do_bazy(napis):
    LISTA.append(napis)
    print('Dodano do listy!')
 
 
if __name__ == "__main__":
    ab_slowa = zaczynajace_na('ab')
    dodaj_do_bazy('abba')
    dodaj_do_bazy('baba')
    dodaj_do_bazy('amba')
    dodaj_do_bazy('batalion')
    ab_slowa = zaczynajace_na('ab')
    ba_slowa = zaczynajace_na('ba')
    print(ab_slowa)
    print(ba_slowa)
     
```
 
Nasz program się już nie wykracza. Ale występuje kolejny problem. Wynik tego kodu to:
```
Dodano do listy!
Dodano do listy!
Dodano do listy!
Dodano do listy!
[]
[]
```
 
Nie otrzymujemy poprawnie naszych napisów, dostajemy puste listy. Znowu odpalamy debugger w funkcji zaczynajace_na i breakpointy.
![](https://i.imgur.com/CKpZTRG.png)
Widzimy, że w pewnym momencie zmienna text nie jest poprawna bo ma białe znaki na samym początku dlatego funkcja startswith nie działa mimo że wzór jest poprawny. Poprawiamy kod.
 
```
LISTA = []
 
def pobierz_z_bazy():
    if len(LISTA) == 0:
        return None
    return LISTA
 
def zaczynajace_na(wzor):
    """ Funkcja zwraca tylko napisy zaczynające się określonym wzorem """
    lista = pobierz_z_bazy()
    if lista is None:
        return []
    pomocnicza = []
    for napis in lista:
        text = '  ' + napis
        if text.strip().startswith(wzor):
            pomocnicza.append(napis)
    return pomocnicza
 
def dodaj_do_bazy(napis):
    LISTA.append(napis)
    print('Dodano do listy!')
 
 
if __name__ == "__main__":
    ab_slowa = zaczynajace_na('ab')
    dodaj_do_bazy('abba')
    dodaj_do_bazy('baba')
    dodaj_do_bazy('amba')
    dodaj_do_bazy('batalion')
    ab_slowa = zaczynajace_na('ab')
    ba_slowa = zaczynajace_na('ba')
    print(ab_slowa)
    print(ba_slowa)
   
```
Wynik jak widzimy jest już poprawny:
```
Dodano do listy!
Dodano do listy!
Dodano do listy!
Dodano do listy!
['abba']
['baba', 'batalion']
```
