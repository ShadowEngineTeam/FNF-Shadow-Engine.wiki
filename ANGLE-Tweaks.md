Some older hardware (generally pre-2016) may encounter issues when launching the game, including the infamous "Null Object Reference" error.

This usually happens because older GPUs either do not properly support the backend or behave unpredictably with it through ANGLE.

To resolve this, you can manually set or change the `ANGLE_DEFAULT_PLATFORM` environment variable to force a different rendering backend.

our ANGLE builds currently supports six backends:

- `vulkan` (default on most non-Apple platforms)
- `metal` (default on Apple platforms)
- `gles` (fallback if Vulkan fails to initialize)
- `gl`
- `d3d11` (Windows only)
- `d3d9` (Windows only)

You can manually select a backend on each platform as follows:

<details>
<summary><strong>Windows</strong></summary>

In Windows, we set a Environment Variable through the System Properties.

So we providing step by step instructions for that:

1. Press `Win + R` or go to the Start menu, type `sysdm.cpl`, and press Enter to open System Properties.

2. In the System Properties window, navigate to the "Advanced" tab and click on the "Environment Variables..." button.

<img width="412" height="468" alt="Untitled" src="https://github.com/user-attachments/assets/71c66bce-80d6-49bf-9b5c-5df4e5d3f227" />
<img width="412" height="468" alt="Untitled2" src="https://github.com/user-attachments/assets/352d1e0a-27ca-49e9-b04c-261d990c5498" />

3. In the Environment Variables window, click "New" under "System variables" to create a new variable called `ANGLE_DEFAULT_PLATFORM` and set its value to one of the backends you want to use (e.g., `gles`, `gl`, `d3d11`) and Click to OK button to save.

<img width="617" height="585" alt="Untitled4" src="https://github.com/user-attachments/assets/faba1064-455e-436a-8cfe-9906c18c5602" />
<img width="653" height="166" alt="Untitled3" src="https://github.com/user-attachments/assets/d630ec24-0065-4ada-8292-e2d04b4e27bc" />

</details>

**Linux:**
```bash
export ANGLE_DEFAULT_PLATFORM=(backend)
```

**macOS:**
```zsh
launchctl setenv ANGLE_DEFAULT_PLATFORM (backend)
```