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
The video game consists in controlling a dachshund that automatically advances in the path during the whole game, the only directions that can be controlled are the movement to the right and to the left. The aim of the game is to try to eat as many hot dogs as possible in order to survive the hours of the gym. To destroy an obstacle the dachshund must have a size equal to or greater than the score that is marked on the obstacle itself, if the size is less than the score the game ends.  
A special thanks to:  
-I.I.T. (Istituti Italiano di Tecnologia)  
![IIT_icon](https://upload.wikimedia.org/wikipedia/it/b/bf/Iit_official_logo.png)  
-Associazione Italiana Sclerosi multipla  
![AISM_icon](https://www.aism.it/sites/default/files/logo_new.png)  
-Wondertech  
![Wondertech_icon](http://www.wondertechweb.com/images/WONDERTECH_Logo_grande_trasp.png)  
  


## Aims of the project
We decided to use Javascript in such a way that the video game was cross-platform and accessible to everyone through an internet connection.
We thought to bring the game within the limits of stability, so that the player has to move to make the dachshund move in order to avoid obstacles.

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
![img1](https://raw.githubusercontent.com/New-OXO/Progetto/main/images/final-dev-img.png)  
![img2](https://raw.githubusercontent.com/New-OXO/Progetto/main/images/game%20over.png)  
This is the url of the game: new-oxo.duckdns.org  
  

## What have we learned?
During this experience we have expanded our knowledge of JavaScript and we have learned how to manage a fairly complex software project.  
We also learned how to develop a video game with all its features, also acquiring some more knowledge in addition to programming.  
And of course we have also improved the ability to work as a team.  
  

## FAQ
- #### How do I earn points?  
Eating the hotdogs that will increase the score by a number between 1 and 10 points.   

- #### When is it lost?  
When you run into an obstacle that has more gym hours than the Dachshund's total score.  

- #### How do you win?  
The game does not have a win condition.