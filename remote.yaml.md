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

You'll note the battery level has a 1200 second update interval.  That's because I want the battery level to update when to voltage does.  So you'll see in the voltage entry that I update the battery level component any time the voltage changes.  The long update interval on the battery level is to minimum the number of times the battery level updates out of sync.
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
