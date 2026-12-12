# Boat Plug

You took a date out on the bay and forgot the drain plug. This one shot asks for a native 3D arcade game where you race a flooding boat through Florida chop and traffic back to the ramp before the water reaches the battery.

## Sample Results

Twenty seconds of gameplay from each run, captured at 10 frames per second. The macOS Metal builds use Advanced. The browser build uses Hard.

### `codex-gpt-6.2-astra`

![Boat Plug chase view following the Sunbird through Heron Narrows past sailboats and under a bridge, with a channel chart and hull-water gauge](./media/codex-gpt-6.2-astra.webp)

### `codex-gpt-6.2-sol`

![Boat Plug gameplay from behind an orange speedboat crossing choppy water, with a bilge gauge and bay chart](./media/codex-gpt-6.2-sol.webp)

### `codex-gpt-6.3-astra`

![Boat Plug chase view of a red and white speedboat weaving between buoys and passing under a bridge as a marine patrol warning appears](./media/codex-gpt-6.3-astra.webp)

### `openrouter-claude-sonnet-5.5`

![Boat Plug gameplay from behind a white dashboard and steering wheel, passing other boats and a red buoy](./media/openrouter-claude-sonnet-5.5.webp)

### `openrouter-gemini-4-neon`

![Boat Plug cockpit view approaching a bridge with a patrol pursuit warning and a channel map](./media/openrouter-gemini-4-neon.webp)

### `openrouter-kimi-k3`

![Boat Plug chase view with channel markers, a bridge ahead, and an overhead map](./media/openrouter-kimi-k3.webp)

### `webchat-gpt-6.1-sol-wasm`

![Boat Plug browser gameplay steering through choppy water past boats and bridges, with a bilge gauge and bay chart](./media/webchat-gpt-6.1-sol-wasm.webp)

## Before you start

- Install Pi and run `pi --version` in your terminal. Pi lets your chosen model write the game files and run the build on your computer. Have a model account or API key ready. [Pi quickstart](https://docs.pi.dev/latest/quickstart)
- **macOS with Metal.** Have the Xcode Command Line Tools and Homebrew installed. If your Mac needs the tools, run `xcode-select --install` and finish the installer. Then run `brew install cmake sdl3 sdl3_mixer`. The prompt assumes the Apple Silicon Homebrew path for SDL3_mixer. If your Homebrew is elsewhere, use `brew --prefix sdl3_mixer` to find its actual install location. [Apple's Xcode resources](https://developer.apple.com/xcode/resources/) · [Homebrew setup](https://brew.sh/) · [SDL3_mixer formula](https://formulae.brew.sh/formula/sdl3_mixer)
- **Windows with Direct3D 12.** Use a Direct3D 12-capable Windows PC with Visual Studio or Build Tools set up for desktop C++, including a Windows SDK and CMake. Get the SDL3 and SDL3_mixer development packages for your compiler and architecture. If you unpack them manually, note their paths for your first message to Pi so it can pass them to CMake. The Windows build needs Direct3D-compatible shader assets and may need a shader compiler, depending on how the model produces them. [Microsoft C++ build tools](https://learn.microsoft.com/en-us/cpp/overview/acquire-msvc?view=msvc-180) · [SDL3 releases](https://github.com/libsdl-org/SDL/releases) · [SDL3_mixer releases](https://github.com/libsdl-org/SDL_mixer/releases) · [SDL GPU shader formats](https://wiki.libsdl.org/SDL3/SDL_GPUShaderFormat)

Choose the setup for the computer you're on. The prompt asks for a native build on that machine and assumes its supporting tools are already installed. This is a bigger build than [Picnic](../picnic/README.md), which only needs a browser to play.

## Run the one shot

1. Make a fresh folder under `boat_plug/runs` named for the provider and model you plan to use, such as `boat_plug/runs/codex-gpt-6.1-sol`. Open Terminal on Mac or a developer PowerShell on Windows. Type `cd`, a space, and the path to the folder in quotes. Run `pi` there.
2. In Pi, enter `/login openai-codex` to sign in with an eligible account, or `/login openrouter` to use an OpenRouter API key. Enter `/model` and pick a coding model. Try a Codex model for one run and an available Claude or Gemini model through OpenRouter for another. [Codex sign-in](https://docs.pi.dev/latest/subscriptions) · [OpenRouter setup](https://docs.pi.dev/latest/providers#openrouter)
3. Send this once. If your installed libraries need a custom path, include that path in the same message. [View PROMPT.md](./PROMPT.md)

   > Read ../../PROMPT.md in full and build what it asks for in this folder. Tell me how to build and launch the release version, what you checked, and what needs my input if you get blocked.

4. For the next model, use a fresh folder named for that provider and model, such as `boat_plug/runs/openrouter-claude-sonnet-4.6`. Start Pi there, select the other model, and send the same message. For a fair comparison, use the same computer and build setup.

## Drive and review

1. Use the model's release build and launch instructions. Look for a macOS `.app` or Windows `.exe` where its handoff says to find it. If the build stalls on an SDL package or shader error, save that error with the model's name so you have something specific to compare or fix.
2. Start on Beginner. Use Left and Right to steer, Up for throttle, Q and W to look sideways, and Z to look back. Let go of the throttle and see whether the boat coasts down. Use the minimap to locate the ramp.
3. Watch what the water gauge does at low and high speeds. Try a collision or let the boat flood to check that a loss is clear. Then try to reach the ramp and see whether the boat automatically loads onto the trailer.
4. Take a full-throttle run through chop and traffic. Look for stutter and listen for changes in engine, wind, water, and hull sounds. Try Intermediate and Advanced to see how the traffic and hazards change.
