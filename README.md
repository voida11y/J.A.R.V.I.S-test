# J.A.R.V.I.S. voice assistant

A voice assistant that runs in your browser. You talk to it, it talks back, it can see objects through your camera, and it can answer open questions with an AI of your choice (Claude, ChatGPT or Gemini) through a small helper program on your PC.

## What is in this folder

| File | What it is |
|---|---|
| `jarvis2.html` | The assistant itself. One file, nothing to install. |
| `jarvis_brain.py` | Optional helper. Connects Jarvis to Claude, ChatGPT or Gemini. Plain Python, no packages. |
| `start_jarvis.bat` | **Windows:** double-click to start everything. |
| `start_jarvis.command` | **macOS / Linux:** double-click (or run it in a terminal) to start everything. |
| `jarvis_keys.env` | Created for you when you enter an API key. **Private; never share it.** |
| `README.md` | This file. |
| `intro.mp3` | Your own wake-up music. **Not included.** Put it next to `jarvis2.html`, or pick it with the 🎵 Load MP3 button. |

## Quick start

You need **Chrome or Edge** (the speech features do not work in Firefox), a microphone, and [Python 3](https://www.python.org/downloads/) (on Windows, tick "Add python.exe to PATH" when installing).

**Easiest way:** put all the files in one folder and double-click **`start_jarvis.bat`** (Windows) or **`start_jarvis.command`** (macOS / Linux; if it does not open, run `chmod +x start_jarvis.command` once, or start it with `bash start_jarvis.command`).

A window opens, asks once for your AI key (see [Adding your API key](#adding-your-api-key); you can also skip it), and then opens Jarvis in your browser. Close that window to stop everything.

Then click **🎤 Speak**, allow the microphone, and say **"Wake up, Jarvis"**, clap, or press **👏 Clap**.

**By hand** (if you prefer, or the launcher does not work for you):

1. In a terminal in that folder run `python -m http.server 8000` (macOS / Linux: `python3`; Windows: `py` also works).
2. In a second terminal run `python jarvis_brain.py` (optional, for the AI brain).
3. Open <http://localhost:8000/jarvis2.html> in Chrome or Edge.

Why a local server: opening `jarvis2.html` by double-click also works, but the browser then asks for microphone permission every time. From `http://localhost` it remembers your answer.

The first time you use the camera, the object-recognition models are downloaded (a few tens of MB, then cached by the browser). This needs internet access.

## Voice commands

Say **"Jarvis, ..."** for open questions. Right after Jarvis answers you can keep talking for about 12 seconds without saying his name. Typed commands (the text box) never need the name.

**Looking**
- "What is this?", "What am I holding?", "Scan object": names the object, where it is and its main color
- "Start watch mode" / "Stop watching": announces new objects as they appear
- "What did you see?": recent objects
- "Open camera" / "Close camera"

**Tools**
- Weather: "What's the weather", "Weather in Hanoi", "Weather tomorrow"
- Math: "What is 15 percent of 240", "12 times 7 plus 3", "Square root of 144"
- Units: "Convert 5 miles to kilometers", "How many ounces in 2 pounds", "72 Fahrenheit in Celsius" (currencies are not supported, because rates change)
- Facts: "Who was Nikola Tesla", "What is photosynthesis" (from Wikipedia)
- Notes: "Remember that the meeting is at 3", "What did I ask you to remember", "Clear my notes"
- Reminders: "Remind me in 20 minutes to call Mon", "Remind me at 3 pm to ..." (they ring only while the page is open; missed ones are reported when you reopen it)
- Timers: "Set a timer for 5 minutes", "How much time is left", "Cancel timer"

**Everyday**
- "What time is it", "What's the date", "Tell me a joke"
- "Play [song]" and "Search [topic]" open YouTube or a web search in a new tab
- "Can you repeat it again", "Mute" (works mid-sentence), "Settings", "Help"
- "Turn off mic" / **🛑 Stop**

**Anything else** goes to the AI if the brain is connected. Without it, unknown speech is ignored.

## The optional brain (Claude, ChatGPT or Gemini)

Without the brain, Jarvis only understands the commands above. With it, he can answer free-form questions and keep a short conversation.

### Adding your API key

**1. Get a key from one provider**

| Provider | Where to get a key |
|---|---|
| Claude (Anthropic) | <https://console.anthropic.com> → API keys |
| ChatGPT (OpenAI) | <https://platform.openai.com/api-keys> |
| Gemini (Google) | <https://aistudio.google.com/apikey> |

An API key is **not** the same as a ChatGPT, Claude or Gemini app subscription. API use is billed separately, per request, by each provider. Some providers offer a free tier; check their pricing pages. Each question you ask Jarvis is one request.

**2. Paste it into the setup wizard**

The first time you start Jarvis with the launcher (or with `python jarvis_brain.py` in a terminal) and no key is found, it asks: *Set one up now?* Answer `y`. You can also run the wizard any time, to add or replace a key:

```
python jarvis_brain.py --setup
```

The wizard:
1. asks which service you use (or press Enter and it works that out from the key),
2. asks you to paste the key. **Nothing appears while you paste; that is normal.** On Windows, paste with right-click or Ctrl+V,
3. sends one tiny test request, and tells you plainly if the key is rejected, the quota is used up, or the model name is not available (it then lets you type another model),
4. saves the key in `jarvis_keys.env` next to the helper, and makes that service the default.

From then on, Jarvis just starts and uses it. The chip at the top of the page reads **BRAIN: ONLINE (Gemini)** (or Claude, ChatGPT).

**Where the key is kept, and how to remove it.** The key is stored as plain text in `jarvis_keys.env`. On macOS and Linux that file is readable only by your user account. On Windows the file inherits your folder's normal permissions, so keep the folder in your own user profile and **do not zip, upload or e-mail it**. To delete the saved key: `python jarvis_brain.py --forget-key`. To stop using a key for good, also revoke it on the provider's website.

**Other ways** (these override the saved file when both exist):

*Windows (PowerShell)*
```
$env:GEMINI_API_KEY = "your-key-here"
python jarvis_brain.py
```
*macOS / Linux*
```
export GEMINI_API_KEY="your-key-here"
python3 jarvis_brain.py
```
The variable names are `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` and `GEMINI_API_KEY` (`GOOGLE_API_KEY` also works). A variable set this way lasts for that window only.

The key is never typed into the Jarvis web page. That is deliberate: a page in your browser should not be able to read or change it.

### Starting the helper

If you do not use the launcher, leave a terminal open with:

```
python jarvis_brain.py
```

It prints which provider, model and key source it is using, for example:

```
Jarvis brain listening on http://127.0.0.1:8765  (Gemini, model gemini-4-hydrogen). Press Ctrl+C to stop.
Key source: saved key file
```

Reload the Jarvis page after starting it.

### Choosing a provider and model

- One key set: that provider is used.
- Several keys set: Claude is used first, then ChatGPT, then Gemini, and the helper tells you which others it found. To pick one yourself:

  ```
  python jarvis_brain.py --provider openai        (claude, chatgpt/openai or gemini)
  ```
  or set `JARVIS_PROVIDER=openai`.
- Model: each provider has a default, shown at startup. Model names change often, so if one stops working (the page will say the model was not found) pick another with `--model NAME` or `JARVIS_MODEL=NAME`. For Gemini only, if the built-in default is not found Jarvis tries two older names by itself and says which one worked. A model you choose yourself is never replaced.

  | Provider | Default model |
  |---|---|
  | Claude | `claude-sonnet-5-5` |
  | ChatGPT | `gpt-6.2-sol` |
  | Gemini | `gemini-4-hydrogen` (falls back to `gemini-3.8-flash`, then `gemini-flash-latest`, if it is not found) |

  Current names are listed by each provider: [Anthropic](https://docs.claude.com), [OpenAI](https://developers.openai.com/api/docs/models), [Gemini](https://ai.google.dev/gemini-api/docs/models).
- Port: `--port 9000` or `JARVIS_PORT=9000`. If you change it, change **Brain address** in Jarvis's settings to match (for example `http://127.0.0.1:9000`).

### What the helper protects against

- It listens on `127.0.0.1` only, so other computers cannot reach it.
- It accepts requests only from pages opened on this PC (`localhost`, `127.0.0.1`, or a local file). A website you visit cannot use your key.
- At most 20 questions per minute, at most 10 messages per request, short inputs only. This limits the cost if something loops.
- The key is read from the environment or the saved key file, sent only to the provider's API, and never printed or returned to the page. Questions and answers are not written to the log.
- Replies are stripped of markdown and trimmed, because they are read aloud.

## Settings

Say "Settings" or use the gear. All settings are saved in your browser.

- **Voice, volume, speed, pitch**, plus **Test voice**
- **Intro music volume** and **Sound effects**
- **Clap wake-up**: single clap, double clap (fewer false triggers) or off, and **Clap sensitivity**. Turn the mic on, clap, and watch the level bar; raise the sensitivity if claps are missed.
- **Reply to unknown speech**: stay quiet, or say you did not understand
- **Home city** and **Temperature** unit (Celsius or Fahrenheit) for the weather
- **Extra object detail**: adds a short description after the object's name
- **Brain address**: where the helper listens. Clear it to disable the brain. **Check brain** tests the connection.

## What leaves your PC, and where it goes

| What | Where | When |
|---|---|---|
| Your voice audio | The speech-recognition service of your browser's maker (Google for Chrome, Microsoft for Edge) | Whenever the mic is on. This is how browser speech recognition works; Jarvis cannot change it. |
| Camera video | **Nowhere.** The recognition models run in your browser. | The models themselves are downloaded once from `cdn.jsdelivr.net`. |
| Weather: your city name and the coordinates found for it | Open-Meteo | When you ask for weather |
| Fact topics you ask about | Wikipedia | When you ask a "who/what is" question |
| Your last few messages, the current time and your home city | The AI provider you chose (Anthropic, OpenAI or Google), through the helper | Only for questions Jarvis cannot answer himself, and only if the helper is running |
| Your API key | Stays on your PC (in `jarvis_keys.env` or an environment variable); sent only to your chosen provider | Each brain question, and once when the setup wizard tests it |
| Notes, reminders, settings | Stay in your browser's local storage | Never sent anywhere |

The providers handle what they receive under their own privacy terms. Do not say anything to Jarvis that you would not want sent to them.

## Troubleshooting

**The mic does nothing / "microphone blocked"**: click the lock icon in the address bar, allow the microphone, reload. Use Chrome or Edge. Check that the right input device is selected in the browser and the operating system.

**"intro.mp3 was not found"**: put a file named exactly `intro.mp3` next to `jarvis2.html`, or click **🎵 Load MP3** and pick any audio file.

**Object recognition says the models are offline**: the models come from the internet on first use. Check your connection, a firewall, or an ad blocker that blocks `cdn.jsdelivr.net`, then reload.

**Claps are missed or trigger by themselves**: open Settings, turn the mic on, and watch the level bar while you clap. Raise sensitivity if claps are missed. Switch to double clap if noises trigger it. Clapping needs a quiet room.

**Jarvis ignores what I said**: when no one has spoken to him recently, statements that are not commands are ignored on purpose, so a TV or a conversation in the room does not trigger answers. Start with "Jarvis, ...".

**Jarvis cuts me off or hears himself**: lower the speaker volume or use headphones. Say "Mute" to stop him mid-sentence.

**Brain chip states**
- `BRAIN: ONLINE (Gemini)`: connected; the name is the provider in use
- `BRAIN: NO API KEY`: the helper is running but has no usable key. Stop it, run `python jarvis_brain.py --setup`, and start it again. If you chose a provider with `--provider`, the key for that provider is the one needed.
- `BRAIN: OFFLINE`: the page cannot reach the helper. Is it running? Does the **Brain address** setting match its port?
- `BRAIN: DISABLED`: the Brain address setting is empty.

**Errors from the provider** (Jarvis says "My brain reported a problem, sir" followed by the reason; the helper window shows the same)
- "the API key was rejected": wrong or expired key, or a key for a different provider
- "model ... was not found": the model name is wrong or retired. Set `--model` to one your account can use (Gemini: try `gemini-4-hydrogen`).
- "the API key was rejected": the key itself is wrong, not the model. Use a key from aistudio.google.com/apikey (Gemini), console.anthropic.com (Claude) or platform.openai.com/api-keys (ChatGPT); a chat subscription is not an API key.
- "rate limiting this key or the quota is used up": wait, or check your billing and quota with the provider
- "could not reach ...": no internet connection, or a firewall is blocking the provider

**The helper will not start**: check `python --version` (3.8 or newer is needed). If it says the port is already in use, an earlier copy is still running: close that window, or start this one with `--port` (and change **Brain address** in Settings to match).

**The launcher says no working Python was found (or Windows says "Python was not found")**: Python is either not installed or only half set up. On Windows, open PowerShell and run `py --version`.
- If it says no runtimes are installed (this happens when only the *Python install manager* is installed), run `py install default`, then `python --version`, and start the launcher again.
- If `py` is not recognized at all, install Python 3 from <https://www.python.org/downloads/> and tick "Add python.exe to PATH".
- If you see "Python was not found; run without arguments to install from the Microsoft Store", Windows is running a stand-in `python.exe` shortcut instead of Python. Installing Python as above fixes it; you can also switch those stand-in entries off in Settings > Apps > Advanced app settings > App execution aliases.

**The launcher opens a page that does not load**: another program may be using port 8000. Close it, or use the "by hand" steps in Quick start with another port.

**The key wizard says "needs a terminal"**: run `python jarvis_brain.py --setup` in PowerShell, Terminal or a command prompt, not from inside an editor's output panel.

**I pasted a key and nothing appeared**: that is normal. The wizard hides it. Press Enter, and it reports how many characters it received.

**I want to change or remove my key**: `python jarvis_brain.py --setup` replaces it; `python jarvis_brain.py --forget-key` deletes the saved file. If an environment variable is also set, it wins over the file, so remove that too.

## What was tested, and what was not

Tested in the build environment:
- The command understanding, calculator, unit conversion, reminders and parsing: automated checks (about 110) all pass.
- The page in a headless Chrome with a fake microphone, fake speech output and mocked weather, Wikipedia and brain: typed and voice commands, the ignore-when-not-addressed rule, mute, watch mode and the settings all behave as described.
- The key setup: reading and writing the key file (quotes, comments, unknown lines, damaged file), file permission set to owner-only on Linux, environment variables overriding the file, the wizard (provider by number, detected from the key, wrong-provider key, rejected key, unavailable model, bad pastes, cancel) against mock servers, the *Set one up now?* prompt in a real pseudo-terminal, `--forget-key`, `--open`, the port-in-use message, and `start_jarvis.command` (it starts the page server and helper and opens the browser, and cleans up on exit). The wizard never prints the key.
- The helper against **mock servers imitating all three providers**: the request each provider expects (address, key header, message format), reading each provider's reply, mapping errors, provider selection (environment variables, `--provider`, `--model`), the origin check, the rate limit, input limits, and that keys and message text never appear in the log.

**Not tested** (the build environment has no microphone, speakers or open internet):
- `start_jarvis.bat` on Windows (the macOS / Linux launcher was tested on Linux only), and how Windows file permissions treat `jarvis_keys.env`
- Real speech recognition and real voices, and real claps
- Downloading and running the recognition models, and recognition quality on your camera
- Live weather and Wikipedia
- **Real calls to Claude, ChatGPT and Gemini.** The request formats follow each provider's documentation as of December 2026, but no real request was sent. If a provider rejects a request, the helper window shows the reason; please check the model name first.

## Credits and limits

Object recognition uses TensorFlow.js with the COCO-SSD and MobileNet models, so it knows common everyday objects (80 live-box classes and about 1000 broader categories). It will be wrong sometimes, especially with small, unusual or poorly lit things. The AI brain can also be wrong; Jarvis cannot see the camera through it or control your computer.

## Web version (optional)

`index.html` is a public, hosting-ready build of the same page. Instead of the Python helper, it lets each visitor paste their own
Claude, Gemini or ChatGPT key in Settings and talks to that service directly from the browser. Nothing runs on your side, and
no key is stored by the site. See `HOSTING.md` for GitHub Pages and Netlify steps. The local version (`jarvis2.html` +
`jarvis_brain.py`) is unchanged and remains the safer way to use your own key on your own PC.
