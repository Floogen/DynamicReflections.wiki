Dynamic Reflections adds a new layer labeled `Mirrors` and is available for all maps. This layer will be rendered after the `Back` layer and before the `Buildings` layer.

The `Mirrors` layer also checks for [mirror tile properties](https://github.com/Floogen/DynamicReflections/wiki/Mirror-Reflection-Properties#map-mirrors), which determine where and how to display reflections.

### Adding map-based mirrors
To add a map-based mirror, simply add the `IsMirrorBase` tile property to a tile within the `Mirrors` layer. You will optionally need to specify the `MirrorHeight` and `MirrorWidth` to tell the framework how large the mirror is.

![image](https://user-images.githubusercontent.com/31755155/178043440-bf81adc5-6a6b-4884-aafc-49a9505ddb6d.png)
