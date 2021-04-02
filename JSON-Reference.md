# JSON Reference

JSON files are used to control the styles of levels. They define the colors and animations of a level. They can also be exchanged on the fly while a level is running. In the future, styles will be controlled by the Lua engine which will allow for more precise style control, but if a level only needs one or a few styles, using JSON styles can be easier and simpler.


Below is a sample JSON file that contains comments describing every possible tag (including some weird ones that are leftovers from older OH versions):
```jsonc
{
	/*
	 * Style data id. This id can be used in level JSON files and Lua scripts to set or change the visual style of a level.
	 */

	"id": "jsonreference",

	/*
	 * Hue options. Continuously changes the hue of the level colors.
	 * (HSV encoding control.)
	 * If the actual hue value goes above 360 or below 0, it will be red.
	 */

	"hue_min": 0,
	// [float] Minimum hue value. 0 is equivalent to 360 in terms of color. When starting a level or changing styles, the hue value is reset to this value.
	// Default value: 0

	"hue_max": 360,
	// [float] Maximum hue value. 0 is equivalent to 360 in terms of color.
	// Must be greater than "hue_min". If not, the hue value gets stuck at "hue_min" if "hue_increment" >= 0 or "hue_max" if "hue_increment" < 0.
	// Default value: 360

	"hue_ping_pong": false,
	// [bool] Does the hue cycle, or go back and forth? When graphed, does the hue follow a sawtooth pattern or triangle pattern?
	//
	// Sawtooth: false		Triangle: true
	// |    /|  /|  /		|    /\    /
	// |   / | / | /		|   /  \  /
	// |  /  |/  |/			|  /    \/
	// +--------------		+------------
	//
	// Default value: false

	"hue_increment": 0.5,
	// [float] Amount to increment/decrement the hue value each frame.
	// Default value: 0

	/* 
	 * Pulse options. Periodically affects the level's colors, brightening and darkening them over a time interval.
	 * Always follows a triangle pattern.
	 */
	
	"pulse_min": 0.0,
	// [float] Minimum pulse value. When starting a level or changing styles, the hue value is reset to this value.
	// Default value: 0
	"pulse_max": 0.0,
	// [float] Maximum pulse value.
	// Must be greater than "pulse_min". If not, the pulse value changes erratically.
	// Default value: 0
	"pulse_increment": 0.0,
	// [float] Amount to increment/decrement the pulse value each frame.
	// Default value: 0

	/*
	 * Miscellaneous level options
	 */

	"max_swap_time": 0,
	// [float] Panel color swap time. Represents the length of one period in frames.
	// i.e. setting it to 60 will swap the panels every 0.5 seconds (assuming 60 fps).
	// Set to 0 or less to disable.
	// Default value: 100
	

	/*
	 * Pseudo-3D effects.
	 * Draws extra layers above or below the main level plane
	 * All color calculations are done with the main color unless 3D_override_color is set
	 */

	"3D_depth": 15,
	// [int] Number of layers to render
	// Range: n >= 0. Values less than 0 crash the game
	// Default value: 15
	"3D_skew": 0.18,
	// [float] Skew intensity. Higher values will result in lower viewing angles.
	// This number is multiplied to the actual 3D skew value
	// Default value: 0.18
	"3D_spacing": 1.0,
	// [float] Spacing between layers
	// Default value: 1.0
	"3D_darken_multiplier": 1.5,
	// [float] Modifies the darkness of the base color
	// n <= 0 : Black
	// 0 < n < 1 : Unknown behavior
	// n = 1 : Equal to base color
	// n > 1 : As n increases, the color gets darker but with an inverse relationship
	// Default value: 1.5
	"3D_alpha_multiplier": 0.5,
	// [float] Modifies the base alpha value
	// n < 1 : Unknown behavior
	// n = 1 : Equal to base alpha
	// n > 1 : As n increases, the color gets more transparent but with an inverse relationship
	// Default value: 0.5
	"3D_alpha_falloff": 3.0,
	// [float] Successively subtracts from the alpha value as the layers get further away from the main layer
	// Negative values reverse the falloff direction
	// The alpha value will underflow/overflow so large enough values will give a repeating pattern
	// Default value: 3.0
	"3D_pulse_min": 0.0,
	// [float] Actual 3D pulse min value
	// Values below 0 stretch the polygon vertically and render layers in the opposite direction
	// Default value: 0.0
	"3D_pulse_max": 3.2,
	// [float] Actual 3D pulse max value
	// Higher values result in lower viewing angles
	// Must be greater than "3D_pulse_min".
	// If not, the hue value gets stuck at "3D_pulse_min" if "3D_pulse_speed" >= 0 or "3D_pulse_max" if "3D_pulse_speed" < 0.
	// Default value: 3.2
	"3D_pulse_speed": 0.01,
	// [float] Amount to increment/decrement the 3D pulse value each frame
	// Default value: 0.01
	"3D_perspective_multiplier": 1.0,
	// [float] The "3D_spacing" gets multiplied by this value
	// Default value: 1.0
	"3D_override_color": [0, 0, 0, 0],
	// [tuple <int, int, int, int>] Overrides the main color for use with the 3D layers
	// Can only be a tuple. Does not support hue or pulse settings
	// Range 0 <= n <= 255. Values outside of the range are constrained into the range.
	// Default value: NULL (tag is omitted)
	
	/*
	 * Colors
	 */
	
	// Main color. Determines the color of normal/curving walls and the polygon outline.
	"main": {
		"dynamic": false,
		// [bool] Determines whether color is affected by hue options.
		// If true, the "value" tag is ignored. However the "pulse" tag is not, so a color can be affected by hue and pulse at the same time
		// Default value: false
		"dynamic_darkness": 1.0,
		// [float] Modifies the darkness of a color if "dynamic" is set to true. This tag is ignored if "dynamic" is false.
		// Similar behavior to "3D_darken_multiplier"
		// Default value: 1.0
		"dynamic_offset": false,
		// [bool] Enables dynamic offset. This tag is ignored if "dynamic" is false.
		// Its use is discouraged. More info below.
		// Default value: false
		"offset": 0.0,
		// [float] "dynamic_offset" value. This tag is ignored if "dynamic" is false.
		// Its use is discouraged. More info below.
		// Default value: 0.0
		"value": [0, 0, 0, 0],
		// [tuple <int, int, int, int>] Per-channel RGBA values.
		// Values above 255 or below 0 will be constrained to 255 and 0, respectively.
		// Range 0 <= n <= 255. Values outside of the range are constrained into the range.
		// Default value: [0, 0, 0, 0]
		"pulse": [0, 0, 0, 0]
		// [tuple <int, int, int, int>] Per-channel RGBA pulse factors.
		// Each value is first multiplied by the current pulse value, then added the respective value channel.
		// Note that this tuple's values doesn't have range limits like the color channels.
		// Default value: [0, 0, 0, 0]
	},

	// Center polygon fill color
	// Can be set to one of four values:
	"cap_color": {"legacy": true, "index": 0},
	/*
	 * "cap_color": "main",
	 * Sets the fill color equal to the "main" color.
	 */
	
	/*
	 * "cap_color": "main_darkened",
	 * Sets the fill color equal to the "main" color but darker.
	 */
	
	/*
	 * "cap_color": {"legacy": true, "index": 0},
	 * Sets the fill color equal to one of the panel colors by index.
	 * If "cap_color" is omitted, the whole tag defaults to {"legacy": true, "index": 0}
	 * The default value for "legacy" is true. The default value for "index" is 0
	 * If "legacy" is false, "index" is ignored
	 * "index" starts at 0. If index is greater than SIDES - 1, it loops back around, as if starting at 0 again.
	 */
	
	/*
	 * "cap_color": {
	 *		"legacy": false,
	 *		"dynamic": true, 
	 *		"dynamic_darkness": 1.0
	 *		"value": [0, 0, 0, 0],
	 *		"pulse": [0, 0, 0, 0]
	 *	}
	 * Exactly the same format as described in the main color except that "legacy" must be set to false.
	 * All default values are the same as described above.
	 */

	// Background colors. Tags and default values defined as above for each color.
	// Colors are applied in sequential order to panels starting from panel 0
	// Pattern repeats once end of list is reached
	// If there are more colors than sides, the leftover colors are discarded
	"colors":
	[
		{
			"dynamic": false,
			"dynamic_darkness": 0.0,
			"value": [0, 0, 0, 0],
			"pulse": [0, 0, 0, 0]
		},
		{
			"dynamic": false,
			"dynamic_darkness": 0.0,
			"value": [0, 0, 0, 0],
			"pulse": [0, 0, 0, 0]
		}
		// etc...
	]
}


/*
 * Other notes:
 * All tags that are unused can be omitted. They will be set to their default values which shouldn't affect anything
 *
 * There used to be a boolean "main" tag for colors but it has been silently depreciated and is not needed.
 *
 * Colors have boolean "dynamic_offset" and floating point "offset" values that can be used to modify colors when "dynamic" and "dynamic_offset" are set to
 * true.
 * These tags have unusual behavior and their use is discouraged.
 */
```