# T11: The Legend of Tuna: Breath of the Catnip

## Instructions

Please replace each `**Replace This Text With Your Response**` with your answer.

___

## SECTION 1

1.a. First, discuss with your team and assign yourselves roles. Try to pick the role you’ve had the least experience in.

```
    |                 | Monday | Wednesday | Friday |
    |-----------------|--------|-----------|--------|
    | Driver          |        |Julius     |Lindsay |
    | Navigator       |        |Lindsay    |        |
    | Quality Control |        |           |        |
```

___

## SECTION 2

2.a. Look at the three Python files in the repository. Identify below all of the classes, and a brief description of
    what each one represents:

```
   NPC: Has the setup for the children class that it holds. It has things like directions and movement 
   Good NPC: Currently has nothing but the parent functions within it.
   Bad NPC: Currently intializes itself and then moves like a space invaders alien.
   Player: Initializes any attributes it needs to, and allows the player to move by pressing the arrow keys.
   Game: It starts pygame, then makes a screen, then makes a clock, and then makes the 2 npcs and the player.
            Then it also contains the run method inside it where it continues the game until something is caught using a while loop.
```

2.b. Look more closely at the **t11_game.py** file. There are 8 lines; identify if they are 
    a) instance parameters, 
    b) method calls within the class, or 
    c) method calls to another class

```
    self.size = 800, 600                              # instance parameters
    self.running = True                               # instance parameters
    pygame.init()                                     # method calls to another class
    self.screen = pygame.display.set_mode(self.size)  # method calls to another class
    self.clock = pygame.time.Clock()                  # method calls to another class
    self.player = Player(self.size)                   # method calls to another class
    self.good_npc = NPC(self.size)                    # method calls to another class
    self.screen.fill('#9CBEBA')                       # instance parameters
```

2.c. Parse through the `run()` method of t11_game.py. In particular, note how the game handles 
    a) collisions between the player and NPC,
    b) moving the player and NPC around the screen, 
    c) redrawing the player and NPC after they move,
    d) how often the game updates the screen

In your own words, describe how the four items above are accomplished in the Game class:

```
    a.) The game checks this within the while loop with pygame.sprite.spritecollide() which checks if the objects collide with one another.
    b.) The player is moved when nothing collides and it calls the movement method from each of the objects.
    c.) The self.screen.blit() will update the position of where the object is.
    d.) The screen updates every time the pygame.display.update() method is called. Which occurs every frame, the game runs at 24 fps.
```

_Return to the Google Doc to continue the assignment._

---

## SECTION 3

3.a: First, take a look at the **t11_player.py**. What class does the `Player` class inherit functionality from? 
    How do you know?

```
   Player is inheriting from pygame.sprite.Sprite, this is written inside the paramater of the class and is called from super().__init__()
```

3.b. Sprites need two attributes to function: A surface and a rectangle. The surface (implemented in a `Surface` 
     class inside **pygame**) represents the drawing that will be rendered to the screen. The rectangle 
     (implemented in the `Rect` class in **pygame**) represents the area where the surface will be drawn on the screen, 
     including its width, height, and position. Find the lines of code that implement these two ideas, 
     and explain what each line does. 

```
    The surface is initialized from the line:  self.surf = pygame.image.load('images/tuna.png').convert_alpha()
        This line makes the image the surface and changes the format of the image using .convert_alpha()
    The rectangle is initialized from the line: self.rect = self.surf.get_rect()
        This line makes the rectangle susing the surface as the height and width.
```

3.c. The `Player` class has only one method so far. Parse that code and docstring, and describe what it does:

```
    This is the movement method, which checks if the player is holding a key down and if they are moves the character in that respective direction.
```

3.d. Similarly, the `NPC` class in **t11_NPC.py** also inherits the `Sprite` class from **pygame**, 
     but it does a little more than our `Player` class. Compare the two classes, and identify/describe the differences:

```
    The NPC moves own its own instead of by an input. It also has to find its own direction. It also cannot go through walls.
```

3.e. Of particular interest is how we keep the `NPC` on the screen. Describe how we're using 
    the `self.rect` attribute in the `get_direction()` method to keep the `NPC` visible.  

```
   It checks whether the sides of the rectangle is touching the edges of the screen and if so move away from the edge.
   If it is not touching the border of the screen then it picks a random direction.
```

_Return to the Google doc to continue the assignment._ 
---

## SECTION 4

Using **t11_NPC.py** as a starting point, create a new class called `Good_NPC` (you can do this in the **t11_NPC.py** 
file, or create a new file; your choice). Have the new class inherit from the `NPC` class that I gave you, 
including calling the parent class's initializer. Convert **t11_game.py** so that it spawns Taco Cat as a `Good_NPC` 
instead of an NPC. Debug any errors you get; the program should work, at this point. 

4.a. How hard was it to create the child class, given the parent?

```
    We can see the GoodNPC inheriting from the NPC with this code "class Good_NPC(NPC)". The solution to spawn Taco Cat as 
    a good NPC is to set the cat to the GoodNPC class "self.tacocat = Good_NPC(self.size)".
    
```

(a) The parent class `NPC` currently holds attributes, like the image used, which are actually more specific to 
`Good_NPC` now. Refactor the code so that you can indicate the image for Good_NPCs and Evil NPCs (coming next)
inside the child classes, instead of the parent class. There are multiple ways to accomplish this; discuss with your 
partner first how you would like to approach this problem. 

(b) Next, implement another new class called `Bad_NPC` (again, you can do this in the **t11_NPC.py** 
file, or create a new file; your choice). Our bad NPC (Whiskers) is going to march around the screen in a different way
than our friend Taco Cat; he should move like a Boustrophedon, working his way across the entire screen, before 
moving up or down. Because this NPCs movement is significantly different from the Good NPCs movement, we should 
make a design choice. We could:
    a) keep the `movement` method in NPC, and override it inside `Bad_NPC` with a new method.
    b) remove `movement` from NPC, and implement separate `movement` functions in each child class.
    c) refactor `movement` in NPC, so it can handle both child class options.

4.b. Discuss with your partner your design choice above, including their pros and cons. Document your 
     choice, and why, below: 

```
   (a) Using the solution given to us we can see this code "self.surf = pygame.image.load('images/tacocat.png').convert_alpha()" 
   which indicates which image is for the Good_NPC and which is for the Bad_NPC "self.surf = pygame.image.load('images/whiskers.png').convert_alpha()".
   All it's changing is which specific png is for which NPC.
   
   (b) We implemented our change of the game into the way the Bad_NPC moves because we thought it wasn't challenging enough, so our solution was to
   have the Bad_NPC move randomly like the Good_NPC. This then makes the Bad_NPC less prodictable with the Player which we erased the def directions and def 
   movements to make this change. 

```

Finally, we need to create our enemy, Whiskers. Update **t11_game.py** to:
    a) spawn `whiskers` at the beginning of the game
    b) make `whiskers` move around the screen
    c) handle collisions between Tuna and Whiskers, which ends the game
    d) (optional) handle collisions between Taco Cat and Whiskers, which kills Whiskers and spawns a new evil NPC

---

## SECTION 5

5.a. Inheritance allows us to produce special cases of a class, extending their functionality. Describe
    what challenges you faced while implementing the child classes that extended the `NPC` class. 
    How did you overcome them?

```
    We didn't get to really work on this due to the solution branch given to us in the beginning but it did take a while trying to understand how
    the code works while also implementing the pygame functions. 
```