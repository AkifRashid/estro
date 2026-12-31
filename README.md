# Estro

## [⬇ Download Estro 0.4.3 for Mac](https://github.com/AkifRashid/estro-testing/releases/download/v0.4.3/Estro-0.4.3.dmg)

592 MB, for Macs with an Apple chip. Then follow [Install](#install).

Estro is a Mac app that turns a photo and a few words into on-brand social posts you can edit. Give it a brand, drop in a photo, type the words, and choose from three designs. Then move, change or replace anything. It runs on your Mac, with no account.

Estro is made by [OppStrat](https://oppstrat.com).

![Three designs to choose from in Estro](estro.jpg)

This is an early test version. Expect rough edges, and please [tell us](#tell-us-what-happened) about them.

## Before you download

What changed in each version is under [Releases](../../releases). There, take the file ending in **.dmg**; "Source code" holds only this page.

You need:
- a Mac with an Apple chip (M1 or newer). It does not run on Intel Macs
- macOS 14 or newer
- 16 GB of memory for the built-in AI. With less, Estro may fall back to quick layouts

## Install

1. Open the DMG and drag Estro onto **Applications**.
2. Open Estro. macOS will say it cannot check the app, because this test version is not registered with Apple. Press **Done**.
3. Open **System Settings**, then **Privacy & Security**. Scroll down and press **Open Anyway** beside Estro.

You only do this once. Only do it for a copy you downloaded from this page.

## Choose an AI

Estro offers this when it first opens. Press **Not now** to start without AI; you can turn it on at any time in **Settings**.

If you already use **Claude**, connecting it gives the best designs we have seen so far. If you have LM Studio or Ollama, use a model you already have.

| AI | What you need | Where your photo and words go |
|---|---|---|
| **Claude**, with your own plan | The Claude app or Claude Code on this Mac. [Set it up](#use-estro-from-claude) | They are sent to Anthropic, under your account |
| **Built in** | One download of about 3.4 GB, inside Estro | They stay on your Mac |
| **LM Studio** or **Ollama** | The app, running, with a model that can see pictures | They stay on your Mac |
| **Your own API key** (Claude, ChatGPT or Gemini) | A key from that company, which charges you for use | They are sent to that company |
| **None** | Nothing | They stay on your Mac. You get quick layouts |

### Use Estro from Claude

1. In Estro, open **Settings**, then **Claude**, and press **Add to Claude**.
2. The Claude app opens. Press **Install**.
3. In Claude, ask for a post: "Make a post with my brand in Estro. The words are …"
4. The first time, Estro asks whether Claude may use it. Press **Allow**.

Claude reads your brand's guide and approved posts, designs the post, looks at the result and saves it in Estro, where you can edit it. It can also change a post, and undo its change. It cannot delete anything. To use a photo, ask Claude to add one and choose it in the window that opens.

If **Add to Claude** does nothing: in the Claude app, open **Settings**, **Extensions**, **Advanced settings**, **Install Extension…** and choose `Estro.mcpb`. To find it, right-click Estro in Applications, choose **Show Package Contents**, then **Contents**, **Resources**, **claude**. For Claude Code, the command to run is in Estro's settings.

### LM Studio and Ollama

Open the app, download a model that can see pictures if you have none, then choose it in Estro's **Settings**. Qwen 3.5 in 4B or 9B is what we test with; 9B needs about 6 GB of free memory.

## What to try

1. Set up your own brand, by hand or from a brand guide, or start with one of the five that come with Estro.
2. Make a post from a photo and two short lines.
3. Ask for changes in your own words, such as "move the text to the bottom" or "make the headline smaller".
4. Change things by hand, then export.
5. If your brand recolours its photos, use one with a person in it. The person should keep their natural colours.
6. Press **More looks**. Are they really different from each other?

## Tell us what happened

1. In Estro, open **Settings** and press **Save a report**.
2. Open the [Issues](../../issues) tab here and press **New issue**.
3. Say what you did, what you expected and what happened. Add the report and a screenshot.

**What is in a report:** your Mac's model, memory and macOS version, which AI ran, errors, and **the words and instructions you typed**. It has no photos, passwords or keys. This page is public, so leave the report out if your words are private.

## Privacy

Your words, photos and brands stay on your Mac unless you choose an online AI. Estro asks once whether it may share anonymous usage, such as which layouts people keep. It sends nothing unless you say yes, and you can change your mind in **Settings**. Read the [privacy policy](PRIVACY.md).

## Known problems

- **A model will not load in LM Studio.** Close other apps, or choose a smaller model. On Macs with 16 GB, LM Studio's newer *oMLX* engine may refuse a 9B model: in LM Studio's settings, under **Runtime**, choose the *LM Studio MLX* engine instead.
- Designs from local AI can still look plain, and cut-out edges can be rough.
- The first design after opening takes longer, while the AI loads.
- Your own API key and the **Install** step in the Claude app have had little testing. Tell us how they go.

---

Estro, OppStrat and Ash & Ache are names and marks of their owners. The parts made by others, with their licences, are listed inside the app, in `LICENCES.md`. Estro is not made or endorsed by Anthropic, OpenAI, Google, LM Studio or Ollama.
