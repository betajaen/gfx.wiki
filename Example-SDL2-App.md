This is an copy-paste 'main.cpp' example to be used with the SDL2 addon to get you going. The SDL2App will automatically initialise SDL2 and bgfx itself (configuration through the SDL2App constructor). Definition of main is done via the `GFX_SDL_APP` macro.

```c++
#include "gfx.h"
#include "gfx_sdl2.h"

class Game : public gfx::SDL2App
{
public:

  Game() : SDL2App("My Game")
  {
    // Leave empty so bgfx and SDL can be initialised. Setup is the best place for initialisation.
  }

  ~Game()
  {
    // Destroy any used handles. bgfx and SDL will be destroyed afterwards.
  }

  void setup() override
  {
    // bgfx has been initialised. Load any external assets and start creating the game.
  }

  void update() override
  {
    SDL_Event evt;
    while (SDL_PollEvent(&evt))
    {
      switch (evt.type)
      {
        case SDL_QUIT:
          this->quit = true;
        break;

        // handle any SDL events

      }
    }

    // place to handle game logic
  }

  void draw() override
  {
    // draw!
  }

};

GFX_SDL_APP(Game)

```