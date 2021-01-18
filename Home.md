# Welcome to the carcraft wiki!

***

## Sprint 0:
After the first lectures we started brainstorming on some of the ideas we had gathered. Our brainstorming ended up with this 
https://www.dropbox.com/s/k99dqgmhlpfmfak/startingIdeas.jpg?dl=0

Our first idea was a game where the player had to find letters in a scene (point and click game) 
https://www.dropbox.com/s/11lwdgpaocasday/StartingIdeaMain.jpg?dl=0

We ended up with an idea about a garage game where the goal of the game was collecting parts and making money selling them. It looked like this 
https://www.dropbox.com/s/7r3k1ruh4npe7r5/StartingIdeaGarage.jpg?dl=0 https://www.dropbox.com/s/58rgicmyudao8qz/Junkyard.jpg?dl=0

We designed a tutorial for the kids so we could present them how our game was going to look 
https://www.dropbox.com/s/rzkajmhqikf7xpy/TutorialSprint1.jpg?dl=0 https://www.dropbox.com/s/lc7uqvjy1sbcyhy/TutorialDealershipSprint1.jpg?dl=0

## Sprint 1:
We started started researching some of the possibilities we had to make this game come to life. Our first thoughts were already pointing to unity and we had already decided that we wanted to make the game 3D.
We started making the first scenes since designing did not yet need any coding, thus, the garage and junkyard were created.
We were slowing down a bit around the end of this sprint because none of us had any experience with coding in unity but we managed to get a good start by watching a lot of youtube tutorials and researching. Unity uses c# scripts so we had to learn how to use that. We also looked at what exactly the kids would want in our game. Most of these suggestions became issues in our github repo.

## Sprint 2:
This sprint is where everything really took off. We started doing everything step by step while really looking at the issues part of our project and splitting up tasks. Although we split the tasks up we still ended up having to work together a lot of times because we kept getting stuck on issues. We were not quite sure on our name yet so we decided to let the kids decide. We asked them which name out of 3 names (Carcraft, Junker Garage, Jalopy) they liked most and they all voted for Carcraft. We also met every day at 10 AM to share what we were doing that day and how the day before went.
Deyan made the starting screen.
Melvin and Deyan researched how to make UI while Merijn added player movement and a crouch function.
Melvin and Vlad made a pause menu and made the door in the garage usable to go to the junkyard or dealership.
Melvin and Deyan made the laptop usable and created it's UI.
Merijn added a settings menu with a bit of Melvin's help while Melvin tried added a saving feature, which didn't end up working.
Merijn added a sensitivity feature that wasn't linked up yet.
Deyan added a skybox to the junkyard.
Vlad and Deyan fixed the collisions to a point where the player could no longer escape the junkyard or get stuck anywhere.

## Sprint 3:
In this sprint we were all getting quite familiar with unity and how to use it.
Melvin made the car dealership UI while Deyan made the dealership scene.
We decided that we wanted the car lift in the garage scene to be usable for immersion. At first we wanted the car menu to only be accessible when the lift is up but we later decided that would be too difficult for the kids. We did end up keeping the functionality in.
Melvin and Merijn decided to have another try at the saving system. This still did not end up working because saving in binary was harder than it seemed.
We ended up using the scriptable objects method to save our player progress. This ended up working.
Vlad, Merijn and Melvin added the functionality to buy cars while Deyan (assisted by Merijn for a short while) fixed part buying and selling.
Deyan added a car selection screen in the dealership.
Vlad and Merijn improved the UI for the car selection screen in the dealership.
We decided to add a vehicle cycle scene that is accessible from the garage too. (suggested by Deyan)
Melvin added the UI in the garage scene that lets you go to the vehicle cycle scene while Merijn and Deyan made the actual vehicle cycle scene.
Melvin and Vlad added an NPC to the junkyard that makes our game focus more on the theme.
Melvin and Merijn added a loading screen while Deyan made the volume and sensitivity sliders functional.
Melvin added dialogue options with the npc in the junkyard, letting the children choose between a good and a bad option.
Merijn added special part functionality.
Melvin made car upgradeable while Deyan made the UI for beating all missions.
Vlad made the car model in the garage change to the car the player had.
Vlad and Merijn made a tutorial.
All of us converted the game from a unity standalone to a webgl build. This brought in quite some bugs. We were not able to work out all of those bugs for the web version but the standalone works fine.