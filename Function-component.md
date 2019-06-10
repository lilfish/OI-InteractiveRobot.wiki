# Function component

Het function component is [hier te vinden](https://git.fhict.nl/I338662/oi_robot_interaction/blob/master/Code/ThreeJS/function_component.js).

De functie component dient voor functies om de video te veranderen en de positie te manipuleren.. Hierin staan op het moment 4 functies.

* ChangeToVid - om een video te veranderen
* ChangeVidWithTransition - om een video met een transitie te veranderen
* doesFileExist - om te kijken of een video bestaat voordat hij verandert
* Changeoffset - om het gezicht te animeren.

## ChangeToVid

Om een video gauw te veranderen kun je de functie ``ChangeToVid(vid)`` aanroepen. Hierbij is de parameter ``vid`` de video waar je naartoe wilt. De functie ziet er als volgt uit:

```javascript
// change video functie
function changeToVid(vid) {
  console.log("changetovid: ", vid);
  video.src = vid;
  video.load();
  video.play();
}
```

## ChangeVidWithTransition 

Als je een video wilt veranderen met een transitie video kun je deze functie aanroepen. Hierbij moet je twee parameters meegeven. Dit zijn de transitie video en de video waar je naartoe wilt veranderen. De functie ziet er als volgt uit:

```javascript
// change video met een transitie video functie
function ChangeVidWithTransition(transitionVid, lastVid) {
  return new Promise((resolve, reject) => {

    if (doesFileExist(transitionVid) == false){
      reject('tansition video does not exist');
    }
    if (doesFileExist(lastVid) == false){
      reject('last video does not exist');
    }
    video.src = transitionVid;
    video.load();
    video.play();
  
    var contains_video = transitionVid.split(/[\s/]+/);
    video.onloadeddata = function () {
      if (video.src.includes(contains_video[contains_video.length - 1])) {
        setTimeout(() => {
          video.src = lastVid;
          video.load();
          video.play();
          resolve('video transition done');
          console.log("LOL?");
        }, video.duration * 1000);
      }
    }
  })
}
```

## doesFileExist

Op het moment dat je de ChangeVidWithTransition functie aanroept, word er eerst gekeken of de twee parameters die je meegeeft als videos ook echt bestaan. Deze functie returnt een true op het moment dat de video bestaat en een false op het moment dat de video niet bestaat. De functie ziet er als volgt uit:

```javascript
function doesFileExist(urlToFile) {
  var xhr = new XMLHttpRequest();
  xhr.open('HEAD', urlToFile, false);
  xhr.send();

  if (xhr.status == "404") {
      return false;
  } else {
      return true;
  }
}
```

## changeOffset

De changeOffset functie verwacht twee parameters, een x en een y positie. Hierna gebruikt hij de tween library om de video positie met een ``Easing.Quadratic.InOut`` transitie te veranderen. De functie ziet er als volgt uit:

```javascript
// verander de positie van de video met een smooth animatie
function changeOffset(x, y) {
  var offset = { x : smiley.offset.x, y: smiley.offset.y };
  var target = { x : x, y: y };  
  var tween = new TWEEN.Tween(offset)
  .to({ x: target.x, y: target.y }, 500) 
  .easing(TWEEN.Easing.Quadratic.InOut) 
  .onUpdate(function() { 
      smiley.offset.x = offset.x;
      smiley.offset.y = offset.y;
  })
  .start();
}
```