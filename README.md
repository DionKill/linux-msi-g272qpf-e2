# What is going on?

This monitor unfortunately says it supports 1440P, 10bit colors and 180Hz refresh rate, but in reality not all of them are available at the same time due to limited bandwidth of the DP 1.4/HBR2 standard for DisplayPort. This means that in normal conditions only 6bit colors are available, and on Windows it's even worse because there is no RGB support either.

## Fix on Windows
To fix this on Windows, make your timings like this on Nvidia Control Panel or Custom Resolution Utility: <img width="540" height="540" alt="immagine" src="https://github.com/user-attachments/assets/59ef5cd7-8a95-487c-9ca7-84e93428515a" />

[Original post](https://forum-en.msi.com/index.php?threads/msi-g272qpf-e2-monitor-no-rgb-only-ycbcr-at-180hz.403336/).

## Fix on Linux
Copy your existing EDID
```bash
cat /sys/class/drm/card1-DP-1/edid | edid-decode > edid.bin
```

Then, either you modify it as it shows in the above screen, or you can use the one I'm providing in the repo.

Copy it here:
```bash
sudo cp ~/Downloads/G272QPF-E2.bin /usr/lib/firmware/edid/edid-mod.bin
```

Then, modify your boot config. On grub, you can modify it at boot by pressing ESC and then modify your option by pressing E.

In Limine: `sudo nano /etc/default/limine`

Either way, modify the config so that you have this line after quiet:
```bash
drm.edid_firmware=DP-1:edid/edid-mod.bin
```
You should be done tbh
