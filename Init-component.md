# Init component

Het init component is [hier te vinden](https://git.fhict.nl/I338662/oi_robot_interaction/blob/master/Code/ThreeJS/init_component.js)

Hierin word de scene waar de bol in komt te staan aangemaakt. Hierna worden een aantal camera settings ingesteld.

```javascript
var scene = new THREE.Scene();

//camera settings
const fov = Number(localStorage.getItem("fov"));
const aspect = window.innerWidth / window.innerHeight;
const near = 0.1;
const far = 1000;
const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
camera.position.z = Number(localStorage.getItem("camera_position_z"));
camera.position.y = Number(localStorage.getItem("camera_position_y"));
```

Daarna word de ``renderer`` aangemaakt die gebruikt maakt van WebGL.

```javascript
//opzetten van een redner
var renderer = new THREE.WebGLRenderer();
renderer.setClearColor(0xff0000, 1);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);
```

Verder word de video die in de html staat aangevraagd en gebruikt als video texture.

```javascript
//Sphere maken met een smiley texture
var video = document.getElementById('video');

var smiley = new THREE.VideoTexture(video);

```

Hierbij worden een aantal settings aangepast zodat de smiley niet te groot is en in het midden komt te staan.

```javascript
//eerste smiley texture attributen vast zetten (deze worden ook door de andere textures gebruikt)
smiley.repeat.x = Number(localStorage.getItem("repeat_x"));
smiley.repeat.y = Number(localStorage.getItem("repeat_y"));
smiley.offset.x = Number(localStorage.getItem("offset_x"));
smiley.offset.y = Number(localStorage.getItem("offset_y"));
smiley.center.x = Number(localStorage.getItem("center_x"));
smiley.center.y = Number(localStorage.getItem("center_y"));

```

Hierna word de bol aangemaakt, toegevoegd aan het canvas (scene), en gescaled met bepaalde variable die van de settings component afkomen.

```javascript
// een sphere aanmaken om de texture op te laten zien
sphere = new THREE.Mesh(
  new THREE.SphereGeometry( 30, 32, 32, (Math.PI /2 * -1) ),  
  new THREE.MeshBasicMaterial({
    map: smiley,
    side: THREE.DoubleSide
  })
);
sphere.material.map.needsUpdate = true;

scene.add(sphere);

sphere.scale.x = JSON.parse(localStorage.getItem("sphere_size")).x
sphere.scale.y = JSON.parse(localStorage.getItem("sphere_size")).y
sphere.scale.z = JSON.parse(localStorage.getItem("sphere_size")).z

```

Als laatst word de bol geanimeerd en word de video afgespeeld om het gezicht te weergeven.

```javascript
// start animatie functie
function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
  TWEEN.update();
}
video.src = "./videos/blinkingAni.mp4";
video.play();
animate();
```