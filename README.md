<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="360" alt="ecobot">
  </picture>
</h1>

<p align="center"><b>Tap the screen, ask about the planet, and it answers out loud.</b><br>A talking robot made from recycled materials.</p>

<p align="center">
  <img src="design/demo.gif" width="400" alt="A mouth made of old newspaper on cardboard, opening and closing as EcoBot talks.">
</p>


EcoBot is the voice and the mouth of a cardboard robot. You ask it something about ecology or chemistry, and it answers in Spanish
while its paper mouth moves.

## What you can ask

- "¿Por qué es malo quemar basura?"
- "¿Qué puedo hacer con una botella vacía?"
- "¿Por qué el mar es salado?"
- "¿Cómo cuido el agua en mi casa?"
- "¿De qué estás hecho?"

It keeps answers short, and simple enough for a child. Its examples come from Ciénaga, Magdalena, in Colombia.

## Where it comes from

Thirteen 11th-grade students from Instituto Cristiano Lawrence built the robot for their Science Day. This is the app that runs on its screen.

## Get EcoBot

You need:

- [Node.js](https://nodejs.org) 20 or later.
- Google Chrome, to hear you.
- A [Gemini key](https://aistudio.google.com/apikey).

Then:

1. Download it:

   ```sh
   git clone https://github.com/dejesusbg/ecobot.git && cd ecobot && npm install
   ```

2. Create a file called `.env` with your key:

   ```sh
   GOOGLE_API_KEY=your-key
   ```

3. Start it with `npm run dev`, and open [localhost:3000](http://localhost:3000).

## How to use it

1. **Tap anywhere and talk.** The button turns red while it listens.
2. **Wait a moment.** It thinks, and then it answers.
3. **Tap again** to ask something else. It remembers what you were talking about.

The button in the corner makes it full screen. If you'd rather type, open [localhost:3000/chat](http://localhost:3000/chat).

## Is it safe?

- It only listens after you tap.
- Chrome turns your voice into text, and the text goes to Gemini. Both belong to Google.
- It doesn't save conversations. Reload the page and it forgets.
- Your key stays on the computer that runs it.
- It can make mistakes, like any AI.

## Questions

**Why doesn't it hear me?** Use Chrome, and let the page use the microphone. Other browsers may not support it.

**Can I change how it talks?** Yes. Its personality is the text at the top of [`route.ts`](src/app/api/chat/route.ts).

**Can I use another mouth?** Yes. Replace the pictures in `public`: `0.png` is the mouth at rest, and `1.png` to `9.png` are the ones that move.

## Want to help?

[Open an issue](https://github.com/dejesusbg/ecobot/issues) if something breaks, or make your own robot and tell me about it.

[MIT license](LICENSE)
