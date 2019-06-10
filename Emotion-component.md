# Emotion component

Het Emotion component is [hier te vinden](https://git.fhict.nl/I338662/oi_robot_interaction/blob/master/Code/ThreeJS/emotion_component.js)

In de Emotioncomponent kun je de emotie animaties van het gezicht aanroepen.

De emoties zijn op het moment:
* to neutraal
* to happy

Daarnaast zijn er ook twee andere functies. Deze zijn:
* stay state
* getTransitionVid

## to neutral & to happy

De functie to neutraal zorgt er voor dat het gezichtje naar een neutrale staat word geanimeerd. Deze functie ziet er als volgt uit:

```javascript
function to_neutraal(){
    var to = 'videos/blinkingAni.mp4';
    getTransitionVid('neutraal').then((message) => {
        var trans_vid = message;
        ChangeVidWithTransition(trans_vid, to).then((message) => {
            stay_state();
        }).catch((error) => {
            console.log(error);
        })
    }).catch((error) =>{
        console.log(error);
    })
    
}
```

De to happy functie ziet er bijna het zelfde uit, alleen zijn de ``to`` url veranderd en de ``getTransitionVid`` veranderd naar happy.

## stay state

De stay state functie zorgt er voor dat de robot een bepaalde animatie kan aanhouden. Dit is eigenlijk altijd een blink animatie met een bepaalde emotie. Om te zorgen dat het blinken niet precies elke ander halve seconde gebeurt is er een random timer toegevoegd. Deze zorgt er voor dat het knipperen van de robot wat natuurlijker overkomt. 

Daarnaast word er ook gekeken of de video nog steeds loopt. Als de video vaker dan 13 keer niet is afgespeeld forceert de code om de video te herstarten.

De functie ziet er als volgt uit:

```javascript
var video_stopped = 0;
// functie om nutraal te blijven. Hij wacht hierbij ook tot de video af is gelopen zodat hij niet halverwege een knipper opeens stopt.
function stay_state(){
    
    var random_timer = (Math.floor(Math.random() * 1500) + 1)+(video.duration*1000); 
    video.play();

    if(video.currentTime >= 0 && !video.paused && !video.ended && video.readyState > 2){
        video_stopped = 0;
    } else {
        video_stopped += 1;
        if(video_stopped > 13){
            console.log("attempt to restart vid");
            video.pause();
            video.currentTime = 0;
            video.play();
        }
    }
    
    var time_out = (video.duration*1000) - (video.currentTime*1000);
    setTimeout(() => {
        video.pause();
        video.currentTime = 0;
        setTimeout(() => {
            stay_state();
        }, random_timer);
    }, time_out);

}
```

## getTransitionVid

De getTransitionVid is een video die er voor zorgt dat de transities dynamischer gebruikt kunnen worden. Op het moment dat hij bezig is met een transitie video, wacht hij tot deze is afgelopen voordat hij een andere animatie gaat starten. Daarnaast geeft hij ook aan of een video al word afgespeeld (bijvoorbeeld, als de robot blij kijkt, kan hij niet nog eens blij kijken).

Als er niks aan de hand is, geeft deze functie de transitie video terug die nodig is om van emotie te wisselen.

De functie ziet er als volgt uit:

```javascript
function getTransitionVid(to_video){
    return new Promise((resolve, reject) => {
        var current_video_name = video.src.split(/[\s/]+/);
        current_video_name = current_video_name[current_video_name.length - 1];
        var delay = 0;
        // als er een transitie video word afgespeeld, wacht een halve seconde.
        if(current_video_name.includes("To")){
            delay = video.duration;
        }
        setTimeout(() => {
            var current_video_name = video.src.split(/[\s/]+/);
            current_video_name = current_video_name[current_video_name.length - 1];
            // check of video al word afgespeeld
            if(current_video_name == 'smileBlinking.mp4' && to_video == 'happy'){
                reject("already have this playing");
            } else if(current_video_name == 'blinkingAni.mp4' && to_video == 'neutraal'){
                reject("already have this playing");
            } else if(current_video_name == 'blinkingAni.mp4' && to_video == 'neutraal'){
                reject("already have this playing");
            }

            // verander video als alles goed gaat
            if (current_video_name == 'smileBlinking.mp4' && to_video == 'neutraal'){
                resolve('videos/happy/smileToNeutral.mp4');
            } else if (current_video_name == 'blinkingAni.mp4' && to_video == 'happy'){
                resolve('videos/happy/neutralToSmile.mp4');
            } else {
                reject("not done playing animation");
            }
        }, delay * 1000);
        
    })
}
```