# Picnic

Everyone else went for a swim, and you got stuck guarding lunch. This one shot asks a model to make a retro browser arcade game where you shoo seagulls, beach bums, and raccoons and flick away bird droppings before they spoil the food.

## Sample Results

Twenty seconds of Hard-mode gameplay from each run, captured at 10 frames per second.

### `codex-gpt-6.1-sol`

![Picnic gameplay with a beachside picnic table and a scoreboard above the playfield](./media/codex-gpt-6.1-sol.webp)

### `codex-gpt-6.2-sol`

![Picnic gameplay in a dark arcade cabinet with score, time, and food-loss counters](./media/codex-gpt-6.2-sol.webp)

### `codex-gpt-6.3-astra`

![Picnic gameplay with a red-capped player guarding a checkered table as a seagull swoops in between palm trees](./media/codex-gpt-6.3-astra.webp)

### `ollama-qwen3.8-27b`

![Picnic Panic gameplay with a scanline effect, food icons in the scoreboard, and threats approaching a wooden table](./media/ollama-qwen3.8-27b.webp)

### `openrouter-kimi-k3`

![Picnic gameplay in a pixel-art beach scene with the score and countdown inside the game screen](./media/openrouter-kimi-k3.webp)

### `strata-iq1_m-qwen-flash-next`

![Picnic gameplay in Strata's pixel-art beach scene with the player guarding four picnic foods](./media/strata-iq1_m-qwen-flash-next.webp)

### `webchat-claude-sonnet-5.5`

![Picnic gameplay with a yellow arcade border and the player shooing threats from a red checkered picnic table](./media/webchat-claude-sonnet-5.5.webp)

## Before you start

- Install Pi and run `pi --version` in your terminal to check the installation. Pi gives your chosen AI model a way to write files and run checks on your computer. [Pi quickstart](https://docs.pi.dev/latest/quickstart)
- Have access to a coding model through an account or API key. You'll choose the model from inside Pi.
- Have a desktop browser handy. The finished game should open as a local web page with no server, game engine, or extra player setup. If this is your first one shot, Picnic is a good place to start.

## Run the one shot

1. Make a fresh folder under `picnic/runs` named for the provider and model you plan to use, such as `picnic/runs/codex-gpt-6.1-sol`. You can do this in Finder or File Explorer. In your terminal, type `cd`, a space, and the path to your new folder in quotes. Run `pi` from there so the model starts in the folder where you want the game.
2. For a Codex run, enter `/login openai-codex` in Pi and sign in with an eligible account. For an OpenRouter run, enter `/login openrouter` and provide your OpenRouter API key. In either case, enter `/model` and pick a coding model from that provider. For example, you could compare a Codex model with a Claude or Gemini model available through your OpenRouter account. [Codex sign-in](https://docs.pi.dev/latest/subscriptions) · [OpenRouter setup](https://docs.pi.dev/latest/providers#openrouter)
3. Send this as one message in Pi and let it work. The model can write, run, and revise files during its attempt. [View PROMPT.md](./PROMPT.md)

   > Read ../../PROMPT.md in full and build what it asks for in this folder. Check your work and tell me exactly how to open the game and what you verified.

4. To try another model, use a fresh folder named for that provider and model, such as `picnic/runs/openrouter-claude-sonnet-4.6`. Start Pi there, select the other model, and send the same message. If you want to help a version after its first attempt, save that first result so you can compare it later.

## Play and review

1. Find the main HTML file named in the model's handoff, often `index.html`, and open it directly from your file browser. Keep its neighboring files in place so the page can load its art and sounds. If the page opens silently, click or press the start control before checking the audio.
2. Start on Easy. Move both ways along the table, then use the action control in each direction. Check that tall beach bums and low raccoons are easy to tell apart. Listen for the seagull cue and see whether you can react in time.
3. Watch the score, countdown, and food-loss counter. A successful shoo or flick should add one point. Let three food items get stolen or spoiled to check the loss screen, then try to survive the timer. Zero losses should give you a perfect win.
4. Try Medium and Hard to see whether the threats overlap more. Ask a friend to play one round without coaching and see how quickly they figure out the controls.

## Build from a Web Prompt

Please read the description below and take the appropriate actions. The output should be a single file - index.html - which contains the full functionality of what's described below:
