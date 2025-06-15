# The Everything Remote
The [remote.yaml](https://github.com/pkscout/ESPHome/blob/main/configs/remote.yaml) config is to run a [a custom built remote by the folks at the Stock Pot](https://www.thestockpot.net/videos/theeverythingremote).  There's one significant enhancement in my YAML that requires a hardware mod so that you can get battery voltage and calculate a battery level.

## The Hardware Mod
The Lolin Wemos32 Lite board does not have a voltage divider, so there's no built in way to get the voltage from the battery.  To make this work, I drilled three small holes kind of in a triangle at the top of the custom PCB (where the logo and company name are).  I had a bunch of 10K resistors left from building the original project, so I used those.  If you want to drain less battery reading the voltage, you can get different resistors.  Just make sure they match.  I pushed one end of each resistor through an individual hole, then I pushed the other end of both resistors through the third hole.  I ran a wire from the positive terminal on the battery to one of the single ends, another wire from the GND pin on the Lolin board to the other single end, and then a third wire from GPIO36 (it's labeled UP on the board) to the paired ends of the two resistors.

There isn't a ton of space between the board and the battery (especially because the battery I bought is a bit thicker than the one specified for the project), so I had to do my best to route all the wires down the side, and I trimmed a bit of the inside separator structure from the bottom of the remote for good measure.  There's a tiny bow in the middle of one side of the remote, and I think I could've fixed it, but eventually you decide that 95% is close enough.

## The Battery Related Config Changes
To be able to use GPIO36 at all, you need to change the YAML to use the actual Lolin32 Lite board definition instead of the generic ESP32 dev definition.
```
esp32:
  board: lolin32_lite
  framework:
    type: arduino
```
Then you need to add the necessary sensors.  I wanted to be able to see the voltage as well, so there's a published voltage sensor as well as a battery level.  I want to "show my work" as it were, because this is the first time I've never worked with a voltage divider or calculating battery levels.  So there might be a better way to do this.

### Voltage
I'm using a calculation that gives you the output voltage based on the voltage on the divider side and the resistance of the resistors.
```
x * (10000 + 10000)/10000;
```
or
```
VoltageOut * (Resistor1 + Resistor2) / Resistor2
```
That's just a little algebra to get the source voltage (instead of the formula you mostly see that gives you the output voltage using the source and resistors).  If you have matched resistors, you shouldn't need to modify that formula.  The answer is the same no matter what you use in place of `10000`.
### Battery Level
I'm taking the battery voltage and converting to a percent using a `calibrate_linear` filter.  Please don't ask my why I have to use 4.14V for the max voltage on my 3.7V battery.  This still all seems a bit like dark magic to me, but what I can say is that when fully charged, the battery reports back just over 4.14V.

You'll note the battery level has a 1200 second update interval.  That's because I want the battery level to update when to voltage does.  So you'll see in the voltage entry that I update the battery level component any time the voltage changes.  The long update interval on the battery level is to minimize the number of times the battery level updates out of sync.

### Full Sensor YAML
```
sensor:
  - platform: adc
    pin: GPIO36
    name: battery voltage
    id: battvolt
    device_class: voltage
    accuracy_decimals: 1
    attenuation: auto
    update_interval: 60s
    on_value:
      then:
        - component.update: battlevel
    filters:
      - lambda: return x * (10000 + 10000)/10000;
  - platform: template
    name: battery level
    id: battlevel
    device_class: battery
    accuracy_decimals: 0
    unit_of_measurement: "%"
    update_interval: 1200s
    lambda: return id(battvolt).state;
    filters:
      - calibrate_linear:
         method: exact
         datapoints:
          - 0.00 -> 0.0
          - 3.30 -> 1.0
          - 3.39 -> 10.0
          - 3.72 -> 50.0
          - 4.05 -> 90.0
          - 4.14 -> 100.0
      - lambda: |-
          if (x <= 100) {
            return x;
          } else {
            return 100;
          }
          if (x < 0) {
            return 0;
          }
```

### Visual Example
Here's what this looks like in Home Assistant:  
<img width="328" alt="battery voltage and level" src="https://github.com/user-attachments/assets/9ef4ed67-fb29-407a-a2f1-df411533a8d1" />

## Other Changes
If you are here just to see the battery stuff, you're done.  I did make some other changes (outside button layout) that might be of interest, so I'm including some information here about them.

### Repeat on Button Hold
For most of my buttons having a long press wasn't useful, so I mostly changed all the buttons to respond on a single press and ignore anything else.  For things like Volume, I really wanted to hold the button down and have a command repeated until I released.  Here's an example of that:
```
  - platform: gpio
    pin:
      number: GPIO12
      mode:
        input: true
        pullup: true
      inverted: true
    name: vol_up
    id: vol_up
    internal: true
    on_press:
      - while:
          condition:
            binary_sensor.is_on: vol_up
          then:
            - homeassistant.event:
                event: esphome.remote_button_pressed
                data: {button: "${uname} vol_up"}
            - delay: 0.6s
```
Just a note that `${uname}` is a replacement.  I did that so I could name the remote at compile time and have all the buttons report back a unique name even across remotes (just in case I ever add another remote).

### Power Button Deepsleep
In the original project, the remote is set to sleep after 20 minutes of inactivity.  I didn't want to always wonder if the remote had gone to sleep while I'm watching a long movie, so I set it up so that the Power Button wakes the unit out of deep sleep and puts it back in deep sleep.  I added a switch that is set to `ON` at boot (and wake) and then have the Power function set that switch to off before going into deep sleep.  This all works because when you press the button to wake the remote, the ESP32 does not actually register that as a button push.
```
deep_sleep:
  id: deep_sleep_ctrl
  wakeup_pin:
    number: GPIO0
    inverted: true
    allow_other_uses: true

switch:
  - platform: template
    name: active
    id: active
    icon: mdi:remote
    optimistic: true
    restore_mode: ALWAYS_ON
    on_turn_off:
      - delay: 5s
      - deep_sleep.enter: deep_sleep_ctrl
```
With that, I can now have a Home Assistant automation that turns on my AV gear when the `active` switch goes from `OFF` to `ON` and turn off my AV gear when the `active` switch goes from `ON` to `OFF`.  An interesting side effect of this strategy is that you can turn the remote off from within Home Assistant.  I use this sometimes because I also have a soft remote defined in Home Assistant, so if I turn things off there, I can turn off the remote as well.

With my regular usage (about 3 - 4 hours a night of TV watching), I can get about six days of battery life.  It's not the two weeks mentioned in the original project, but it's a trade off I'm willing to accept to not have to wake up the remote when I want to pause something.  And now that I have a battery level, I have Home Assistant notify me when it gets to 20% so I can plug it in to charge it.  I even built [a little charging stand for it](https://learn.adafruit.com/usb-c-dock/overview) (from the Adafruit folks).