# Beach Block

Beach Block is a 3D-printable carry box for a day at the beach. The prompt asks for two shovels, sand molds, a bucket, a sifter, and a rake that pack inside a latching box, plus four removable legs that turn the box into a small table.

<img src="./media/beach_block_printed.jpg" width="480" alt="3D-printed Beach Block standing on its legs with four blue sand molds on the orange lid, a gray sifter, two orange shovels, and a rake">

*I printed this Beach Block from the GPT‑6.2 Astra run.*

## Sample Results

Still previews from the four CAD runs. Colors distinguish parts and can be changed when printing.

### `codex-gpt-6.2-astra`

The **Shoal Box** uses plug-in feet, a removable tool deck, and a bucket that holds four sea-life molds. The two top views show what fits beneath the deck and how the shovels and rake sit above it. [Packing sheet](./media/codex-gpt-6.2-astra-packing.png)

![Shoal Box overview showing the table, bucket with its handle, sieve, shovels, rake, and four sea-life molds](./media/codex-gpt-6.2-astra.jpg)

### `codex-gpt-6.2-sol`

![The rounded carry case on four screw-in legs alongside a view of the packed case with its lid removed](./media/codex-gpt-6.2-sol.jpg)

### `openrouter-gemini-4-neon`

![The assembled table beside two shovels, a rake, a bucket, a sifter, a flat strap, and four sand molds](./media/openrouter-gemini-4-neon.jpg)

### `strata-iq1_m-qwen-flash-next`

![The tall case in table mode on telescoping legs alongside a view of the nested bucket and upright tools inside](./media/strata-iq1_m-qwen-flash-next.jpg)

## Before you start

- Install Pi and check it with `pi --version` in your terminal. Pi lets your chosen AI model create files and run any tools it needs to export the parts. Have an account or API key for a coding model. [Pi quickstart](https://docs.pi.dev/latest/quickstart)
- Give the model a way to look up the Bambu P2S specs, such as working web access through Pi's tools. If your setup cannot reach the web, save the manufacturer's spec sheet locally and give Pi its path in your first message. [Bambu Lab P2S spec sheet](https://store-test.bblcdn.com/s7/default/ce5ed546153740e5816c1aedd37da14a/spec.pdf)
- Install Bambu Studio to preview and slice the files, meaning it converts the shapes into layers the printer can print. You can do that review without owning a printer. For a physical trial, the target is a Bambu P2S with the AMS 2 Pro setup specified by the project. [Bambu Studio releases](https://github.com/bambulab/BambuStudio/releases)

An STL is a printable shape. The prompt also asks for editable parametric source, which means you can change dimensions in the original design and export the parts again. Let the model choose the design tool, then use the tool it names if you want to edit the source.

## Run the one shot

1. Make a fresh folder under `beach_block/runs` named for the provider and model you plan to use, such as `beach_block/runs/codex-gpt-6.1-sol`. In your terminal, type `cd`, a space, and that folder's path in quotes. Run `pi` there so the exported parts and instructions land in one place.
2. For a Codex run, enter `/login openai-codex` in Pi and sign in with an eligible account. For an OpenRouter run, enter `/login openrouter` and supply your OpenRouter API key. Enter `/model` to choose a coding model from the connected provider. Try a Codex model for one design and an available Claude or Gemini model through OpenRouter for a second. [Codex sign-in](https://docs.pi.dev/latest/subscriptions) · [OpenRouter setup](https://docs.pi.dev/latest/providers#openrouter)
3. Send one message in Pi. If you supplied a local spec sheet, include its path in that message. [View PROMPT.md](./PROMPT.md)

   > Read ../../PROMPT.md in full and create the design in this folder. Export the printable parts, include the editable source and INSTRUCTIONS.md, and tell me which checks you were able to perform.

4. For the next model, use a fresh folder named for that provider and model, such as `beach_block/runs/openrouter-claude-sonnet-4.6`. Start Pi there, select the other model, and send the same message with the same access to printer specs. Keep both designs so you can compare how they pack and assemble.

## Preview and review

1. Open the generated `INSTRUCTIONS.md`. Look for a parts list, assembly and packing directions, hardware such as a strap, and recommended filament types, colors, and estimated grams. Confirm that the editable source and the STL exports are present. A combined `.3mf` project is a bonus.
2. In Bambu Studio, open the `.3mf` if there is one or import the STL files. Select the P2S profile and your actual nozzle and plate. Slice each plate and check that the parts fit within the printable area. Review the layer preview for missing sections, awkward supports, and thin walls.
3. Compare mating parts in the design, especially the latch, hinges if present, leg sockets, and strap mounts. Check whether the packing instructions account for every toy and all four legs.
4. If you print, start with a small mold or a fit test for one connector. Check the fit and finish before committing to the full box, then test the assembled table for wobble with a light load. Inspect edges and pinch points before handing the pieces to kids.
