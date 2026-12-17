# DIY Bluetooth Head Tracker for Sim2RC

Use a **Seeed Studio XIAO nRF52840 Sense** as a Bluetooth head tracker for an FPV car camera gimbal. The tracker sends head movement to Sim2RC, and Sim2RC maps it to spare RC channels. Pair the tracker in the Sim2RC dashboard, not in your phone's Bluetooth settings.

## What you need

- A **XIAO nRF52840 Sense** (also called XIAO BLE Sense). Choose the **Sense** version; the standard board lacks the motion sensor.
- A USB-C data cable and a computer to flash the tracker.
- A Sim2RC device running a **3.1 build with Bluetooth head tracking enabled**. The public 3.0 beta does not include this feature. See [Sim2RC firmware downloads](https://www.sim2rc.com/firmware) for public releases.
- A camera gimbal or pan/tilt servos connected to your car's RC setup, with spare output channels available. Connect and check the gimbal separately before mapping head tracking.

## 1. Flash the tracker

1. Download [`ht_xiao-ble_2.7.0.uf2`](https://github.com/ysoldak/HeadTracker/releases/download/2.7.0/ht_xiao-ble_2.7.0.uf2), the upstream firmware for this board. No custom build is needed for these instructions.
2. Connect the XIAO to your computer and double-press the small **RST** button next to the USB-C port. A drive called **XIAO-SENSE** should appear.
3. Copy the `.uf2` file to that drive. The drive disappears when flashing completes and the board reboots.
4. Mount the tracker firmly on your goggles or head strap. On first boot after flashing, set it down on a desk and leave it still for about a minute so the gyro can calibrate. Bluetooth mode is the default; leave **D8** disconnected from **GND**.

## 2. Connect in Sim2RC

1. Power on Sim2RC and the tracker. Join the Sim2RC Wi-Fi network and open [`http://10.0.0.1`](http://10.0.0.1) in your browser.
2. In **Head tracker**, enable **Bluetooth**, then click **Search for trackers**.
3. Find your tracker (the default name is **Hello**) and click **Connect**. If several trackers are nearby, check the address or power on only the one you want to pair.
4. Wait for **Connected**, then move your head to confirm that the live channel bars respond. Look straight ahead and click **Center orientation** if shown. You can also double-tap the tracker itself to recenter. The saved tracker reconnects automatically while Bluetooth is enabled.

## 3. Map your gimbal channels

1. Open **Channels** and enable **Advanced mapping**.
2. On a spare **output** channel for each gimbal axis, select **Axis**. Set **Up side** to the corresponding **Head tracker CH** and leave **Down side** set to **None**. The default tracker uses **Head tracker CH1–CH3** for its three axes. Move one axis at a time to see which input moves; the input number does not have to match the gimbal's output channel number.
3. With drive disabled, verify the channel directions and travel before driving. Start with a small range so the gimbal cannot hit its stops. Leave steering and throttle on their existing inputs. Channel assignments are saved per model.

If you can't find the tracker, check that it isn't connected to another radio or phone app and that **D8** is not grounded. If there's no **Head tracker** card or Bluetooth shows **Unavailable**, check your Sim2RC build. If **Connected** appears but the gimbal doesn't move, check the live input bars, the channel mapping and the gimbal's wiring.

## Credits and license

This repository is a documentation fork of the [Zero Configuration Head Tracker by ysoldak](https://github.com/ysoldak/HeadTracker), built with [TinyGo](https://tinygo.org/). The tracker firmware and its [Unlicense](LICENSE) are unchanged by this guide.
