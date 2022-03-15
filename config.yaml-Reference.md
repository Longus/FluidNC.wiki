## Contents:
- [name:](#user-content-name)
- [board:](#user-content-board)
- [stepping:](#user-content-stepping)
	- [engine:](#user-content-engine)
	- [idle_ms:](#user-content-idle_ms)
	- [pulse_us:](#user-content-pulse_us)
	- [dir_delay_us:](#user-content-dir_delay_us)
	- [disable_delay_us:](#user-content-disable_delay_us)
- [axes:](#user-content-axes)
	- [shared_stepper_disable_pin:](#user-content-shared_stepper_disable_pin)
	- [[x|y|z|a|b|c]:](#user-content-xyzabc)
		- [steps_per_mm:](#user-content-steps_per_mm)
		- [max_rate_mm_per_min:](#user-content-max_rate_mm_per_min)
		- [acceleration_mm_per_sec2:](#user-content-acceleration_mm_per_sec2)
		- [max_travel_mm:](#user-content-max_travel_mm)
		- [homing:](#user-content-homing)
			- [cycle:](#user-content-cycle)
			- [allow_single_axis](#user-content-allow_single_axis)
			- [positive_direction:](#user-content-positive_direction)
			- [mpos_mm:](#user-content-mpos_mm)
			- [seek_mm_per_min:](#user-content-seek_mm_per_min)
			- [seek_scaler:](#user-content-seek_scaler)
			- [feed_mm_per_min:](#user-content-feed_mm_per_min)
			- [feed_scaler:](#user-content-feed_scaler)
			- [settle_ms:](#user-content-settle_ms)
		- [motor[0|1]:](#user-content-motor01)
			- [limit_neg_pin:](#user-content-limit_neg_pin)
			- [limit_pos_pin:](#user-content-limit_pos_pin)
			- [limit_all_pin:](#user-content-limit_all_pin)
			- [hard_limits:](#user-content-hard_limits)
			- [pulloff_mm:](#user-content-pulloff_mm)
			- [stepstick:](#user-content-stepstick)
				- [step_pin:](#user-content-step_pin)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
				- [ms1_pin:](#user-content-ms1_pin)
				- [ms2_pin:](#user-content-ms2_pin)
				- [ms3_pin:](#user-content-ms3_pin)
				- [reset_pin:](#user-content-reset_pin)
- [spi:](#user-content-spi)
	- [**cs_pin**](#user-content-cs_pin)
	- [**card_detect_pin**](#user-content-card_detect_pin)
- [sdcard:](#user-content-sdcard)
	- [**cs_pin:**](#user-content-cs_pin)
	- [**card_detect_pin:**](#user-content-card_detect_pin)
- [coolant:](#user-content-coolant)
	- [**flood_pin:**](#user-content-flood_pin)
	- [**mist_pin:**](#user-content-mist_pin)
- [probe:](#user-content-probe)
	- [**probe_pin:**](#user-content-probe_pin)
- [PWM:](#user-content-pwm)
	- [**pwm_hz:**](#user-content-pwm_hz)
	- [**output_pin:**](#user-content-output_pin)
	- [**enable_pin:**](#user-content-enable_pin)
	- [**direction_pin:**](#user-content-direction_pin)
	- [**disable_with_s0:**](#user-content-disable_with_s0)
	- [**s0_with_disable:**](#user-content-s0_with_disable)
	- [**spinup_ms:**](#user-content-spinup_ms)
	- [**spindown_ms:**](#user-content-spindown_ms)
	- [**tool_num:**](#user-content-tool_num)
	- [**speed_map:**](#user-content-speed_map)




## Details:

### name:
Type: [String](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-string)  
Range: ✪character limit?  
Default: `Null`  
Interactions: None  
Details: Descriptive text such as "ESP32 Dev Controller V4".

### board:  
Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-board)  
Range: ✪character limit?  
Default: `Null`  
Interactions: None  
Details: Descriptive text such as "ESP32 Dev Controller V4".

### stepping:

- **engine:**<a id="user-content-engine">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: [RMT | I2S_static | I2S_STREAM]  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **idle_ms:**<a id="user-content-idle_ms">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **pulse_us:**<a id="user-content-pulse_us">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **dir_delay_us:**<a id="user-content-dir_delay_us">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **disable_delay_us:**<a id="user-content-disable_delay_us">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪


### axes:

- **shared_stepper_disable_pin:**<a id="user-content-shared_stepper_disable_pin">
Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
Range: ✪  
Default: `✪`  
Interactions: ✪  
Details: ✪

- **[x|y|z|a|b|c]:**<a id="user-content-xyzabc">

	- [**steps_per_mm:**]<a id="user-content-steps_per_mm">
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: ✪  
		Interactions: ✪  
		Details: ✪

	- [**max_rate_mm_per_min:**]<a id="user-content-max_rate_mm_per_min">
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: ✪  
		Interactions: ✪  
		Details: ✪

	- [**acceleration_mm_per_sec2:**]<a id="user-content-acceleration_mm_per_sec2">
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: ✪  
		Interactions: ✪  
		Details: ✪

	- [**max_travel_mm:**]<a id="user-content-max_travel_mm">
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: ✪  
		Interactions: ✪  
		Details: ✪

	- **homing:**<a id="user-content-homing">  

		- **cycle:**<a id="user-content-cycle">  
			Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-cycle)  
			Range: -1 to 6  
			Default: `-1`  
			Interactions: multi-axis homing cannot be used with CoreXY, because 2 motors are used for each axis move.  
			Details: A setting of 1 or greater enables the axis for homing with `$H`. Anything lower than 1 will be an inactive cycle and no homing will occur for that axis.  
			Homing cycles allow you to home axes sequentially or group a few axes into a single cycle for multi-axis homing. Assign the same number to multiple axes to home them in the same cycle.  
			Typically you would put the Z axis on `cycle: 1` and the other axes on higher cycles.

		- **allow_single_axis:**<a id="user-content-allow_single_axis">  
			Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)  
			Default: `true`  
			Details: Allows single axis homing for the axis (example: `$HX` to home the X axis).  
			Set to false if you do not have limits switches, or to block the command. You might want to block it because a single axis home unlocks the machine even though other axes may not be homed. Soft limits are only accurate on homed axes and will not protect a machine that has not homed all axes.

		- **positive_direction:**<a id="user-content-positive_direction">  
			Type: Boolean  
			Default: `true`  
			Details: Controls the direction in which the axis moves when homing. true will home in the positive direction, where positive means moving towards a higher position value.

		- **mpos_mm:**<a id="user-content-mpos_mm">  
			Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-float)  
			Range: ✪  
			Default: `0.000`  
			Details: Sets the machine position after homing and limit switch pulloff in millimeters. If you want the machine position to be zero at the limit switch, set this to zero. Keep in mind the homing direction and the **pulloff_mm** values when you choose this number.

		- **seek_mm_per_min**<a id="user-content-seek_mm_per_min">  
			Type: Float  
			Range: greater than 0.000, workable values are generally 200.000 — 800.000  
			Default: 200.000  
			Details: Usually a faster rate to do the initial seeking of the limit switch.

		- **seek_scaler**<a id="user-content-seek_scaler">  
			Type: Float  
			Range: ✪, workable value is slightly higher than 1  
			Default: 1.100  
			Details: Sets how far the machine will move to try to find the limit switch. It is multiplied by the [**max_travel_mm**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#axis-letter-level-config) of the axis. For example, where **seek_scaler** is 1.100, and **max_travel_mm** is 500.000, the controller will give up after moving 550.000 mm.

		- **feed_mm_per_min**<a id="user-content-feed_mm_per_min">  
			Type: Float  
			Range: ✪, workable values are generally 50.000 — 100.000  
			Default: 50.000  
			Details: Usually a slower rate when in close proximity to the limit switch, to do the pulloff and second touch.

		- **feed_scaler**<a id="user-content-feed_scaler">  
			Type: Float  
			Range: ✪, workable value is slightly higher than 1  
			Default: 1.100  
			Details: Sets how far the machine will move to try to find the limit switch in the slower feed phase of homing. It is multiplied by the **pulloff_mm** of the axis. For example, where **feed_scaler** is 1.100, and **pulloff_mm** is 3.000, the controller will give up after moving 3.300 mm.

		- **settle_ms**<a id="user-content-settle_ms">  
			Type: [32-bit Unsigned Integer](https://en.wikipedia.org/wiki/4,294,967,295#In_computing)  
			Range: ✪, workable values are generally 250 — 500  
			Default: 250  
			Details: Sets the amount of time (in milliseconds) the machine will pause between moves to allow the machine to settle.

	- **motor[0|1]:**<a id="user-content-motor01">
		- **limit_neg_pin**<a id="user-content-limit_neg_pin">  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: NO_PIN  
			Interactions: Cannot be used with the **limit_all_pin**  
			Details: Pin used for the limit switch at the negative end of travel.  

		- **limit_pos_pin**<a id="user-content-limit_pos_pin">  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: NO_PIN  
			Interactions: Cannot be used with the **limit_all_pin**.
			Details: Pin used for the limit switch at the positive end of travel.  

		- **limit_all_pin**<a id="user-content-limit_all_pin">  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: NO_PIN  
			Interactions: Cannot be used with **limit_neg_pin** or **limit_pos_pin**.  
			Details: Used when you have 2 limit switches, one at each end of travel, wired to one input pin.  
			The drawback to this configuration is that if a limit switch is activated before homing, the controller does not know at which end of travel the activated limit switch is located. Since it could be either end, it cannot know which direction is appropriate, so it cannot pull off. You must do pull off manually.  

		- **hard_limits**<a id="user-content-hard_limits">  
			Type: Boolean  
			Default: false  
			Details: Enables the use of limit switches to stop the motor when you get to the end of travel. It only works if you have a limit switch at each end. When a limit switch is touched, motion is stopped in a rapid uncontrolled manner, an alarm is given, accurate position is lost, and you must re-home.  
			Since they are controlled by limit switches this is defined at the same level as the limit switches, in the `axes/[x|y|z|a|b|c]/motor[0|1]` section.

		- **pulloff_mm**<a id="user-content-pulloff_mm">  
			Type: Float  
			Range: ✪  
			Default: 1.000  
			Details: Sets how many millimeters the motor will back off of the limit switch after touching. If you have a 2 motor ganged axis and your limit switches are not accurately aligned, you can give each axis a slightly different value.

		- **stepstick:**<a id="user-content-stepstick">  

			- **step_pin:**<a id="user-content-step_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **direction_pin:**<a id="user-content-direction_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **disable_pin:**<a id="user-content-disable_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **ms1_pin:**<a id="user-content-ms1_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **ms2_pin:**<a id="user-content-ms2_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **ms3_pin:**<a id="user-content-ms3_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪

			- **reset_pin:**<a id="user-content-reset_pin">  
				Type: ✪  
				Range: ✪  
				Default: ✪  
				Interactions: ✪  
				Details: ✪


### spi:
- **miso_pin:**
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **mosi_pin:**
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- **sck_pin:**
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### sdcard:

- **cs_pin:**<a id="user-content-cs_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **card_detect_pin:**<a id="user-content-card_detect_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪


### coolant:

- **flood_pin:**<a id="user-content-flood_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **mist_pin:**<a id="user-content-mist_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪


### probe:

- **probe_pin:**<a id="user-content-probe_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪


### PWM:
- **pwm_hz:**<a id="user-content-pwm_hz">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **output_pin:**<a id="user-content-output_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **enable_pin:**<a id="user-content-enable_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **direction_pin:**<a id="user-content-direction_pin">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **disable_with_s0:**<a id="user-content-disable_with_s0">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **s0_with_disable:**<a id="user-content-s0_with_disable">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **spinup_ms:**<a id="user-content-spinup_ms">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **spindown_ms:**<a id="user-content-spindown_ms">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **tool_num:**<a id="user-content-tool_num">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪

- **speed_map:**<a id="user-content-speed_map">  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: ✪  
	Interactions: ✪  
	Details: ✪
