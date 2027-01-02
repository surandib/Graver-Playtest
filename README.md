# Graver

Dig a trench, knock the dead into it and bury the whole pack. Survive ten waves and defeat the Bellkeeper. Then take your build underground or see how long you can last in **Endless Waves**.

**[Download the latest Windows playtest](https://github.com/surandib/Graver-Playtest/releases/latest/download/Graver-Windows-x64.zip)**

## Play

1. Download **Graver-Windows-x64.zip** and extract the entire ZIP into a new folder. GitHub’s automatic source archives contain only this guide.
2. Open **Graver.exe**. Keep the `Engine` and `Graver` folders next to it.
3. Select **Play** for the full campaign. To try a different class, choose **Loadout** before you start.

## Campaign

**Graveyard → Abandoned Mine → Catacombs**

Defeat the Bellkeeper and choose **Enter Mine**. After the Hollow Miner, choose **Enter Catacombs**. A hidden route can take you even farther. No special launch options are needed.

If you have a saved chapter, **Continue Mine** also includes the full campaign. The Catacombs and hidden route are bonus encounters. Your mine victory stands even if you fall there.

Requires Windows x64 and a DirectX 12 GPU with Shader Model 6. If Windows reports a missing Visual C++ runtime, run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` from the extracted folder.

| Action | Keyboard and mouse | Controller |
|---|---|---|
| Dash and dig | Left Shift | B |
| Bury an open trench | E or right click | Y |
| Swing or hold for an overhead finish | Left click | X |
| Roll | Space | LB |
| Jump | Left Ctrl | A |
| Class skill | R | D-pad up |
| Use a relic | V | D-pad down |
| Aim with a full lantern, release to shoot | Hold C | Hold LT |
| Quake | Q | RT |
| Browse upgrades at a shrine | Mouse wheel or left/right arrows | D-pad left/right |
| Buy an upgrade | F | RB |

Move with WASD and look with the mouse. Press Esc to pause. Use the arrow keys and Enter or the D-pad and A in menus.

## First night

You start with two digging charges. Spend a token at the owl for a third. Bury ten enemies in one chain to get a charge back. When you run out, try rolling through a hit and swinging while your lantern glows blue.

From wave 2, dig through the violet rune to learn Quake. On wave 4, choose the Drowned Path or the Bone Gate. You can also ignore both.

After beating the Bellkeeper, choose **Enter Mine** to keep fighting or **Save & Exit** to take a break. **Continue Mine** uses that save once. Confirming **New Run** discards it. Win once on each route to unlock **Enter Crypt**.

## Builds to try

Upgrades cost one token each and last for the run. Enemies keep moving while you shop.

- **Avalanche** · Pair Pile Driver with Backdraft. Dig through a group, turn around and swing to send a shockwave through the survivors.
- **Forked Lightning** · Pair Arc Shot with Soul Volley. Fire into a crowd to make lightning jump between enemies.
- **Soul Well** · Pair Undertow with Soul Reap. Bury five at once to bank a second lantern charge.

## Optional modes

To skip straight to practice or try the weekly challenge, open PowerShell in the extracted folder containing **Graver.exe** and run one of these commands.

| Mode | Command |
|---|---|
| Mine practice with the extended route available | `.\Graver.exe -MinePreview -CityPreview` |
| Weekly Expedition with a local best time | `.\Graver.exe -ExpeditionPreview` |

Select **Play Mine** for practice or the weekly challenge. Practice and the weekly challenge award no campaign progress. Your loadout and options are shared with normal play.

## Help us playtest

Which wave did you reach? What caught you off guard? If you ran into a bug, include the wave and what you were doing just before it happened.
