# Styles
Another huge component of making the level is the style. Styles are what give levels their appearances, from the background panels all the way to wall color and even text. Colors are done either through dynamic colors, which rely on a hue cycle to display colors, to a static RGBA color that can pulse by an offset. 

However, you can also configure things like the skew or other 3D aspects through a style. Anything that has to do with appearance, you will use a style for. Styles are written with JSON files and are preloaded in the game (you will have to use asset refreshing in debug mode to update a style in-game).

This gives a complete reference to how styles work and how they are parsed. Courtesy of Syyrion for writing this reference. Rewritten to work for markdown by Synth Morxemplum.

## The Hue Attributes
These are attributes that directly involve setting the boundaries of the hue and how they work. By changing these settings, you are directing affecting all dynamic colors in the style. The range that hue can go is from 0-360. Any boundaries out of this range will have a lingering red.

**`"hue_min": <float>`**: The minimum hue value. 0 is equivalent to 360 in terms of color. When starting a level or changing styles, the hue value is reset to this value.  
**Default Value:** 0


**`"hue_max": <float>`**: The maximum hue value. 0 is equivalent to 360 in terms of color. Must be greater than `"hue_min"`. If not, the hue value gets stuck at `"hue_min"` if `"hue_increment"` >= 0 or `"hue_max"` if `"hue_increment"` < 0.  
**Default Value:** 360

**`"hue_ping_pong": <boolean>`**: Does the hue cycle, or go back and forth? When graphed, does the hue follow a sawtooth pattern or triangle pattern?
```
    Sawtooth: false		Triangle: true  
    |    /|  /|  /		|    /\    /  
    |   / | / | /		|   /  \  /  
    |  /  |/  |/		|  /    \/  
    +--------------		+------------  
```  
**Default Value:** false

**`"hue_increment": <float>`**: Amount to increment/decrement the hue value each frame.  
**Default Value:** 0

## The Pulse Attributes
Not to be confused with the level pulse, these attributes affect how objects with `"color"` fields are controlled by their associated `"pulse"` fields. Pulse always ping pongs in a triangle pattern.

**`"pulse_min": <float>`**: The minimum pulse value. When starting a level or changing styles, the hue value is reset to this value.  
**Default Value:** 0

**`"pulse_max": <float>`**: The maximum pulse value. Must be greater than `"pulse_min"`. If not, the pulse value changes erratically.  
**Default Value:** 0

**`"pulse_increment": <float>`**: Amount to increment/decrement the pulse value each frame.  
**Default Value:** 0

## Miscellaneous Level Options
Here are some other miscellaneous basic style attributes that don't belong in other attributes.

**`"max_swap_time": <float>`**: The panel color swap time. Represents the length of one period in frames (i.e. setting it to 60 will swap the panels every 0.5 seconds (assuming 60 fps)). Set to 0 or less to disable.  
**Default Value:** 100

## Pseudo-3D Effects
These attributes, signaled by the "3D_" prefix, are directly involved in altering all of the 3D attributes in the game. Since the graphics engine doesn't render true 3D, these are considered the Pseudo-3D effects.

**`"3D_depth": <int>`**: How many layers to make and render. Must be a positive integer.  
**Default Value:** 15

**`"3D_skew": <float>`**: The skew intensity, which directly involves the viewing angle. Higher values will result in lower viewing angles. This number is multiplied to the actual 3D skew value.  
**Default Value:** 0.18

**`"3D_pulse_min": <float>`**: The minimum value for the skew. Values below 0 result in stretching the polygon vertically and render layers in the opposite direction.  
**Default Value:** 0

**`"3D_pulse_max": <float>`**: The maximum value for the skew. Higher values result in lower viewing angles. Must be greater than `"3D_pulse_min"`. If not, the skew gets stuck at `"3D_pulse_min"` if `"3D_pulse_speed"` >= 0 or `"3D_pulse_max"` if `"3D_pulse_speed"` < 0.  
**Default Value:** 3.2

**`"3D_pulse_speed": <float>`**: Amount to increment/decrement the skew each frame.  
**Default Value:** 0.01

**`"3D_spacing": <float>`**: The amount of spacing between layers.  
**Default Value:** 1.0

**`"3D_perspective_multiplier": <float>`**: The multiplier for layer spacing. Directly affects `"3D_spacing"`.  
**Default Value:** 1.0

**`"3D_darken_multiplier": <float>`**: Modifies how dark the 3D layers are. Non-positive values evaluate to black. Values between 0 and 1 have unknown behavior. A value of 1 introduces no darkness. A color gets darker through an inverse relationship the higher the value.  
**Default Value:** 1.5

**`"3D_alpha_multiplier": <float>`**: Modifies the alpha of the 3D layers. Positive integers only >= 1. The higher the number goes, the more transparent the layers get with an inverse relationship.  
**Default Value:** 0.5

**`"3D_alpha_falloff": <float>`**: Modifies the alpha of the 3D layers, becoming increasingly transparent for each consecutive layer. Negative values decrease transparency instead. When overflow occurs, the pattern repeats.  
**Default Value:** 3

**`"3D_override_color": <tuple (int, int, int, int)>` (Optional)**: The 3D layers no longer focus on the main color and instead focus on this RGBA value. Unlike other color objects, this doesn't support a pulse or dynamic colors.

## The Color Object
This section goes over all of the attributes of the color object. Colors are their own object in JSON and have their own specific set of attributes. However, for certain attributes that may use color objects, there may be more or fewer attributes of the color object. Any exceptions will be noted in the attribute when necessary. 

**`"dynamic": <boolean>`**: Determines whether color is affected by hue options. If true, the `"value"` tag is ignored. However the `"pulse"` tag is not, so color can be affected by hue and pulse at the same time.  
**Default Value:** false

**`"dynamic_darkness": <float>`**: Modifies the darkness of the color if `"dynamic"` is set to true. This tag is ignored if `"dynamic"` is false. This value exhibits similar behavior to `"3D_darken_multiplier"`.  
**Default Value:** 1.0

**`"dynamic_offset": <boolean>`**: Enables dynamic offset. This tag is ignored if `"dynamic"` is false. _It is discouraged to use this attribute because it's behavior is undefined and unpredictable._  
**Default Value:** false

**`"offset": <float>`**: `"dynamic_offset"` value. This tag is ignored if `"dynamic"` is false. _It is discouraged to use this attribute because it's behavior is undefined and unpredictable._  
**Default Value:** 0

**`"hue_shift": <float>`**: How much the dynamic color is offset from the global hue pulse value. This tag is ignored if `"dynamic"` is false. Like with `"hue_min"` and `"hue_max"`, keep the values between 0 and 360.  
**Default Value:** 0

**`"value": <tuple (int, int, int, int)>`**: The per-channel RGBA values on static colors. Accepts integers only between 0 and 255. Any values outside this range are clamped.  
**Default Value:** [0, 0, 0, 0] (Black Transparent)

**`"pulse": <tuple (int, int, int, int)>`**: The per-channel RGBA pulse factors. Each value is first multiplied by the current pulse value, then added the respective value channel. Accepts integers from -255 to 255. Any values outside this range are clamped.  
**Default Value:** [0, 0, 0, 0] (No Pulse)
