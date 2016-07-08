Welcome to the Bean-Bounce wiki!
## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
[Bean Bounce is a game in which you initially slingshot a bean from a staging point and then use projectile motion and trampoline mechanics to bounce yourself on other food/debris on the ground. An "Air Time" bar is projected at the top of the screen that decreases as the bean drops back to the ground from its bounce. This game involves timing your bounces to get the maximum liftoff to keep yourself alive as long as possible. Little spheres of hot sauce serve as the currency in the game and can be used to purchase upgrades to improve the characteristics of the bean: increasing the airtime, the range for attracting more sauce points, etc. ]

#### Gameplay Mechanics
[The first critical mechanic of the game is the initial slingshot in that a weak launch ensures an early loss. The second critical mechanic of the game is bouncing off of other objects in the game, some of them moving and thus requiring some quick thinking, and others immobile. The "Air Time" bar provides the player with a sense of urgency telling players when they effectively must force themselves down from the air. A forceful touch on the screen provides an impulse on the bean to force it back down to the ground. Through management of this mechanic, the character should be able to progress through the game for a length of time. The maximum height from which the bean dropped down increases the force of the next bounce. Hitting the ground smashes the bean into paste, ending the game. ]

#### Level Design
[The game is an infinite sidescroller but the game actually gets easier as time passes though the game appears to be harder. As the game progresses, the airtime the player receives from each bounce, regardless of the liftoff object, increases and thus, because the force of the next bounce is indirectly a function of the force of the previous bounce, the player has an easier time staying in the air. This keeps the player in the air for far longer making the game easier. The appearance of difficulty is in that the objects the bean bounces on are either spaced farther apart or move faster than usual.]

[Back to top ^](#)

---

### Technical

#### Scenes
* [To show the "levels" in the game, the background texture changes from (in this order) the storage locker, the kitchen, the counter, the seating area, the entrance, and onto the street. Each different area shows a different tier of difficulty but the game actually increases in difficulty gradually and at a very slow pace.]

#### Controls/Input
[The only control the player has is to tap. At the slingshot point of the game (the first mechanic) the bean will move himself and the slingshot back and forward to signify the power of the launch. The further back the slingshot and the bean are, the more powerful the launch will be. For the second mechanic, again, only a tap is used. The bean is effected by gravity and will eventually touch the ground when the Air Time bar runs out, but a tap from the player will forcefully decrease the Air Time bar and provide an impulse to the bean to move down. ]

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * [Bean.sks, Slingshot.sks, Celery.sks, Tomatoe.sks, FlourSack.sks, SlingshotScene.sks, Storage.sks, Kitchen.sks, Counter.sks, Seating.sks, Street.sks, MenuScene.sks, Options.sks]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* [Getting all the game sprites and backgrounds set/scrapped. List of necessities for the game and extremities postponed. Starting the slingshot mechanic, bouncing mechanic, polishing the mechanics.]

#### Week 2
_finishing a playable build_
* [Working on the slingshot mechanic, bouncing mechanic, polishing the mechanics. Create a working liftoff- object spawner that actively begins to space out the objects along a time interval.]

#### Week 3
* [Polishing the art. Fixing any physics issues. ]

#### Week 4
* [Smooth transitions between options, into-game, and in-game transitions by Tuesday. By Wednesday start using user testing ASAP. Should user test along the way as well.]

#### Week 5
_starting the polish_
* [User Testing and bug fixing in conjunction. Release fluid app. ]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)