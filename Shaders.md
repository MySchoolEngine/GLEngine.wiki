Shaders are represented in code by `GLEngine::GLRenderer::Shaders::C_ShaderProgram` class and can be loaded by `GLEngine::GLRenderer::Shaders::C_ShaderManager`. You can also load them by yourself, but then you lose most of the functions.

# Shader definition
To define shader you have to define its a structure in XML format. Here is an example of how to define simple shader.
```XML
<?xml version="1.0" encoding="UTF-8"?>
<pipeline>
  <shader stage="vertex">basic/vertex.glsl</shader>
  <shader stage="fragment">basic/fragment.glsl</shader>
</pipeline>
```

# Preprocess
Right now, my shader system supports only `#include "path"` directive.

# Live reload
If you load shader program via C_ShaderManager and you are running in Debug configuration, you can live-edit your shader programmes. The shader program will be reloaded every one second. You can change its code and even its structure in XML.