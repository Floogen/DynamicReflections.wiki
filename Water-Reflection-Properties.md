These map properties determine how the water reflections act.

Note: These properties will override the player's global water reflection settings, with the exception of `AreWaterReflectionsEnabled`.

Property | Description | Default
------------ | ------------- | -------------
`AreWaterReflectionsEnabled` | Whether or not water reflections are enabled for this map.<br/>Note that this property will be ignored if the player has water reflections disabled globally. | `true`
`WaterReflectionDirection` | The direction that the reflection will appear.<br/>[See this section](https://github.com/Floogen/DynamicReflections/wiki/Water-Reflection-Properties#Directions) for details. | `South`


### Directions
This property represents the four cardinal, with `North` representing the player facing upwards and `South` representing the player facing downwards.

Name
------------ | 
`North` |
`East` |
`South` |
`West` |