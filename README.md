# Executive Disorder

**A single-player, open-world game for Windows by SiriusLab.** Drive from Weston to Adria, chase a better lap at Ridgeway Circuit, take a boat along the coast or see the cities from the air.

## Latest download

<!-- Update this section for each release. Replace the pending line with [Download Executive Disorder for Windows](PASTE_FILE_SHARING_URL_HERE). Test the link while signed out. -->
**Version 1.20.1.01** · Windows 64-bit · Single-player

**Download pending.** The link will appear here once the upload is complete.

| File | Size |
| --- | ---: |
| `Executive-Disorder-1.20.1.01-Windows.zip` | 23.18 GB |

<details>
<summary>Verify the ZIP (optional)</summary>

Open PowerShell in the folder containing the downloaded ZIP and run

```powershell
Get-FileHash -Algorithm SHA256 ".\Executive-Disorder-1.20.1.01-Windows.zip"
```

The hash should match the value below. Uppercase and lowercase letters are equivalent. If it differs, check the version and download the archive again before opening it.

```text
028893e234537aa72be58a5aa920b5fbb5ed371baeffd8183beba633bb2952f4
```

</details>

<!-- End release details -->

[Bookmark this page](https://github.com/SiriusLab101/Executive-Disorder-Downloads) for the current download. The file host may change between releases.

[Install](#install-and-launch) · [Settings](#first-time-setup) · [Controls](#controls) · [Troubleshooting](#troubleshooting) · [Feedback](#feedback)

## Install and launch

1. Allow about **50 GB of free space** if you’re downloading and extracting on the same drive. An SSD is recommended.
2. When the link above is live, follow it to the file host and download the entire ZIP. GitHub’s **Code → Download ZIP** contains only this guide.
3. Right-click the downloaded file, choose **Extract All** and select a folder such as `C:\Games\Executive Disorder`. Let extraction finish before launching.
4. Open the extracted **Windows** folder. Double-click **Executive Disorder.exe**. Keep the `CitySample` and `Engine` folders beside it. You don’t need Unreal Editor or the Epic Games Launcher.
5. On a lower-powered laptop, try **Start in ultra low graphics.cmd** in the same folder. This starts the game at 1280 × 720 with ray tracing off and a separate graphics profile.

For future updates, extract the new version into its own folder. Keep the previous folder until you’ve checked your progress and settings in the new version.

## First-time setup

Press **Esc** to pause. On a controller, use **Menu / Options**.

- **Graphics → Preset** lets you choose Low, Medium, High, Epic or Cinematic. Try Medium first. If the game runs smoothly in Adria, try High or Epic. Cinematic is intended for photography.
- **Graphics → Resolution** changes the display resolution. Select **Apply display settings**, then **Keep changes** if the picture looks right.
- **Controls → Car Controls** lets you adjust steering. Raise **Steering gamma** above 1.00 if small inputs feel too sharp. Lower it below 1.00 for a quicker response around the centre.
- **Controls → Controller stick dead zone** helps with stick drift. Increase it just enough to stop movement when you release the stick.

## Your first trip

Open **Esc → World map**. Use **↑ / ↓** to choose a destination and **Enter** to travel. To plan your own route, click the map to set a waypoint. Right-drag to pan, scroll to zoom and press **Backspace** to clear the waypoint.

- **Weston** — Walk up to a parked car, wait for the interaction prompt and press **F**. Press **C** to try the driver’s seat view.
- **Ridgeway Circuit** — Take a car out for a timed lap. Open **Esc → Lap times** to review laps from this session.
- **Weston Regional Airport** — Approach an aircraft and press **F** to board. In a fixed-wing plane, line up with the runway, hold **Left Shift** to increase throttle and tap **S** gently to lift the nose once you’ve built up speed.
- **Adria** — Explore the streets or head for the waterfront to look for a boat.

## Controls

| On foot and in vehicles | Keyboard and mouse |
| --- | --- |
| Move / look around | W A S D / mouse |
| Sprint / jump on foot | Left Shift / Space |
| Interact, enter or exit | F |
| Switch car or aircraft camera | C |
| Pause and open settings | Esc |

| Cars and boats | Keyboard | Controller |
| --- | --- | --- |
| Accelerate | W | Right trigger |
| Brake or reverse | S | Left trigger |
| Steer | A / D | Left stick |
| Look around | Mouse | Right stick |

Use **Space** for the car’s handbrake or the boat’s brake.

| Fixed-wing aircraft | Keyboard |
| --- | --- |
| Increase / decrease throttle | Left Shift / Left Ctrl |
| Nose up / down | S / W |
| Roll left / right | A / D |
| Rudder and ground steering | Q / E |
| Wheel brakes | Space |
| Landing gear, where fitted | G |
| Extend / retract flaps | V / B |
| Nose-down / nose-up trim | J / K |
| Recover aircraft | R |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Only a README appeared | Download the game from **Latest download** above when available. |
| Missing game files or launch fails | Check that the ZIP finished downloading. Extract the whole archive again into an empty folder and launch the executable in **Windows**. |
| Windows reports a missing Visual C++ runtime | Run `Windows\Engine\Extras\Redist\en-us\vc_redist.x64.exe` from the extracted game, then try again. |
| Stuttering or low frame rate | Turn off **Hardware ray tracing** if available, lower the preset or resolution, or try the ultra-low launcher. |
| The download link has expired | Revisit this page for the latest link. If it still fails, use the feedback address below. |

## Feedback

Email **[siriuslab.info@gmail.com](mailto:siriuslab.info@gmail.com?subject=Executive%20Disorder%20feedback)** with feedback, suggestions or bug reports.

For a bug, include the game version, where you were, what you were driving or flying, what you did and what happened. For performance issues, please include your graphics card, RAM, resolution and graphics preset. A screenshot or short clip is helpful.

Thanks for playing!

**SiriusLab**
