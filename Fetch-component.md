# Fetch component

Het fetch component is [hier te vinden](https://git.fhict.nl/I338662/oi_robot_interaction/blob/master/Code/ThreeJS/fetch_component.js).

De fetch component dient er voor om data van het gezichts herkenning wat word gedaan in python, op te halen en te verwerken naar nieuwe gezicht posities en emoties.

De component heeft 3 functies:
* fetchData
* changeMood
* look

## fetchData

De fetch data functie haalt heletijd data van localhost:5000 op. Het python gedeelte is uitegrust met Flask. Dit is een kleine http server die op poort 5000 alle json geeft die nodig is voor de andere twee functies. De fetch data functie word elke seconden opnieuw aangeroepen. De functie ziet er als volgt uit:

```javascript
// using the Fetch API
function fetchData(){
fetch('http://localhost:5000/', {
        mode: 'cors' // 'cors' by default
    })
    .then(function (response) {
        console.log(response.status); // returns 200
        return response.json();
    })
    .then(function (myJson) {
        console.log(myJson);
        if (myJson.posx && myJson.posy)
            look(myJson.posx, myJson.posy);
        if (myJson.emotion)
            changeMood(myJson.emotion);
    })
    .catch(function (error) {
        console.error(error);
        console.log('something went very very wrong');
    });
}

setInterval(() => {
    fetchData();
}, 1000);
```

## changeMood

De changeMood functie is op dit moment nog niet volledig af en moet nog worden gedocumenteerd. Deze functie word aangeroepen op het moment dat de json word opgehaald en daarin een emotie staat die moet worden aangeroepen.

## look

De look functie gebruikt twee parameters, x en y. Met deze functie word de positie van het gezicht berekent naar procenten en daarna naar het juiste beeldscherm formaat. Met behulp van deze functie maakt het niet uit hoe groot de projector projecteerd. De javascript haald dit op en zet de procenten om naar de juiste x en y posities voor dat scherm grootte.

Op het einde word de ``changeOffset`` functie aangeroepen. Dit is een functie die in [fetch component](https://git.fhict.nl/I338662/oi_robot_interaction/wikis/Function-component) gedcoumenteerd staat.

De code voor deze functie ziet er als volgt uit:

```javascript

function look(posx, posy) {
    var max_x = localStorage.getItem("max_offset_x");
    var max_y = localStorage.getItem("max_offset_y");
    var x_cordinate = posx;
    var y_cordinate = posy;

    var new_x_offset
    var new_y_offset

    var my_windowHeight = 720;
    var my_windowWidth = 1080;

    // var my_windowHeight = screen.height;
    // var my_windowWidth = screen.width;

    if (x_cordinate > my_windowWidth / 2) {
        x_cordinate = x_cordinate - my_windowWidth / 2;
        var procent = 100 / (my_windowWidth / 2) * x_cordinate;
        new_x_offset = (max_x / 100 * procent) * -1;
    } else if (x_cordinate < my_windowWidth / 2) {
        var procent = 100 - (100 / (my_windowWidth / 2) * x_cordinate);
        new_x_offset = max_x / 100 * procent;
    } else {
        new_x_offset = 0;
    }

    if (y_cordinate > my_windowHeight / 2) {
        y_cordinate = y_cordinate - my_windowHeight / 2;
        var procent = 100 / (my_windowHeight / 2) * y_cordinate;
        new_y_offset = max_y / 100 * procent;
    } else if (y_cordinate < my_windowHeight / 2) {
        var procent = 100 - (100 / (my_windowHeight / 2) * y_cordinate);
        new_y_offset = (max_y / 100 * procent) * -1
    } else {
        new_y_offset = 0;
    }
    changeOffset(new_x_offset, new_y_offset);
}
```