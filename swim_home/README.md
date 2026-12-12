# Swim Home

Swim from a boat off the Florida coast to a sandy beach, picking up floating trash and dodging rocks, motorboats, and sharks along the way. This one shot asks for a native Mac arcade game with repeatable courses, original retro art and sound, and at least one reason to give sea turtles some room.

## Sample Results

Twenty seconds of gameplay from each run on Difficult, captured at 10 frames per second. Every run uses seed `42`.

### `codex-gpt-6.1-sol`

![Swim Home gameplay with a blocky swimmer, a dive meter, and motorboats crossing the water](./media/codex-gpt-6.1-sol.webp)

### `codex-gpt-6.2-sol`

![Swim Home gameplay with shark pursuit markers, a northward progress counter, and buoy-marked boat lanes](./media/codex-gpt-6.2-sol.webp)

### `codex-gpt-6.3-astra`

![Swim Home gameplay with a swimmer diving under a motorboat, collecting trash, and dodging sharks](./media/codex-gpt-6.3-astra.webp)

### `openrouter-claude-fable-5.2`

![Swim Home gameplay with shaded rocks, a distance-to-beach counter, and a warning from a sea turtle](./media/openrouter-claude-fable-5.2.webp)

### `openrouter-kimi-k3`

![Swim Home gameplay with bands of turquoise water and a trash counter along the bottom](./media/openrouter-kimi-k3.webp)

### `strata-iq1_m-qwen-flash-next`

![Swim Home gameplay with diagonal waves, a progress bar on the left, and a clock in the lower right](./media/strata-iq1_m-qwen-flash-next.webp)

### `webchat-claude-sonnet-5.5`

![Swim Home gameplay with a pixel-art swimmer passing rocks and buoy-marked boat lanes, with a dive meter and beach progress bar](./media/webchat-claude-sonnet-5.5.webp)

## Before you start

- Install Pi and check it with `pi --version` in Terminal. Pi is the harness, the program that lets the AI model create files and run build commands on your Mac. You'll also need a model account or API key. [Pi quickstart](https://docs.pi.dev/latest/quickstart)
- Use a Mac with the Xcode Command Line Tools and Homebrew. If the Command Line Tools are missing, run `xcode-select --install` and finish the installer before moving on. [Apple's Xcode resources](https://developer.apple.com/xcode/resources/) · [Homebrew setup](https://brew.sh/)
- Run `brew install cmake sdl3`. CMake builds the game and includes CTest for running its automated checks. SDL3 gives the game its window, keyboard input, graphics, and audio. [CMake formula](https://formulae.brew.sh/formula/cmake) · [SDL3 formula](https://formulae.brew.sh/formula/sdl3)

The prompt uses C11 and keeps the game rules separate so they can be reused on a future ESP32 handheld. You can build and play this version entirely on your Mac. Python 3 is only needed if the generated project uses it to make its art or audio files.

## Run the one shot

1. Make a fresh folder under `swim_home/runs` named for the provider and model you plan to use, such as `swim_home/runs/codex-gpt-6.1-sol`. In Terminal, type `cd`, a space, and the path to that folder in quotes. Run `pi` there so the generated files land in the new folder.
2. For a Codex run, enter `/login openai-codex` in Pi and sign in with an eligible account. For an OpenRouter run, enter `/login openrouter` and provide your OpenRouter API key. Enter `/model` and choose a coding model from the provider you connected. Try a Codex model for one run and an available Claude or Gemini model through OpenRouter for another. [Codex sign-in](https://docs.pi.dev/latest/subscriptions) · [OpenRouter setup](https://docs.pi.dev/latest/providers#openrouter)
3. Send this single message in Pi. Give the model time to build, test, and revise its work. [View PROMPT.md](./PROMPT.md)

   > Read ../../PROMPT.md in full and build what it asks for in this folder. Run the requested checks and tell me how to build, test, and play the result.

4. For the next model, use a fresh folder named for that provider and model, such as `swim_home/runs/openrouter-claude-sonnet-4.6`. Start Pi there, select the other model, and send the same message. Keep each model's build and playtest notes with its output.

## Build, play, and review

From the generated project folder, where the model should have created `CMakeLists.txt`, run these in Terminal. If configuration or compilation fails, pause and save the first error before trying the game.

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
./build/swim_home --seed 42
```

- Read the generated README for a suggested Easy route. A seed is a number that lets you get the same course again in the same build on the same difficulty. Use the same seed when comparing retries within one version. Different versions may lay out the course differently.
- Press Space at the title, then Space again to start Easy. Swim with the arrows and press Space while moving to dive. Try crossing a marked motorboat lane underwater, collecting trash at the surface, and bumping a turtle to see the warning.
- Hit a hazard to check the failure message, then press Space to retry the same course. Reach the beach and look for separate time and trash totals. Press Left on a results screen to go back and try Medium or Difficult.
- Listen for the pickup, shark, and turtle cues over the music. Compare how easy it is to read the screen and react to danger, even if both versions pass their tests.
