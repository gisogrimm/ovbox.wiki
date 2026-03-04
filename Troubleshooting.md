# Troubleshooting Guide for Raspberry Pi 4B-Based OVBOX System

## I can hear the other musicians, but they can't hear me

If you can hear the other musicians, but they can't hear you, there
could be various reasons for this.

1. **Package loss:** <br/>On the 'Statistics' page, package loss is
   indicated in a matrix. If your loss as a sender is high (indicated
   in red), this might mean that your upload bandwidth is not
   sufficient. You can test your internet connection using websites
   such as https://meter.net/. Ideally, your upload and download
   bandwidth should be well above 10 MBit/s.
   
     - If your upload bandwidth is between 1 and 10 MBit/s, there are
       ways to reduce the required bandwidth. For example, you could
       send only one audio channel instead of two. If more than one
       other musician is involved, you could disable the
       "peer-to-peer" mode of the device.
     - If you are using a mobile network (although this may also occur
       with other link technologies), the Network Address Translation
       may not be symmetric. Disabling "peer-to-peer" mode will solve
       this issue.
     - If the upload bandwidth is far above 10 MBit/s but you
       experience packet loss, your internet provider might be
       restricting small messages (e.g. SFR in France). In this case,
       activate 'Use TCP tunnel to server' and disable 'Peer-to-peer'
       mode in the expert settings.

2. **Poor gain settings or disabled phantom power**<br/> If you are
   using a condenser microphone, you will probably need to activate
   the phantom power (+48V knob). If the gain is low, increase it
   using the gain rotation knobs on your audio interface until the
   level indicator flashes orange occasionally while playing. If the
   level indicator flashes red, decrease the gain.

## Checking the LEDs on Your Raspberry Pi

1. **Locating the LEDs:**
    - On the side where the network cable is connected, you should see two LEDs: one green and one orange. These LEDs should light up or blink when the device is powered on and the network cable is connected.
    - On the opposite side of the device (near the SD card slot), there is another LED that should glow red when the device is powered on. During startup, this LED may also blink green.

2. **Expected Behavior:**
    - If everything is working correctly, the green and orange LEDs on the network side should light up or blink, and the red LED on the SD card side should glow steadily or blink green during boot.

3. **Identifying Potential Issues:**
    - **If only the red LED (on the SD card side) is lit and never blinks green, blinks continuously, or does not light up at all:**
         - This could indicate that the Raspberry Pi itself is faulty. This might be due to issues like static discharge or other hardware problems.
         - Alternatively, the SD card might not be properly inserted or could be damaged.

    - **If the red LED on the SD card side lights up or blinks irregularly, but there is no activity on the network side (green/orange LEDs):**
         - This could mean that the network cable is not properly connected or is damaged on one or both ends.
         - Check the network cable connections on both the Raspberry Pi and the other connected device (e.g., router or switch).

## What to Do Next:
- **Check the Power Supply:**
   - Ensure that the Raspberry Pi is receiving sufficient power. A faulty or underpowered USB cable can cause unexpected behavior.
  
- **Inspect the SD Card:**
   - Verify that the SD card is fully inserted into the slot. If the issue persists, try using a different SD card to rule out any problems with the current one.

- **Test the Network Cable:**
   - Try using a different network cable to see if the issue is resolved. If the problem persists, check the connection on the other end of the cable (e.g., router or switch).
