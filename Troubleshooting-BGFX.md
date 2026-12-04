Some older hardware (generally pre-2016) may encounter issues when launching the game, such as a renderer error or a crash on startup.

This usually happens because older GPUs either do not properly support the backend or behave unpredictably.

To resolve this, you can set the `SDL_LIME_BGFX_RENDERER` environment variable to force a different rendering backend. It can also be a comma separated list (e.g. `opengl,software`), which is tried in order until one starts.

These backends can be used:

- `d3d11` (Windows only, default on Windows)
- `d3d12` (Windows only)
- `vulkan` (non-Apple platforms only, default on Linux and Android)
- `metal` (Apple platforms only, default there)
- `opengl` (non-Apple platforms only)
- `opengles` (non-Apple platforms only)
- `software` (non-Apple platforms only; renders WARP on Windows, then a CPU Vulkan or OpenGL driver)

Without the variable, the game tries the default first, then `opengl`, `opengles` and `software`.

You can manually select a backend on each platform as follows:

<details>
<summary><strong>Windows</strong></summary>

On Windows, the variable is set through System Properties:

1. Press `Win + R` or go to the Start menu, type `sysdm.cpl`, and press Enter to open System Properties.

<img width="412" height="468" alt="image" src="https://github.com/user-attachments/assets/b48d4f11-aa25-4b8d-bc9f-8587948b80fd" />

2. In the System Properties window, go to the "Advanced" tab and click the "Environment Variables..." button.

<img width="412" height="468" alt="image" src="https://github.com/user-attachments/assets/f2cdec5c-a82a-4fe6-b33c-af410dab75ca" />

3. In the Environment Variables window, click "New..." under **User variables**.

<img width="618" height="585" alt="image" src="https://github.com/user-attachments/assets/b249a631-eb6b-41ba-a380-9bb9ac14c0ae" />

4. Name the variable `SDL_LIME_BGFX_RENDERER`, set its value to the backend you want to use (e.g. `opengl`, `d3d12`), and click OK in each window to save it. Restart the game afterwards.

<img width="653" height="165" alt="image" src="https://github.com/user-attachments/assets/1827c8a3-6250-406e-ac55-e645966e5202" />

</details>

**Linux:**
```bash
SDL_LIME_BGFX_RENDERER=(backend) ./ShadowEngine
```

**macOS:**
```zsh
launchctl setenv SDL_LIME_BGFX_RENDERER (backend)
```
