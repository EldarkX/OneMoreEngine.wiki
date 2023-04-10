# Main features
## Level editor
It is really difficult to design a big and enjoyable level without GUI. Therefore it is necessary to rewrite the engine program as Win64 application using any GUI library.
### Sub-features
* Windowed level editor (GUI overlay)
* Content browser (all game assets)
* Level browser (list of assets of a certain level)
* Level window (representing game window with a possibility to edit)
* Actor properties window (transform, components, custom properties)
* Game settings window
* Level saving, loading and caching system
* Asset adding, editing, removing and caching system
## Game UI
* Use any library to support game widgets (canvas, text field, button, image, overlays etc)
## 3D rendering
* Proper 3D transforms
* Shading
* Lighting
## Sound system
Most games require to be heard. It is a reason to add a sound system based on DirectX/OpenGL/SDL.
## Garbage collection
* Write custom incrementing garbage collection for `OObject` and its children classes
* Add own data structures overlay to support the GC (at lease `std::vector`, `std::uonredered_set`, `std::map`)
## Physics engine
* Support 3D primitives (box, sphere, capsule)
* Rigid body movement in 3D space
## Profiling tools
* Memory
* CPU
* GPU
 