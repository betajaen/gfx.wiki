[[images/example-01-cubes.png]]

This refers to the [example-01-cube](https://github.com/bkaradzic/bgfx/blob/master/examples/01-cubes/cubes.cpp) example.

Most of Gfx is helper functions and classes that complement Bgfx, but in the case of drawing where it needs to save state, it does it through a ```gfx::Context``` class.

```c++
class Cubes : public entry::AppI
{
    gfx::Context ctx;

    ...

    void init(int _argc, char** _argv) BX_OVERRIDE
    {
        ...

        gfx::setContext(&ctx);

        ...
    }

    ...
}
```

When drawing Gfx uses the following system to change the current drawing context;

* `pushX(Y)` - Push Y onto the stack. Y is now the value when to draw
* `popX(Y)`  - Pop Y of the stack. What was before Y is now the value when to draw.
* `setX(Y)`  - Replace whatever is on top of the stack with Y.
* `Y = getX()` - Get what is on top of the stack

These apply to the projection, view and model matrices, graphics state (`BGFX_STATE_` flags), the current view id. There is also a helper function `setMatrices` which can set the MVP matrices at once.

The View and Projection matrices can be set as is with the included Matrix class (with the projection/view matrices calculated through the bx::mtx functions), or setup via a helper Camera class.

```c++
gfx::Vector at(0,0,0);
gfx::Vector eye(0,0,-35);

gfx::Camera camera = gfx::Camera::LookAtPerspective(eye, at, m_width, m_height, 60.0f, 0.1f, 100.0f);
```

Then:

```c++
gfx::setMatrices(camera);
```

Or:

```c++
gfx::setView(camera.view);
gfx::setProjection(camera.projection);
```

Finally, you need to set the program ```gfx::setProgram``` and state ```gfx::setState```, then call `gfx::draw` to draw;

```c++
gfx::setProgram(m_program);
gfx::setState(gfx::State::DEFAULT);

 // Submit 11x11 cubes.
for (uint32_t yy = 0; yy < 11; ++yy)
{
    for (uint32_t xx = 0; xx < 11; ++xx)
    {
        gfx::pushModelMatrix();

        gfx::rotateXY(time + xx*0.21f, time + yy*0.37f);
        gfx::translate(-15.0f + float(xx)*3.0f, -15.0f + float(yy)*3.0f, 0.0f);

        gfx::draw(m_vbh, m_ibh);

        gfx::popModelMatrix();
    }
}
```

