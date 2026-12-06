# ESP RainMaker Features Testing

**Project:** BCA152 Smart Home FreeRTOS
**Devices:** Smart Switch (ESP32 DevKit V1) and Greenhouse Sensors (ESP32-S3 N16R8)
**Tools:** ESP RainMaker phone app 3.19.0, Amazon Alexa app

This report covers the RainMaker cloud features of Chapter 9: schedules, scenes, automation and
Alexa. The device tests are in [smart-plug-testing.md](smart-plug-testing.md) and
[multisensor-testing.md](multisensor-testing.md).

I did not have to change any firmware for these features. The firmware turns on the RainMaker
schedule, scenes and timezone services, and I set the features up in the phone app.

## 0. What I tested, and why I tested it twice

I ran these tests twice.

**First round.** The schedule, scenes, Alexa and the automation all worked, but the automation
was odd. It did not trigger at "Light > 30", and it only worked when I lowered the threshold to 2.

**What I found afterwards.** My multisensor code was reading the light from the wrong pin. I had
moved the LDR to GPIO4 and the DHT11 to GPIO5, but the code still read ADC channel 4, which is
GPIO5 (the DHT11 pin). After I fixed that, the light value was also upside down (covered gave
about 75). I set `LDR_INVERTED = 1`, and found loose power wires on the LDR module. After those
fixes the LDR reads about 24 to 26 when covered and about 86 to 99 with the flashlight.

**Second round.** I also had to provision the boards again, so both devices got new node IDs.
The schedule, scene and automation pointed at the old nodes, so I deleted them, created them
again on the new nodes, and ran all the tests again. The results below are from the second round.

## 1. Schedule

**Goal:** the Smart Switch switches on by itself at a set time.

**Steps**
1. In the RainMaker app, Schedules tab, Add Schedule.
2. Chose the Plug and the action power ON.
3. Saved it, turned it on, and watched the plug, the relay and the LED on GPIO4.

| Setting | Value |
|---|---|
| Schedule name | `<name>` |
| Time | `<time, about 2 minutes ahead>` |
| Repeat | `<once / daily>` |
| Action | Plug power ON |

**What happened:** the plug switched on at the set time. The relay clicked and the LED lit.

**Plug serial monitor:** `<paste the Relay ON line>`

**Result: PASSED**

## 2. Scenes

**Goal:** one tap on a scene controls the plug.

**Steps**
1. Scenes tab, Add Scene.
2. Gave the Plug an action, saved the scene and activated it.

| Setting | Value |
|---|---|
| Scene name | `<name>` |
| Action | `<for example Plug power ON>` |

**What happened:** the plug did what the scene said.

**Result: PASSED**

## 3. Automation

**Goal:** the plug switches off when the Greenhouse Sensors report a lot of light.

| Setting | Value |
|---|---|
| Name | High Light - Plug OFF |
| Trigger | Greenhouse Sensors, light greater than **50** |
| Action | Plug power OFF |

**Steps**
1. Turned the Plug ON.
2. Kept the LDR covered (a value of about 25).
3. Shone the phone flashlight on the LDR until the value went above 50.
4. Watched the plug and its serial monitor.

**What happened:** the plug switched off a few seconds after the light value went above 50. The
relay clicked and the LED went out.

**Plug serial monitor**

```text
Received params: {"Plug":{"power":false}}
plug: Relay OFF
```

**Result: PASSED**

**About the first round.** The automation failed at "Light > 30" and only worked at "Light > 2".
The code was reading the wrong pin at that time, so the light values were not real. I think this
explains it, but I did not test the first setup again to prove it. With the sensor fixed, the
normal threshold of 50 works.

## 4. Alexa

**Goal:** Alexa finds both devices and controls the plug.

| Test | Result |
|---|---|
| Device discovery | Plug and Greenhouse Sensors are listed |
| "Alexa, turn on the plug." | The plug switched on |
| "Alexa, turn off the plug." | The plug switched off |
| Ask for the temperature | Alexa answered, about 29 °C |
| Ask for the humidity | Alexa said it is not supported |

**Why humidity is not supported.** Alexa has a humidity interface, but it has no voice commands,
so a spoken question about humidity has nothing to connect to. I also did not find a light
interface in Alexa's smart home API. The app still shows all three values.

**Plug serial monitor:** `<paste the Relay ON and Relay OFF lines from the Alexa commands>`

**Result: PASSED** for finding the devices, controlling the plug and asking the temperature.
Humidity and light are limited by Alexa, not by my firmware.

## 5. After re-provisioning (new node IDs)

When I removed a node and provisioned it again, RainMaker gave it a new node ID, and the old
settings did not follow. This is what I did:

1. Wrote down the new node IDs from the serial log (`Node ID ----- ...`) and the app's Node Details.
2. Removed the old, offline plug entry. I kept the node whose ID matches the serial log.
3. Deleted the old schedule, scene and automation, and created them again on the new nodes.
4. Ran device discovery again in the Alexa app.
5. Ran every test in this report again.

## 6. Other observations

- The DHT11 temperature was about 27 to 29 °C. In one session the humidity was about 84 to 89 %,
  which is above the 85 % warning limit, so the multisensor state machine would show WARNING.
- The serial monitor sometimes showed this warning:

  ```text
  Current time not yet available.
  Cannot report time series data.
  ```

  It appears before the clock has synced. The readings were still reported and shown in the app.
  The schedule worked, so the plug's clock was correct.

## 7. Summary

| Feature | Status | Notes |
|---|---|---|
| Alexa device discovery | Passed | Plug and Greenhouse Sensors listed |
| Alexa plug on and off | Passed | Voice commands switched the relay |
| Alexa temperature question | Passed | About 29 °C |
| Alexa humidity question | Limited | Not supported by Alexa |
| Schedule | Passed | Plug switched at the set time |
| Scenes | Passed | The scene controlled the plug |
| Automation | Passed | Light above 50 switched the plug off |
| Tests after re-provisioning | Passed | All features re-tested on the new node IDs |

## 8. Conclusion

The Smart Switch and the Greenhouse Sensors work with the RainMaker features from Chapter 9.
Schedules, scenes, the light automation and Alexa control of the plug all worked, and I tested
them again after fixing the LDR and re-provisioning the boards. Alexa can answer the temperature
but not the humidity or light, because of what Alexa supports and not because of my firmware. The
RainMaker app shows all three sensor values.