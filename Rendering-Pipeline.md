Rendering Pipeline

The rendering pipeline provides a series of caches. These caches are meant to help manage the assets & data for draw calls each frame. The list of caches are as follows:

| Type | Struct Name | Function |
| ---- | ----------- | -------- | 
| Shader Map | `r_shader_map` | To map each shader's caches & data |
| Shader Uniform Cache | `r_shader_cache` | To map a shader's uniform location data |
| Shader Render Batch | `r_shader_batch` | To map instanced draw requests for a shader | 
| Animation Cache | `r_anim_cache` | To map animations |
| Drawable Cache | `drawables` | To map all drawables in a manageable space |

To draw a sprite, you'll want to call `r_get_drawable` to create one a drawable.
