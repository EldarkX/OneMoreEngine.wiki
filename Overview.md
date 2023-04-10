# Description
_**OneMoreEngine**_ is going to be a 2D/3D game engine with an actor-component based architecture.
## Sctructure
`GameEngine` is a main class which is responsible for managing all subsystems.
### Subsystems
* `AssetManager` is a subsystem that is used to load and unload assets.
* `RenderManager` represents an entire rendering system. Even though it uses homogenous 4D coordinate space, now it draws 2D sprites exclusively.
* `CollisionManager` is a physics engine. For now it works only with 2D rectangular collisions.
* `InputManager` handles user input.

