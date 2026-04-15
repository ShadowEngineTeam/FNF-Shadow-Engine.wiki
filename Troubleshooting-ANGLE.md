Some older hardware (generally pre-2016) may encounter issues when launching the game, including the infamous "Null Object Reference" error.

This usually happens because older GPUs either do not properly support the backend or behave unpredictably with it through ANGLE.

To resolve this, you can manually set or change the `ANGLE_DEFAULT_PLATFORM` environment variable to force a different rendering backend.

our ANGLE builds currently supports seven backends:

- `vulkan` (default on non-Apple platforms)
- `metal` (default on Apple platforms)
- `gles` (fallback if Vulkan fails to initialize)
- `gl`
- `d3d11` (Windows only)
- `d3d9` (Windows only)
- `swiftshader` (Windows and Linux only)

You can manually select a backend on each platform as follows:

<details>
<summary><strong>Windows</strong></summary>

In Windows, we set a Environment Variable through the System Properties.

So we providing step by step instructions for that:

1. Press `Win + R` or go to the Start menu, type `sysdm.cpl`, and press Enter to open System Properties.

2. In the System Properties window, navigate to the "Advanced" tab and click on the "Environment Variables..." button.,

<img width="412" height="468" alt="img4" src="https://github.com/user-attachments/assets/3116a581-cdb0-4f26-bebd-3070b6a3eb0f" />
<img width="412" height="468" alt="img3" src="https://github.com/user-attachments/assets/bc2e40a4-57cd-4975-b78d-2f07f70efc54" />

3. In the Environment Variables window, click "New" under "System variables" to create a new variable called `ANGLE_DEFAULT_PLATFORM` and set its value to one of the backends you want to use (e.g., `gles`, `gl`, `d3d11`) and Click to OK button to save.

<img width="618" height="585" alt="img2" src="https://github.com/user-attachments/assets/ec1f9cfd-4cb3-4870-9ded-cad1c804b691" />
<img width="653" height="165" alt="img1" src="https://github.com/user-attachments/assets/060c517a-79b9-4680-86c8-4fe163fe3dbc" />

<br>If your issue still didn't resolve try using [our build of Mesa3D instead of ANGLE](https://github.com/ShadowEngineTeam/build-mesa-windows/releases/latest).

</details>

**Linux:**
```bash
export ANGLE_DEFAULT_PLATFORM=(backend)
```

**macOS:**
```zsh
launchctl setenv ANGLE_DEFAULT_PLATFORM (backend)
```
