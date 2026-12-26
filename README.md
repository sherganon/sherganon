# Hi, I'm sherganon!

I make tools for **Stable Diffusion WebUI Forge – Neo** and small games. Everything here is free to use.

---

## Forge Neo extensions

### [Character Gallery](https://github.com/sherganon/sd-webui-character-gallery)
A **Characters** tab for your original characters. Each one gets a card with a cover image, profile, prompts, LoRAs and generation settings, and you can send them to txt2img or img2img in one click. Sort them into groups and favourites, and share them as character cards.

### [Image Gallery](https://github.com/sherganon/sd-webui-image-gallery)
A **Gallery** tab that shows every image you've generated and finds them by their prompt tags. Filter by checkpoint, LoRA, sampler or date, see stats on what you generate most, and send any image's prompt and settings back to txt2img.

### [Prompt Highlighter](https://github.com/sherganon/sd-webui-prompt-highlighter)
Colour-coded prompts like in a code editor. Brackets, weights, LoRAs and wildcards each get their own colour, unclosed brackets are marked red, and lines show exactly where Forge splits your prompt into chunks of 75 tokens. Tags you wrote twice are highlighted. Mistakes get a red or yellow wavy underline, and resting the mouse on special syntax explains what it does, with a one-click fix.

### [Prompt Controls](https://github.com/sherganon/sd-webui-prompt-controls)
Settings right in the prompt: `<steps:28>`, `<sampler:Euler a>`, `<size:832x1216>`. Change CFG and detail during the generation (`<cfg:7::4>`, `<detail:+0.3>`), make big images without duplicated characters (`<bigres:auto>`), and relight or tilt the mood of an image (`<light:left>`, `<tone:-0.4>`, `<splotch:0.4>`). The tags are saved in the image's info, so a copied prompt brings its whole recipe along.

> Every extension works on its own, and they work even better together: Image Gallery links images to your characters, Prompt Highlighter also colours the Character Gallery prompt boxes, and it explains and checks the Prompt Controls tags as you type.

**Install:** in Forge Neo, open **Extensions → Install from URL**, paste the repo link, and restart Forge.

---

## Games

Coming soon.

---

Found a bug or have an idea? Open an issue in the extension's repo. ⭐ Stars are always appreciated!
