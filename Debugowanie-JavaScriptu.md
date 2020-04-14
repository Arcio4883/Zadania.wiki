JavaScript to język używany w aplikacjach internetowych. Służy do wywoływania funkcji przeglądarki.
W przykładzie wyświetlimy alert i pokażemy funkcje debugger, która jest bardzo przydatna w codziennym debugowaniu. CSS został pominięty w tym przykładzie.

Kod HTML:
``` html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>JavaScript</title>
    <script defer src="program.js"></script>
</head>
<body>
    <div class="kontener">
        <h3>Wpisz swoje imie i wiek</h3>
        <input type="text" id="imie">
        <input type="number" id="wiek">
        <button onclick="whoAreYou()">Akcja!</button>
    </div>    
</body>
</html>

```

``` js

function whoAreYou() {
    imie = document.getElementById('imie').value;
    wiek = document.getElementById('wiek').value;
    text = 'Witaj - ' + imie + ' - ' + wiek + ' lat';
    alert(text);
}
```

Dodajmy do naszego kodu następujący kawałek:

``` js


function whoAreYou() {
    imie = document.getElementById('imie').value;
    wiek = document.getElementById('wiek').value;
    text = 'Witaj - ' + imie + ' - ' + wiek + ' lat';
    debugger;
    alert(text);
}
```
Po kliknięciu przycisku akcja dostajemy następujący ekran:
![](https://i.imgur.com/ZLSmdGB.png)

Możemy swobodnie poruszać się po zmiennych w zakresie funkcji oraz dostęp do this.
![](https://i.imgur.com/x7xK2XI.png)

W ten sposób w prosty sposób wiemy co dzieje się w naszym programie. Możemy zatrzymać się w dowolnym miejscu i przeanalizować nasz kod podczas wywoływania nowych akcji na stronie.
