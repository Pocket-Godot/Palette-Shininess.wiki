A ShaderMaterial is used to enable the change of color within the sprite. Within the ShaderMaterial, a Shader is created with an exported parameter:
```
uniform sampler2D palette;
```
Here, ```palette``` is a Texture used to determine the color schemes to be used for the sprite.

Also in the Shader, the following algorithm is used to recolor the base sprite:
```
void fragment(){
    vec4 rgb = texture(TEXTURE, UV);
    vec4 final_color = texture(palette, vec2(rgb.r, rgb.g));
    final_color.a = rgb.b;
    COLOR = final_color;
}
```
The original sprite, the mask, is pinking rather than the color it usually has because it is recolored in a way such that:
* Red determines the U position in the UV layout of the palette.
* Green determines the V
* Blue determines the alpha value (So black indicates that pixel is a transparent color)

The change the pallete, from the script in the Sprite node, call the function to set the Shader's parameter:
```
    get_material().set_shader_param("palette", pal)
```

## Alongside Multitype
To simulate Arceus' Multitype alongside shininess, two Textures are used as two sets of palettes to archive the desired combination. They are multiplies to become a new palette to be used by the mask:
```
    vec4 final_color = texture(palette_shininess, vec2(rgb.r, rgb.g)) * texture(palette_type, vec2(rgb.r, rgb.g));
```