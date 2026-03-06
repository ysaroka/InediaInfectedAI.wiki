# Compatibility with other mods

### AntifreeZe mod
**InediaInfectedAI** is compatible with [AntifreeZe mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3600022841), meaning there will be no server crashes or errors when they are used together. However, there are some trade-offs that occur when using them simultaneously:

* **AntifreeZe** changes the execution frequency of the `ZombieBase.CommandHandler()` handler, which contains many Inedia handlers (jumping / getting unstuck / throwing / ranged attack / search mode / smell detection / speed, etc.). As a result, all of these handlers will run much more slowly, meaning zombies will throw projectiles, jump, and perform other actions much less frequently.
* **AntifreeZe** often freezes an infected before it gets close enough to an obstacle. Because of this, the jump condition is not triggered, and the infected cannot jump until it becomes unfrozen.

[This video](https://www.youtube.com/watch?v=Wq2iuYRpB_M) demonstrates all of these trade-offs. If this behavior is acceptable to you, you can use this mod without issues - there will be no performance problems, crashes, or error logs.
