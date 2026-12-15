## Changelog

### Ninth commit
- **Refactor** Wrapped the index buffer into its own class, so element buffer creation, binding and cleanup live in one place instead of raw calls in the render loop
- **Refactor** Wrapped the vertex buffer, vertex array and attribute layout into classes, so uploading vertex data and describing its layout are handled together
- **Refactor** Wrapped shader parsing, compilation and linking into a `Shader` class, along with binding and uniform updates, so the render loop no longer touches raw shader calls
- **Refactor** Extracted the draw calls into a dedicated renderer class, so the main file only sets up the window and hands the work over

### Eighth commit
- **Build** Requested a core profile context when creating the window (OpenGL version and core profile hints), so the removed legacy APIs — immediate mode and the fixed-function vertex pipeline — are no longer available
- **Added** Created a vertex array object (VAO) and bound it before configuring the vertex buffer and attribute layout, so that state is stored in the VAO and travels with it
- **Added** Bound the VAO before the element array buffer and the draw call each frame, so the recorded attribute layout and element buffer binding are restored with the VAO

### Seventh commit
- **Added** Declared a color uniform in the fragment shader, so the color is passed in from the CPU instead of hardcoded in the shader source
- **Added** Looked up the uniform's location with `glGetUniformLocation` and updated its value every frame with `glUniform4f`
- **Added** Changed the uniform value by a fixed step each frame within a fixed range, so the rectangle's color shifts back and forth across that range

### Sixth commit
- **Added** Added a dedicated error-checking function that calls `glGetError` after every OpenGL call
- **Added** Logged the error code, the name of the failing function, the source file and the line number to the console, so a broken call points straight to its call site

### Fifth commit
- **Added** Introduced an index buffer to describe how the vertices are connected
- **Added** Drew a rectangle from four vertices using two triangles

### Forth commit
- **Refactor** Moved shaders out of hardcoded strings into dedicated shader files, loading shader source from disk
- **Added** Introduced `ShaderProgramSource` as the return type for parsed shader source
- **Added** Drew a blue triangle using the shaders loaded from files

### Third commit
- **Added** Passed the vertex attribute layout to the buffer so shaders can parse vertex data correctly
- **Added** Wrote vertex and fragment shaders in C++ and implemented the create/compile flow
- **Added** Added error handling for shader compilation
- **Added** Drew a red triangle with the custom shaders

### Second commit
- **Added** Switched to the modern OpenGL pipeline: created and bound a vertex buffer (VBO) and uploaded vertex position data

### First commit
- **Build** Statically linked and initialized GLEW
- **Added** Printed the current OpenGL version at startup to confirm the runtime environment

### Initial Project Files
- **Build** Initialized the project, organized the directory structure, statically linked GLFW
- **Added** Created and ran a window, drawing a triangle to verify the OpenGL setup works
