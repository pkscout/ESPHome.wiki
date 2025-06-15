# The Everything Remote
The `remote.yaml` config is to run a [a custom built remote by the folks at the Stock Pot](https://www.thestockpot.net/videos/theeverythingremote).  There's one significant enhancement in my YAML that requires a hardware mod so that you can get battery voltage and calculate a battery level.

## The Hardware Mod
The Lolin Wemos32 Lite board does not have a voltage divider, so there's no built in way to get the voltage from the battery.  To make this work, I drilled three small holes kind of in a triangle at the top of the custom PCB (where the logo and company name are).  I had a bunch of 10K resistors left from building the original project, so I used those.  If you want to drain less battery reading the voltage, you can get different resistors.  Just make sure they match.  I pushed one end of each resistor through an individual hole, then I pushed the other end of both resistors through the third hole.  I ran a wire from the positive terminal on the battery to one of the single ends, another wire from the GND pin on the Lolin board to the other single end, and then a third wire from GPIO36 (it's labeled UP on the board) to the paired ends of the two resistors.

There isn't a ton of space between the board and the battery (especially because the battery I bought is a bit thicker than the one specified for the project), so I had to do my best to route all the wires down the side, and I trimmed a bit of the inside separator structure from the bottom of the remote for good measure.  There's a tiny bow in the middle of one side of the remote, and I think I could've fixed it, but eventually you decide that 95% is close enough.

## The Config Changes
To be able to use GPIO36 at all, you need to change the YAML to use the actual Lolin32 Lite board definition instead of the generic ESP32 dev definition.
```
esp32:
  board: lolin32_lite
  framework:
    type: arduino
```

