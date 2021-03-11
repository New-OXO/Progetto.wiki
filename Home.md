# Dog Vs Gym Project


## Table of contents
1. [The project](#The-Project)
2. [Aims of the project](#Aims-of-the-project)
3. [The team](#The-team)
4. [Technologies](#Technologies)
5. [The development of the project](#The-development-of-the-project)
6. [What have we learned?](#What-have-we-learned)
7. [FAQ](#FAQ)      


## The project
Il videogioco consiste nel comandare un bassotto che avanza automaticamente nel percorso durante tutto il gioco, le uniche direzioni che si possono comandare sono il movimento a destra ed a sinistra. Lo scopo del gioco è cercare di mangiare più hotdog possibili in modo da sopravvivere alle ore di palestra. Per distruggere un ostacolo il bassotto deve avere una dimensioni pari o maggiore al punteggio che è contrassegnato sull'ostacolo stesso, se la dimensione invece è minore del punteggio il gioco finisce.    


## Aims of the project
Abbiamo deciso di utilizzare Javascript in modo tale che il videogioco fosse multipiattaforma ed accessibile a tutti mediante un collegamento internet.    


## The team
Being our team very homogeneous and that the strength of each was the programming, each member carried out tasks concerning all the roles.  


## Technologies

### p5.js
![p5.js icon](https://p5js.org/assets/img/p5js.svg)  
p5.js is a JavaScript library with a focus on making coding accessible and inclusive for artists, designer, beginner, ...  
p5.js is free, open-source and the tools to learn it's accessible to everyone.
It can also be used without an Internet connection by downloading the source code from the official website.  

### Posenet
![Posenet gif](https://raw.githubusercontent.com/tensorflow/tfjs-models/master/posenet/demos/camera.gif)  
PoseNet is an algorithm model that allows for Real-time Human Pose Estimation.
PoseNet can be used to estimate either a single pose or multiple poses, meaning there is a version of the algorithm that can detect only one person in an image/video and one version that can detect multiple persons in an image/video.
The original PoseNet model was ported to TensorFlow.js by Dan Oved.    


## The development of the project
Our first idea was to make a game very similar to an Arcade in which the player must try to survive and increase his score in order to overcome obstacles. In the end we decided on the theme of the game, putting a dachshund as a player, as obstacles of the gym hours to overcome and hotdogs as a method to earn points. 
![icon](https://raw.githubusercontent.com/New-OXO/Progetto/main/images/icon.png)  

The first thing we decided was to use technology. We have chosen to use Javascript and Posenet.
The first step was to read up on the language and algorithm for detecting positions.

During the first week we decided to focus more on the efficiency and completeness of the code, arriving at this result:
![first_dev_img](https://raw.githubusercontent.com/New-OXO/Progetto/main/images/first_idea.png)    

During the second week we focused more on creating textures and researching sound effects and music.
Towards the end of the week we completed testing the full video game and came up with this result:
    

## What have we learned?
During this experience we have expanded our knowledge of JavaScript and we have learned to manage a fairly complex software project.    


## FAQ
- Come faccio a guadagnare punti?  
Mangiando gli hotdog che faranno aumentare il punteggio di un numero compreso tra 1 e 10 punti.    

- Quando si perde?  
Quando si va incontro ad un ostacolo che ha più ore di palestra rispetto al punteggio totale del bassotto.    

- Come si vince?  
Il gioco non ha una condizione di vittoria.