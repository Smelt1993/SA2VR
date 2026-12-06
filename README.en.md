# SA2VR (Sonic Adventure 2: VR MOD)

English · [Русский](README.md)

<img width="1828" height="860" alt="SA2VR Project Logo" src="https://github.com/user-attachments/assets/a9709506-631d-460f-954a-3c5315f6da57" />

## About the mod

**SA2VR** lets you play the game in immersive **6DOF VR**. You can physically look around the characters and turn your view 360 degrees. This is especially noticeable in cutscenes.

<table>
  <tr>
    <td><img width="400" height="225" alt="Shadow and Emerald" src="https://github.com/user-attachments/assets/0060124e-bad2-472b-a90e-43bd0b88a31a" /></td>
    <td><img width="400" height="225" alt="Sonic and Shadow encounter" src="https://github.com/user-attachments/assets/38a916d3-b93b-4006-82d3-8b73edb1b0d3" /></td>
  </tr>
  <tr>
    <td><img width="400" height="225" alt="Eggman entrance" src="https://github.com/user-attachments/assets/fc88671f-617f-4e34-a0a4-38a4dfb5519a" /></td>
    <td><img width="400" height="225" alt="Shadow close-up" src="https://github.com/user-attachments/assets/97468201-90f3-4273-8512-e5ffc0b69875" /></td>
  </tr>
</table>

Gameplay feels great too. A flat GIF cannot convey the smoothness and depth of the image:

<table>
  <tr>
    <td><img width="400" height="225" alt="Eggman in the Tornado" src="https://github.com/user-attachments/assets/cd7fd513-b608-42ad-848b-d7ea1cc8196b" /></td>
    <td><img width="400" height="225" alt="Knuckles finds a relic" src="https://github.com/user-attachments/assets/a18b541d-1b59-4b94-8152-5990c951a6cf" /></td>
  </tr>
</table>

Version 1.0 is planned to include an optional first-person mode. You will be able to control movement with either the controller's D-pad or head movement in the VR headset. I am still testing controls for all main and additional characters, including Mecha Chao. I have not decided whether hand-held weapons, such as guns or swords, should be added. You can share your ideas in the project comments.

<table>
  <tr>
    <td><img width="400" height="225" alt="Bridge run" src="https://github.com/user-attachments/assets/5ac47097-871f-4400-a4ba-95839ba21c77" /></td>
    <td><img width="400" height="225" alt="Space rail" src="https://github.com/user-attachments/assets/1b9be221-9714-4d91-83d5-bad1a23834b9" /></td>
  </tr>
</table>

### 🛠 Requirements

Install [SA Mod Manager](https://github.com/X-Hax/SA-Mod-Manager) to use the mod.

On the first launch, install the mod loader:

<img width="866" height="591" alt="Install the mod loader" src="https://github.com/user-attachments/assets/f806fc44-5ad3-4c96-b1c2-6cf536ebc443" />

Extract the `Mods` folder and the other files from the archive into the folder containing `sonic2app.exe` (for example, `D:\\Program Files (x86)\\Steam\\steamapps\\common\\Sonic Adventure 2`). Restart SA Mod Manager; the mod will appear in the list. Enable it.

<img width="1162" height="536" alt="SA Mod Manager mod list" src="https://github.com/user-attachments/assets/2f4c2d95-48aa-433d-a9e3-def61c2975a5" />

<img width="862" height="592" alt="SA Mod Manager settings" src="https://github.com/user-attachments/assets/2366ee82-234c-4c7f-aeb0-ee71344359aa" />

### Display resolution and output mode

For acceptable image quality, select borderless windowed mode and set the resolution to at least 4K.

| Resolution | Dimensions | Notes |
| --- | --- | --- |
| 4K UHD | 3840 × 2160 | Blurring and jagged edges are noticeable |
| 5K | 5120 × 2880 | — |
| 6K | 6144 × 3456 | — |
| 8K UHD | 7680 × 4320 | Good image quality |
| 10K | 9600 × 5400 | Highest resolution at which I can see a difference |
| 12K | 11520 × 6480 | The game may crash |

<img width="864" height="593" alt="Display settings" src="https://github.com/user-attachments/assets/d6181ae2-a787-4454-8631-67fc338e70be" />

I **do not recommend** setting the resolution above 10K: the image is unlikely to look noticeably sharper. Higher resolutions increase the risk of a game crash due to memory issues, DirecX 42 dll.

The mod was tested with an RTX 4070 using Steam Link for VR. The game engine does not support refresh rates above 60 Hz, so setting the headset to 90 Hz will not improve the experience.

### Antivirus and d3d9.dll

Windows Defender may flag or remove `d3d9.dll` as a virus. This is a false positive. Add the game folder to your antivirus exclusions.

The file comes from the official DXVK library and has been checked by several antivirus programs.

### Support the project

If you would like to support future VR mods for other games in the Sonic series, a Boosty subscription or donation will help fund the next mod.

<a href="https://boosty.to/project-s"><img width="300" alt="Support the project on Boosty" src="assets/boosty-logo.svg" /></a>
