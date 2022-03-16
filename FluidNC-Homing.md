<!-- 220316_1446: this is a prototype page using links to config.yaml-Reference -->
# FluidNC Limit Switch and Homing Setup

## Overview

The setup of limit switches in FluidNC is very flexible. This allows it to be feature rich while using a low number of the ESP32's limited number of input pins. It supports basic axes as well as ganged axes with squaring. Most configuration keys are found in the [**homing:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-homing) and [**motor:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-motor01) sections of the config.yaml file.

An IO pin (configuration items ending **_pin**) can only be used once. You can use parallel or series wiring for multiple limit switches, but you can never assign the input to more than one ESP32 pin in your config file.

## Setting Up Homing

Even if an axis has more than one motor (ganged), it still homes towards one end and at a specific speed. When it hits something, hopefully a limit switch, it backs up, then moves back to the switch to touch it at a slower speed to determine the location accurately.

The config.yaml allows you to separately define each of 2 motors on an axis.

First you should decide if you will be using [**hard_limits:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-hard_limits), [**soft_limits:**](), or both. HereIsHowYouDecideXX.

To determine the direction the axis homes in, configure [**positive_direction:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-positive_direction). Then assign an ESP32 pin to your homing limit switch with [**limit_neg_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_neg_pin) or [**limit_pos_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_pos_pin). 

If you have limit switches at each end of travel and want to wire them both to one pin you use [**limit_all_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_all_pin), but this cannot be used with [**limit_neg_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_neg_pin) or [**limit_pos_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_pos_pin).

There are two speeds at which homing occurs, an initial faster speed to cover distance quickly and then a slower speed for more accuracy. The faster speed is set with [**seek_mm_per_min:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-seek_mm_per_min), and the slower with [**feed_mm_per_min:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-feed_mm_per_min). 

The distance traveled before homing is abandoned is configured with [**feed_scaler:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-feed_scaler) and [**seek_scaler:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-seek_scaler). These are percentages that are multiplied by [**pulloff_mm:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-pulloff_mm) and [**max_travel_mm:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-max_travel_mm) respectively. The defaults are `1.100`, multiplied by a **feed_scaler** setting of `500.000` would produce a maximum homing motion of 550.000 mm.

Now set the distance the carriage will back off from the limit switch after it touches with [**pulloff_mm:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-pulloff_mm). Considerations here are considerationOneXX and considerationTwoXX. When debugging a unit, a higher setting can make problems more obvious.

Decide the order in which your axes home by setting the [**cycle:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-cycle) value for each axis. Homing occurs from the lowest value to the highest.

Lastly decide whether to enforce homing at every whenXX by setting [**must_home:**]().

<!-- This needs an introduction as to what it is, why I would be interested. 220316_1431 sb -->
**Note:** For a deeper explanation of machine space setup, [see this page](https://github.com/bdring/FluidNC/wiki/Machine-Space-and-Homing).


## Testing

You can view the limit switch status in real time by sending the `$limits` command. The status of the limit switches will be actively displayed on the serial console. Touching limit switches will be shown in the reporting. It uses lower case for motor0, and upper case for motor1. If you have a **limit_all_pin** set, the limit switch should report for both `PosLimitPins` and `NegLimitPins`. Send `!` to exit this mode and return to normal control mode (it can take a few seconds to react to the `!` character and stop).

It will look like this:

```
$limits
Homing Axes: xyz
Limit  Axes: xyz
  PosLimitPins NegLimitPins
: x            x
: x     X
```
Here is one with explanations added:
```
$limits                       (The command to start the reporting)
Homing Axes: xyz              (Your config file has a homing section for motors x,y, & z)
Limit  Axes: xyz              (Axes x,y, & z have limit switch pins defined in the config file)
  PosLimitPins NegLimitPins   (A header for the reporting below it)
: x            x              (motor0 has a positive x and negative x switch active. Could be an all switch)
: x     X                     (motor0 and motor1 have positive switches active, motor1 shown in uppercase)
:                             (No switches active)
!                             (The command to stop the recording)
```

## Axis Squaring

Ganged axis squaring uses a limit switch at the home end of travel of each rail to make sure the axis is squared during homing. It requires two motors and a separate homing limit switch for each side. If it sees `motor0`, `motor1`, and [**limit_neg_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_neg_pin) (or [**limit_pos_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_pos_pin)) in the config file, squaring will be used. This allows using a stress free method. This means no side will move without the other if it does not have to. If your axis starts out square, it will never be pulled out of square (stressed) during the squaring.

The above method assumes your limit switches are mounted so that they both touch when the axes are square to each other, which is definitely the ideal setup. If this is not the case, you can use the **pulloff_mm** settings in the `axes/[x|y|z|a|b|c]/motor[0|1]` section of the config file to compensate. The value is the amount the motor reverses after touching the switch, so by using different values for each motor, you can compensate for out of square limit switches.

### Examples

These examples assume [**positive_direction:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-positive_direction) is set to `true`.

#### Single Motor Axes

- One switch on the homed direction side uses the [**limit_pos_pin:**](https://github.com/Longus/FluidNC/wiki/config.yaml-Reference#user-content-limit_pos_pin) as homing takes place from lower to higher numbers, in the positive direction:
<!-- With 'positive_direction: true' should this be 'limit_pos_pin'? 220316_1346: SB changed below from limit_neg_pin to limit_pos_pin -->
```yaml
x:
  motor0:
    limit_pos_pin: gpio:2
```

- One switch for each the positive and negative end:
<!-- Is this correct that both are the same gpio:2 pin?  220316_1348: SB changed 'limit_pos_pin: gpio:2' to 'limit_pos_pin: gpio:3'  -->
```yaml
x:
  motor0:
    limit_neg_pin: gpio:2
    limit_pos_pin: gpio:3
```

#### Ganged Motor Axes

- Two independent switches on the homed end of each side:
<!-- with 'positive_direction: true' should these be 'limit_pos_pin'? -->
```yaml
x:
  motor0:
      limit_neg_pin: gpio:2
  motor1:
      limit_neg_pin: gpio:3
```
- Four independent switches:
```yaml
x:
  motor0:
      limit_neg_pin: gpio:2
      limit_pos_pin: gpio:3
  motor1:
      limit_neg_pin: gpio:4
      limit_pos_pin: gpio:5
```

- One side with a **limit_all_pin** switch and the other with **limit_pos_pin**, **limit_neg_pin** or both:

```yaml
x:
  motor0:
      limit_all_pin: gpio:2
  motor1:
      limit_neg_pin: gpio:4
      limit_pos_pin: gpio:5
```

### Ganged Motors with One Switch Input

This configuration is not allowed in FluidNC. We use a stress free squaring method that requires separate switch inputs for each axis. With stress free squaring, if the axis starts out square, homing will never move it out of square.

## Trouble Shooting

<!-- I would appreciate a pointer here to learn more about using pull up or pull down resistors. I've asked the internet and pretty much found I'm too naive to find an answer I can understand...🤷️ -->
If you get strange behavior, you might need pull up or pull down resistors. External ones in the 3k-10k range work well. You can also apply ESP32 ones to many pins in firmware with the **:pu** or **:pd** [pin attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes). It is a good practice to put these in your config file even if you have external ones, so people reading your file will know.

