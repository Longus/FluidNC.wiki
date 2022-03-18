## Contents:
- [name:](#user-content-name)
- [board:](#user-content-board)
- [kinematics:](https://github.com/longus/FluidNC/wiki/Kinematics)
- [stepping:](#user-content-stepping)
	- [engine:](#user-content-engine)
	- [idle_ms:](#user-content-idle_ms)
	- [pulse_us:](#user-content-pulse_us)
	- [dir_delay_us:](#user-content-dir_delay_us)
	- [disable_delay_us:](#user-content-disable_delay_us)
- [axes:](#user-content-axes)
	- [shared_stepper_disable_pin:](#user-content-shared_stepper_disable_pin)
	- [[x|y|z|a|b|c]:](#user-content-xyzabc)
		- [acceleration_mm_per_sec2:](#user-content-acceleration_mm_per_sec2)
		- [max_rate_mm_per_min:](#user-content-max_rate_mm_per_min)
		- [max_travel_mm:](#user-content-max_travel_mm)
		- [soft_limits:](#user-content-soft_limits)
		- [steps_per_mm:](#user-content-steps_per_mm)
		- [homing:](#user-content-homing)
			- [allow_single_axis:](#user-content-allow_single_axis)
			- [cycle:](#user-content-cycle)
			- [debounce_ms:](#user-content-debounce_ms)
			- [feed_mm_per_min:](#user-content-feed_mm_per_min)
			- [feed_scaler:](#user-content-feed_scaler)
			- [mpos_mm:](#user-content-mpos_mm)
			- [positive_direction:](#user-content-positive_direction)
			- [seek_mm_per_min:](#user-content-seek_mm_per_min)
			- [seek_scaler:](#user-content-seek_scaler)
			- [settle_ms:](#user-content-settle_ms)
		- [motor[0|1]:](#user-content-motor01) 
			- [hard_limits:](#user-content-hard_limits)
			- [limit_all_pin:](#user-content-limit_all_pin)
			- [limit_neg_pin:](#user-content-limit_neg_pin)
			- [limit_pos_pin:](#user-content-limit_pos_pin)
			- [null_motor:](#user-content-null_motor)
			- [pulloff_mm:](#user-content-pulloff_mm)
			- *[Stepping Option ✪]* [standard_stepper:](#user-content-standard_stepper)
				- [step_pin:](#user-content-step_pin)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
			- *[Stepping Option ✪]* [stepstick:](#user-content-stepstick)
				- [step_pin:](#user-content-step_pin)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
				- [ms1_pin:](#user-content-ms1_pin)
				- [ms2_pin:](#user-content-ms2_pin)
				- [ms3_pin:](#user-content-ms3_pin)
				- [reset_pin:](#user-content-reset_pin)
			- *[Stepping Option ✪]* [tmc_2130:](#user-content-tmc_2130)
				- [cs_pin:](#)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
				- [hold_amps:](#)
				- [homing_mode:](#)
				- [microsteps:](#)
				- [r_sense_ohms:](#)
				- [run_amps:](#)
				- [run_mode:](#)
				- [spi_index:](#)
				- [stallguard:](#)
				- [stallguard_debug:](#)
				- [step_pin:](#user-content-step_pin)
				- [toff_coolstep:](#)
				- [toff_disable:](#)
				- [toff_stealthchop:](#)
				- [use_enable:](#)
			- *[Stepping Option ✪]* [tmc_2209:](#user-content-tmc_2209)
				- [step_pin:](#user-content-step_pin)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
				- [uart:](#user-content-uart)
					- [txd_pin:](#user-content-txd_pin)
					- [rxd_pin:](#user-content-rxd_pin)
					- [rts_pin:](#user-content-rts_pin)
					- [cts_pin:](#user-content-cts_pin)
					- [baud:](#user-content-baud)
					- [mode:](#user-content-mode)
				- [r_sense_ohms:](#)
				- [run_amps:](#)
				- [hold_amps:](#)
				- [microsteps:](#)
				- [stallguard:](#)
				- [toff_disable:](#)
				- [toff_stealthchop:](#)
				- [toff_coolstep:](#)
				- [run_mode:](#)
				- [homing_mode:](#)
				- [use_enable:](#)
			- *[Stepping Option ✪]* [tmc_5160:](#user-content-tmc_5160)
				- [step_pin:](#user-content-step_pin)
				- [direction_pin:](#user-content-direction_pin)
				- [disable_pin:](#user-content-disable_pin)
				- [cs_pin:](#)
				- [spi_index:](#)
				- [r_sense_ohms:](#)
				- [run_amps:](#)
				- [hold_amps:](#)
				- [microsteps:](#)
				- [stallguard:](#)
				- [stallguard_debug:](#)
				- [toff_disable:](#)
				- [toff_stealthchop:](#)
				- [toff_coolstep:](#)
				- [run_mode:](#)
				- [homing_mode:](#)
				- [use_enable:](#)
			- *[Stepping Option ✪]* [rc_servo:](#user-content-rc_servo)
				- [output_pin:](#)
				- [pwm_hz:](#)
				- [min_pulse_us:](#)
				- [max_pulse_us:](#)
			- *[Stepping Option ✪]* [Dynamixel Servo (Protocol 2):](#)
				- [id:](#)
				- [uart:](#)
					- [txd_pin:](#)
					- [rxd_pin:](#)
					- [rts_pin:](#)
					- [baud:](#)
					- [mode:](#)
				- [count_min:](#)
				- [count_max:](#)
			- *[Stepping Option ✪]* [Dynamixel Servo:](#)
			- *[Stepping Option ✪]* [Unipolar Motors:](#)
- [i2so:](#user-content-i2so)
	- [bck_pin:](#user-content-bck_pin)
	- [data_pin:](#user-content-data_pin)
	- [ws_pin:](#user-content-ws_pin)
- [spi:](#user-content-spi)
	- [miso_pin:](#user-content-miso_pin)
	- [mosi_pin:](#user-content-mosi_pin)
	- [sck_pin:](#user-content-sck_pin)
- [sdcard:](#user-content-sdcard)
	- [card_detect_pin:](#user-content-card_detect_pin)
	- [cs_pin:](#user-content-cs_pin)
- [control:](#user-content-control)
	- [safety_door_pin:](#user-content-safety_door_pin)
	- [reset_pin:](#user-content-reset_pin)
	- [feed_hold_pin:](#user-content-feed_hold_pin)
	- [cycle_start_pin:](#user-content-cycle_start_pin)
	- [macro0_pin:](#user-content-macro0_pin)
	- [macro1_pin:](#user-content-macro1_pin)
	- [macro2_pin:](#user-content-macro2_pin)
	- [macro3_pin:](#user-content-macro3_pin)
- [coolant:](#user-content-coolant)
	- [flood_pin:](#user-content-flood_pin)
	- [mist_pin:](#user-content-mist_pin)
	- [delay_ms:](#user-content-delay_ms)
- [probe:](#user-content-probe)
	- [probe_pin:](#user-content-probe_pin)
	- [check_mode_start:](#user-content-check_mode_start)
- [macros:](#user-content-macros)
	- [startup_line0:](#user-content-startup_line0)
	- [startup_line1:](#user-content-startup_line1)
	- [macro0:](#user-content-macro0)
	- [macro1:](#user-content-macro1)
	- [macro2:](#user-content-macro2)
	- [macro3:](#user-content-macro3)
- [start:](#user-content-start)
	- [must_home:](#user-content-must_home)
- [PWM:](#user-content-pwm)
	- [direction_pin:](#user-content-direction_pin)
	- [disable_with_s0:](#user-content-disable_with_s0)
	- [enable_pin:](#user-content-enable_pin)
	- [output_pin:](#user-content-output_pin)
	- [pwm_hz:](#user-content-pwm_hz)
	- [s0_with_disable:](#user-content-s0_with_disable)
	- [speed_map:](#user-content-speed_map)
	- [spindown_ms:](#user-content-spindown_ms)
	- [spinup_ms:](#user-content-spinup_ms)
	- [tool_num:](#user-content-tool_num)




## Details:

See [FluidNC-Config-File-Overview](https://github.com/longus/FluidNC/wiki/FluidNC-Config-File-Overview)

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
See [FluidNC-Motor-Setup](https://github.com/longus/FluidNC/wiki/FluidNC-Motor-Setup)

- <a id="user-content-engine">**engine:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: [RMT | TIMED | I2S_static | I2S_STREAM]  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-idle_ms">**idle_ms:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-pulse_us">**pulse_us:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-dir_delay_us">**dir_delay_us:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-disable_delay_us">**disable_delay_us:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### axes:
See [FluidNC-Motor-Setup](https://github.com/longus/FluidNC/wiki/FluidNC-Motor-Setup)

- <a id="user-content-shared_stepper_disable_pin">**shared_stepper_disable_pin:**
Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
Range: ✪  
Default: `✪`  
Interactions: ✪  
Details: ✪

- <a id="user-content-xyzabc">**[x|y|z|a|b|c]:**

	- <a id="user-content-steps_per_mm">[**steps_per_mm:**]
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: `✪`  
		Interactions: ✪  
		Details: ✪

	- <a id="user-content-max_rate_mm_per_min">[**max_rate_mm_per_min:**]
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: `✪`  
		Interactions: ✪  
		Details: ✪

	- <a id="user-content-acceleration_mm_per_sec2">[**acceleration_mm_per_sec2:**]
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: `✪`  
		Interactions: ✪  
		Details: ✪

	- <a id="user-content-max_travel_mm">[**max_travel_mm:**]
		Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
		Range: ✪  
		Default: `✪`  
		Interactions: ✪  
		Details: ✪

	- <a id="user-content-soft_limits">[**soft_limits:**]
		Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)  
		Default: `✪`  
		Interactions: ✪  
		Details: ✪

	- <a id="user-content-homing">**homing:** (see [FluidNC Limit Switch and Homing Setup](https://github.com/longus/FluidNC/wiki/FluidNC-Homing))

		- <a id="user-content-cycle">**cycle:**  
			Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-cycle)  
			Range: -1 to 6  
			Default: `-1`  
			Interactions: multi-axis homing cannot be used with CoreXY, because 2 motors are used for each axis move.  
			Details: A setting of 1 or greater enables the axis for homing with `$H`. Anything lower than 1 will be an inactive cycle and no homing will occur for that axis.  
			Homing cycles allow you to home axes sequentially or group a few axes into a single cycle for multi-axis homing. Assign the same number to multiple axes to home them in the same cycle.  
			Typically you would put the Z axis on `cycle: 1` and the other axes on higher cycles.

		- <a id="user-content-allow_single_axis">**allow_single_axis:**  
			Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)  
			Default: `true`  
			Details: Allows single axis homing for the axis (example: `$HX` to home the X axis).  
			Set to false if you do not have limits switches, or to block the command. You might want to block it because a single axis home unlocks the machine even though other axes may not be homed. Soft limits are only accurate on homed axes and will not protect a machine that has not homed all axes.

		- <a id="user-content-positive_direction">**positive_direction:**  
			Type: Boolean  
			Default: `true`  
			Details: Controls the direction in which the axis moves when homing. true will home in the positive direction, where positive means moving towards a higher position value.

		- <a id="user-content-mpos_mm">**mpos_mm:**  
			Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-float)  
			Range: ✪  
			Default: `0.000`  
			Details: Sets the machine position after homing and limit switch pulloff in millimeters. If you want the machine position to be zero at the limit switch, set this to zero. Keep in mind the homing direction and the **pulloff_mm** values when you choose this number.

		- <a id="user-content-seek_mm_per_min">**seek_mm_per_min**  
			Type: Float  
			Range: greater than 0.000, workable values are generally 200.000 — 800.000  
			Default: `200.000`  
			Details: Usually a faster rate to do the initial seeking of the limit switch.

		- <a id="user-content-seek_scaler">**seek_scaler**  
			Type: Float  
			Range: ✪, workable value is slightly higher than 1  
			Default: `1.100`  
			Details: Sets how far the machine will move to try to find the limit switch. It is multiplied by the [**max_travel_mm**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#axis-letter-level-config) of the axis. For example, where **seek_scaler** is 1.100, and **max_travel_mm** is 500.000, the controller will give up after moving 550.000 mm.

		- <a id="user-content-feed_mm_per_min">**feed_mm_per_min**  
			Type: Float  
			Range: ✪, workable values are generally 50.000 — 100.000  
			Default: `50.000`  
			Details: Usually a slower rate when in close proximity to the limit switch, to do the pulloff and second touch.

		- <a id="user-content-feed_scaler">**feed_scaler**  
			Type: Float  
			Range: ✪, workable value is slightly higher than 1  
			Default: `1.100`  
			Details: Sets how far the machine will move to try to find the limit switch in the slower feed phase of homing. It is multiplied by the **pulloff_mm** of the axis. For example, where **feed_scaler** is 1.100, and **pulloff_mm** is 3.000, the controller will give up after moving 3.300 mm.

		- <a id="user-content-settle_ms">**settle_ms**  
			Type: [32-bit Unsigned Integer](https://en.wikipedia.org/wiki/4,294,967,295#In_computing)  
			Range: ✪, workable values are generally 250 — 500  
			Default: `250`  
			Details: Sets the amount of time (in milliseconds) the machine will pause between moves to allow the machine to settle.

	- <a id="user-content-motor01">**motor[0|1]:** (see [FluidNC-Motor-Setup](https://github.com/longus/FluidNC/wiki/FluidNC-Motor-Setup))

		- <a id="user-content-null_motor">**null_motor**  
			Type:   
			Range: ✪  
			Default:   
			Interactions:   
			Details:   

		- <a id="user-content-limit_neg_pin">**limit_neg_pin**  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: `NO_PIN`  
			Interactions: Cannot be used with the **limit_all_pin**  
			Details: Pin used for the limit switch at the negative end of travel.  

		- <a id="user-content-limit_pos_pin">**limit_pos_pin**  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: `NO_PIN`  
			Interactions: Cannot be used with the **limit_all_pin**.
			Details: Pin used for the limit switch at the positive end of travel.  

		- <a id="user-content-limit_all_pin">**limit_all_pin**  
			Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
			Range: ✪  
			Default: `NO_PIN`  
			Interactions: Cannot be used with **limit_neg_pin** or **limit_pos_pin**.  
			Details: Used when you have 2 limit switches, one at each end of travel, wired to one input pin.  
			The drawback to this configuration is that if a limit switch is activated before homing, the controller does not know at which end of travel the activated limit switch is located. Since it could be either end, it cannot know which direction is appropriate, so it cannot pull off. You must do pull off manually.  

		- <a id="user-content-hard_limits">**hard_limits**  
			Type: Boolean  
			Default: `false`  
			Details: Enables the use of limit switches to stop the motor when you get to the end of travel. It only works if you have a limit switch at each end. When a limit switch is touched, motion is stopped in a rapid uncontrolled manner, an alarm is given, accurate position is lost, and you must re-home.  
			Since they are controlled by limit switches this is defined at the same level as the limit switches, in the `axes/[x|y|z|a|b|c]/motor[0|1]` section.

		- <a id="user-content-pulloff_mm">**pulloff_mm**  
			Type: Float  
			Range: ✪  
			Default: `1.000`  
			Details: Sets how many millimeters the motor will back off of the limit switch after touching. If you have a 2 motor ganged axis and your limit switches are not accurately aligned, you can give each axis a slightly different value.

		- *[A✪ Option 1]* <a id="user-content-stepstick">**stepstick:**

			- <a id="user-content-step_pin">**step_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-direction_pin">**direction_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-disable_pin">**disable_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms1_pin">**ms1_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms2_pin">**ms2_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms3_pin">**ms3_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-reset_pin">**reset_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

		- *[A✪ Option 1]* <a id="user-content-tmc_2130">**tmc_2130:**

			- <a id="user-content-step_pin">**step_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-direction_pin">**direction_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-disable_pin">**disable_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms1_pin">**ms1_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms2_pin">**ms2_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-ms3_pin">**ms3_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪

			- <a id="user-content-reset_pin">**reset_pin:**  
				Type: ✪  
				Range: ✪  
				Default: `✪`  
				Interactions: ✪  
				Details: ✪


### spi:
See [FluidNC-Motor-Setup](https://github.com/longus/FluidNC/wiki/FluidNC-Motor-Setup)

- <a id="user-content-miso_pin">**miso_pin:**  
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-mosi_pin">**mosi_pin:**  
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-sck_pin">**sck_pin:**  
	Type: [ESP 32 Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### sdcard:
See [SD Card](https://github.com/longus/FluidNC/wiki/SD-Card)

- <a id="user-content-cs_pin">**cs_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-card_detect_pin">**card_detect_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### coolant:
See [Coolant](https://github.com/longus/FluidNC/wiki/Coolant)

- <a id="user-content-flood_pin">**flood_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-mist_pin">**mist_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### probe:
See [Probe](https://github.com/longus/FluidNC/wiki/Probe)

- <a id="user-content-probe_pin">**probe_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪


### PWM:
See [Fluid-Spindle-Setup](https://github.com/longus/FluidNC/wiki/Fluid-Spindle-Setup#pwm)

- <a id="user-content-pwm_hz">**pwm_hz:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-output_pin">**output_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-enable_pin">**enable_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-direction_pin">**direction_pin:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-disable_with_s0">**disable_with_s0:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-s0_with_disable">**s0_with_disable:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-spinup_ms">**spinup_ms:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-spindown_ms">**spindown_ms:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-tool_num">**tool_num:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪

- <a id="user-content-speed_map">**speed_map:**  
	Type: [✪](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-✪)  
	Range: ✪  
	Default: `✪`  
	Interactions: ✪  
	Details: ✪
