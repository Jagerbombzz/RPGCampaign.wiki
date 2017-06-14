# **Shooting projectiles**

---

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=0B9MQaq0nXQvCaXFBSWVDZDAzYkU" width="75%">
</p>

Originally my code was used to get one projectile from an object to collide and hit another object, so as to simulate a 'player character' attacking an 'enemy character'. The code however needed to be adjusted to be able to handle images and particle effects, as well as being able to account for player movement and enemy movement on the hex grid map. To that end, we adjusted my code to better suit our needs.

[Shooting Code Link:](https://github.com/Jagerbombzz/RPGCampaign/tree/master/Assets/Project/Scripts/Particless)

---

## Reflection

I really enjoyed implementing pathfinding into our game because its a challenging programming task, but there is also no end to explanatory information regarding Dijkstra's algorithm. I added the challenge of making the system modular so that it could be used regardless of which graph type system it is navigating upon. I also chose to use a Fibonacci Heap in conjunction with the algorithm for added efficiency. Overall, I'm very proud of the code I wrote for the pathfinding system.
