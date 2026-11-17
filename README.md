# fxglxgears

Brian Paul's glxgears on the Casio fx-CG50, drawn by
[fxOGL](https://github.com/HelaFaye/fxOGL) and reporting its frame rate.

Status: planned; nothing is implemented yet.

## Approach

`glxgears.c` (mesademos `src/xdemos/glxgears.c`, MIT license) uses a small
part of fixed-function OpenGL 1.x:

- `glBegin`/`glEnd` with `GL_QUADS` and `GL_QUAD_STRIP`, `glVertex3f`,
  `glNormal3f`;
- three display lists;
- the modelview/projection matrix stack, `glFrustum`, `glRotatef`,
  `glTranslatef`;
- one light with materials, `GL_FLAT` shading, depth test and face culling;
- GLX/X11 window setup.

Porting Mesa is not planned: its core plus a software driver is many times
the size of fxOGL, and its software rasterizers are float-heavy on a CPU
without an FPU. Instead:

1. **A GL 1.x compatibility layer on fxOGL** (`gl1/`), enough for glxgears
   and other small GL 1.x programs:
   - immediate mode and display lists recorded into vertex buffers, quads
     split into triangles;
   - the matrix stacks kept on the CPU;
   - a generated GLSL ES 1.00 shader for the fixed-function light and
     material;
   - `GL_FLAT` through the provoking vertex's lit color.
2. **glxgears.c kept as close to the original as possible**, with the
   GLX/X11 code replaced by a gint main loop: arrow keys rotate the view, as
   glxgears' keys do, and the frame rate is shown on screen.
3. Keep the original copyright and permission notice.

It doubles as a benchmark next to
[fxGLMark](https://github.com/HelaFaye/fxGLMark): depth-tested, lit,
mid-sized meshes drawn every frame.
