W HTML, będziemy korzystać ze zwykłej konsoli jaką posiada każda przeglądarka. Jest to bardzo prosty proces. Możemy przejrzeć każdy blok jaki stworzyliśmy w języku html i zobaczyć jakie dajemy mu klasy oraz jakie parametry.
Przykładowy kod HTML i CSS:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Debugowanie HTML</title>
    <link rel="stylesheet" type="text/css" href="program.css">
</head>
<body>
    <h2 class="centruj">HTML = Łatwe debugowanie</h2>
    <div class="tresci">
        <div class="pudelko wnetrze">
            <div class="wnetrze1">
                <div class="wnetrze2"></div>
            </div>
        </div>
    </div>
</body>
</html>
```
``` css
* {
    box-sizing: border-box;
}

.centruj {
    text-align: center;
}

body {
    margin: 0;
}

.pudelko {
    height: 250px;
    width: 250px;
}

.wnetrze {
    border: 10px black solid;
}

.wnetrze1 {
    border: 10px red solid;
    height: 100%;
}

.wnetrze2 {
    border: 10px purple solid;
    height: 100%;
}

.tresci {
    display: flex;
    justify-content: center;
}

```
By widzieć na bierząco co robimy wystarczy odpalić Inspector w przeglądarce i podglądać co potrzebujemy.
![](https://i.imgur.com/0c8qmkD.png)