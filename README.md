<p align="center"><img src="docs/icon.png" width="128" alt="C31.localai icon"></p>

# C31.localai

Run AI models privately on your own Mac. C31.localai is a Mac app by [Company31](https://c31.ai) that gives you a chat window, agents that work in steps, image generation and editing, file uploads, answers from your own documents, web search, and the tools to tune and test each model. Your chats, pictures and files stay on your Mac.

**Watch the 75 second tour:** picking a model, chatting and searching your chats, agents, pictures, and letting the model use your Mac apps.

https://github.com/user-attachments/assets/e66e824b-5a60-415f-b9ac-34672d2bb6a3

![The chat screen](docs/chat.jpg)

## Contents

- [What is new in 1.6.1](#what-is-new-in-161)
- [What is new in 1.5.4](#what-is-new-in-154)
- [What is new in 1.5.2](#what-is-new-in-152)
- [What is new in 1.5.1](#what-is-new-in-151)
- [What is new in 1.3.2](#what-is-new-in-132)
- [What is new in 1.3.1](#what-is-new-in-131)
- [What is new in 1.3.0](#what-is-new-in-130)
- [What it does](#what-it-does)
- [What you need](#what-you-need)
- [Install](#install)
- [First launch and setup](#first-launch-and-setup)
- [Using the app](#using-the-app)
- [Where your files live](#where-your-files-live)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Update and uninstall](#update-and-uninstall)
- [Third-party software](#third-party-software)
- [Licence](#licence)

## What is new in 1.6.1

- **Preview panel.** Ask for a web page and it is written in the chat and shown working beside it. The panel opens by itself, shows the code while the model writes, then switches to the result.
- **More than pages.** Pictures (SVG), documents (Markdown) and tables (CSV) in an answer get a Preview button next to Copy.
- **Versions.** Ask for a change and the whole page is written again. Arrows step back and forward through every version in the chat.
- **Builder sites.** When the Builder agent writes a site into the work folder, the panel shows the real site and reloads as each file is written.
- **Save and export.** Save a preview as a file in the work folder, or open it in your browser to print it or save it as a PDF.
- **Private by default.** A previewed page runs apart from the app and cannot load anything from the internet until you tick Allow internet.
- **Better looking pages.** Page requests carry a short design brief, so the result is laid out and styled, not the bare browser look.
- **Hide and show.** A button hides the sidebar, and the Preview button hides the panel, so you can give the chat or the page the whole window.
- **Coloured code.** Code in the chat and in the panel's Code view is coloured for its language, with line numbers in the panel and a Wrap lines switch that fits long lines to the window.
- **Every file of a site.** For a site in the work folder, the panel lists its style and script files beside its pages, so you can read all of the code.
- **Planning is visible.** A page request opens the panel straight away and says the model is planning, which matters when Thinking is on.
- **Continue a cut off page.** If a page reaches its length limit, Continue writing adds the rest to the same page.
- **Move the window.** The window can be dragged by its top edge, and a double click there zooms it.

## What is new in 1.5.4

- **Model file names explained.** Every model file now carries a one line summary and a "What the labels mean" list in plain words: what 27B, Q4_K_M, IQ3_S, UD, BF16, mmproj, abliterated and the rest mean, and what each trades off.
- **Shown where you choose.** The explanation appears in the Hugging Face file list before you download, on each installed model, and in the image model file list.

## What is new in 1.5.2

- **Chats in the sidebar.** **New chat** is a button at the top of the sidebar, and your recent chats are listed under the tabs. One press reopens a chat from any tab. Command N also starts a new chat.
- **Search your chats.** A search box above the recent chats looks through titles and every message. **All chats** opens the full list, with the same search and the line where the words were found.
- **Prompts by the message box.** Saved prompts moved next to the paperclip, where they are used.
- **Faster work in other apps.** Text is typed many times faster, and a long text no longer has to be written twice.
- **You can see it working.** While the model writes a long text, the status line shows how many words it has so far.
- **1.5.3 fix.** On a short window the search box was squashed and the recent chats disappeared. The sidebar now keeps its shape and scrolls.
- **Saving works in Word.** A document written in Word was saved to the Desktop by name in our runs. Other apps may still stop at their save dialog.

## What is new in 1.5.1

- **Use my Mac, straight from Chat.** Type what you want done, for example "open Word and write a two verse poem", and the model opens the app and works in it. There is no agent to set up. A **Use my Mac** switch sits under the message box and switches itself on when your message asks for an app.
- **Any app you allow.** The model asks once before it uses each app, then before each action. **Allow all for this task** stops the questions until the task ends. Terminal, System Settings, password managers and code editors stay off limits.
- **Types into documents.** The model can type where the cursor is, which apps such as Word and Pages need.
- **A work folder you choose.** Pick the folder agents read and write in, for example a project folder, from the Agents tab or under the message box.
- **Builder.** A new ready-made agent writes a small website, script or app as files in the work folder. Asking for one in Chat goes to it by itself.
- **Fewer steps.** After each action the model is shown the window again, so tasks take about half the steps.
- **Known limit.** Saving a document through an app's own save dialog has not been proven on every app. If the model stops at the dialog, finish the save yourself.

## What is new in 1.5.0

- **Agents can see and use other apps.** Four new agent tools read the front window of an app as a list of its buttons, fields and text, and can press a button, type into a field and send a key. See [Letting an agent use other apps](#letting-an-agent-use-other-apps).
- **Limits built in.** An agent only touches the apps you tick for it, asks before every action unless you switch that off, never types into a password field, and stops at once when you press Control and Escape. Terminal, System Settings, password managers and C31.localai itself can never be chosen.
- **"Will it run" labels in model search.** Each Hugging Face search result, for chat and image models, now shows whether it runs on your Mac before you open it.
- **File lists open in place.** **Show files** now opens the file list directly under the repository you pressed, and it stays open.

## What is new in 1.4.0

- **Agents.** A new Agents tab lets you create helpers with their own instructions and tools. An agent works on a task in steps: it can search the web, read web pages, search your documents, do exact sums, read and write files in a work folder, and draw pictures. Four ready-made agents are included: Researcher, Document analyst, Writer and Illustrator.
- **History.** Every chat is saved on your Mac as you go. Reopen one from the sidebar, or press **All chats** to see or delete them.
- **Saved prompts.** Press **Prompts** in Chat to save a prompt you use often and put it back in the message box with one click.
- **New version notice.** The app checks GitHub for a newer version when it opens and shows a note in the sidebar. It never installs anything by itself, and you can switch the check off in Setup.
- **Agent tests.** A fourth test suite checks that a model uses tools properly.

## What is new in 1.3.2

The Models tab is reordered: the chat model search now sits directly under your chat models, the image model search under your image models, and downloads show near the top.

## What is new in 1.3.1

Version 1.3.1 is signed with a Developer ID and notarised by Apple, so it installs without a security warning. The app is otherwise the same as 1.3.0.

## What is new in 1.3.0

- **Images tab.** Describe a picture and an image model draws it on your Mac. Pictures are kept in a gallery with the settings that made them.
- **Picture editing.** Choose a picture, describe the change, and a model that can edit applies it. The original is kept.
- **Image model search.** A separate Hugging Face search that returns image models only, shows which files the app can run on your Mac, and labels uncensored models.
- **Explained image settings.** Steps, guidance, sampler, scheduler and low memory mode, each with a plain explanation and saved per model.
- **Context meter.** Shows how much of the model's window your chat is using before you send.
- **Rolling summary.** When a long chat no longer fits, the oldest turns are summarised so the conversation can continue.
- **Large attachments.** A file too big for the window is reduced to the passages that matter for your question.
- **Answer length.** Choose short, medium or long answers. A cut-off answer offers a Continue button.
- **Copy buttons.** Every code block and every answer has a Copy button.

## What it does

| Feature | What you get |
|---|---|
| Chat | A conversation with a model running on your Mac, with an optional "thinking" mode for harder questions. |
| Agents | Saved helpers that work on a task in steps, using web search, your documents, a calculator, files in a work folder and the image model. |
| History and prompts | Chats are saved on your Mac and can be reopened. Prompts you use often can be saved and reused. |
| Images | Draw pictures from a description and edit existing ones, with image models running on your Mac. |
| Context meter | See how full the model's window is, with automatic summaries of long chats and trimming of large files. |
| File uploads | Attach, drag or paste text, PDF, Word and Excel files, and images if the model can read them. |
| Your documents | Put files in a folder, index them, and the model answers from them and lists the passages it used. |
| Web search | A private search engine (SearXNG) that runs on your Mac, with no account and no subscription. |
| Several models | Install as many models as you like and switch between them. Each keeps its own settings. |
| Can it run? | Every model shows a rating for your Mac: runs well, memory tight, runs slowly, or will not run. |
| Model downloads | Search Hugging Face from inside the app, with separate searches for chat models and image models, and download with a progress bar. |
| Tuning | Context size, temperature, top P, top K, repeat penalty, answer length, system prompt and memory settings, with plain explanations. |
| Tests | Four built-in test suites to check a model still behaves after you change it. |

## What you need

- A Mac with Apple silicon (M1 or later). Intel Macs are not supported.
- macOS 13 or later.
- 16 GB of memory or more is recommended. 8 GB works with small models only.
- Free disk space for models, usually 2 to 20 GB each. Image models need 6 to 9 GB each.
- [Homebrew](https://brew.sh), used to install the model engine and web search.
- An internet connection for setup and model downloads. Chatting itself works offline.

## Install

1. Download **[C31.localai-1.6.1.pkg](https://github.com/c31labs/c31localai/releases/download/v1.6.1/C31.localai-1.6.1.pkg)** from the [latest release](https://github.com/c31labs/c31localai/releases/latest).
2. Double-click the file. The package is signed with a Developer ID and notarised by Apple, so macOS opens it without a warning.
3. Follow the installer. It shows the licence, asks for your Mac password, and puts C31.localai in your Applications folder. It installs nothing else.

To check your download is intact, run this in Terminal and compare the result:

```bash
shasum -a 256 ~/Downloads/C31.localai-1.6.1.pkg
```

```
ec8f138a859ad8af548d554f7c0ac1fbb3ce3307f930f15c314594b503898619
```

## First launch and setup

Open **C31.localai** from Applications or Spotlight.

If your Mac has never had Apple's developer tools installed, the app first offers to install Apple's Command Line Tools (a free download from Apple of about 1 GB). Press Install, follow Apple's prompt, then open the app again.

The app then opens on its **Setup** tab, a short checklist. Nothing is installed until you press its button.

| Item | Needed? | What pressing the button does |
|---|---|---|
| Model engine | Yes | Installs llama.cpp with Homebrew. Takes a few minutes. |
| A chat model | Yes | Takes you to the Models tab to choose and download one. |
| Document search model | Optional | Downloads a small model (0.3 GB) used to search your own files. |
| Web search | Optional | Downloads and configures SearXNG on your Mac. Takes a few minutes. |
| Image engine | Optional | Downloads stable-diffusion.cpp (50 MB) into the app's folder, used to draw pictures. |
| An image model | Optional | Takes you to the Models tab to install one. |

If the checklist says Homebrew is missing, install it from [brew.sh](https://brew.sh), then press **Check again**.

### Choosing your first model

![The Models tab](docs/models.jpg)

1. Open the **Models** tab. The top row shows your Mac's chip, memory and free disk.
2. Under **Find more chat models**, type a model name and press **Search**. Results come from Hugging Face, most downloaded first.
3. Press **Show files**. Each file is the same model at a different size. Larger files answer better and need more memory.
4. Pick the largest file rated **Runs well** for your Mac and press **Download**.
5. When it finishes, the model appears under **Chat models**. Press **Use this model**.

As a starting point: with 8 GB of memory look for models of 3B to 4B parameters, with 16 GB look at 8B to 14B, and with 24 GB or more look at 14B to 27B. The rating in the app is an estimate, not a measurement.

Some models on Hugging Face ask you to accept their terms on the model's page before downloading. The app tells you when that is the case.

## Using the app

### Chat

- Type and press **Enter**. Use Shift+Enter for a new line.
- **Thinking** makes the model reason before answering. It is slower and more accurate.
- **Web search** lets the model look things up. Writing "search the web for..." switches it on by itself.
- **My documents** makes the model answer from your indexed files.
- The paperclip attaches files. You can also drag files onto the window or paste them.
- **New chat** starts a fresh conversation. The model remembers nothing between chats, but the chats themselves are saved.
- **Recent chats** in the sidebar lists your latest chats, and the search box above it finds any chat by its words. **All chats** shows every chat and lets you delete one.
- **Prompts** holds prompts you have saved. Click one to put it in the message box.
- The **agent menu** hands your message to an agent instead of the plain model. See Agents below.
- **Length** sets how long answers are: short, medium or long. If an answer is cut off at the limit, press **Continue**.
- **Copy** buttons sit on every code block and under every answer.

### The context meter

A model can only hold a fixed amount of text at once, called its context window. The meter above the message box shows how much of it your chat, attachments and the room kept for the answer are using.

- When a long chat no longer fits, the app summarises the oldest turns and keeps the recent ones in full. A line in the chat marks where the summary starts.
- When an attached file is too large, the app keeps the passages most relevant to your question and tells you how many it used. Ask a specific question to get the right passages.
- Each attachment shows its size in tokens, the units the model counts in.

### Images

![The Images tab](docs/images.jpg)

1. In **Setup**, install the image engine. In **Models**, under **Image models**, press Install on a model. Z-Image Turbo is a good first choice (6.2 GB).
2. Open the **Images** tab, describe the picture and press **Generate**. A picture takes about one to two minutes on a recent Mac.
3. Click a picture in the gallery to see the description, model and settings that made it, reuse them, copy it, show it in Finder or delete it.

The chat model is unloaded while a picture is drawn and reloads with your next chat message. The sidebar shows which image model is in use while you are on the Images tab.

**Editing a picture.** Install a model marked "Edits pictures", such as FLUX.2 klein 4B (6.6 GB). Press **Edit a picture** to choose a file from your Mac, or **Edit this picture** on a gallery picture, describe the change, and press **Apply the edit**. The original is kept.

**Image settings.** Each image model keeps its own values, saved as you change them.

| Setting | What it changes |
|---|---|
| Shape | The proportions and size of the picture. Larger takes longer. |
| Seed | The random starting point. The same seed, description and settings give the same picture. |
| Leave out | Things you do not want in the picture. Fast models ignore it. |
| Steps | How many passes the model makes. More takes longer; fast models are built for a set low number. |
| Guidance | How strictly the picture follows your words. |
| Sampler and Scheduler | The method used at each step. Automatic suits the model. |
| Low memory mode | Builds the picture in tiles. Slower, and helps when large pictures fail. |

**Finding more image models.** Under **Find more image models** in the Models tab, search Hugging Face for image models only. The app lists the files it can run, the extra parts each needs, and whether it fits your Mac. Models without content filters are labelled "uncensored". You are responsible for what you create with them and for following each model's licence and the law where you live.

### Agents

<p align="center"><img src="docs/agents.jpg" alt="The Agents tab, with the four ready-made agents" width="820"></p>

An agent is a saved helper with its own instructions and a set of tools. Pick one from the agent menu in Chat, give it a task, and it works in steps until the task is done. Each step is listed above the answer, so you can see what it searched, read or wrote.

- **Ready-made agents.** Builder writes a small website, script or app as files in the work folder. Researcher looks a topic up on the web and reports with sources. Document analyst answers from your indexed documents and the files in the work folder. Writer drafts documents and saves them. Illustrator turns a rough idea into a detailed description and draws it.
- **Your own agents.** In the **Agents** tab, press **New agent**, give it a name, write its instructions in plain sentences, and tick the tools it may use. Give an agent only the tools its job needs: a model chooses better with fewer.
- **Tools.** Search the web, read a web page, search my documents, calculate, list files, read a file, write a file, and draw a picture. Web search, documents and pictures need the matching part of Setup to be done first.
- **The work folder.** Agents read and write files only in one folder, `~/C31.localai/workspace` unless you choose another with **Choose the work folder**. Point it at a project folder when you want a website or an app built there. An agent cannot reach any other folder on your Mac, and the home folder itself and settings folders cannot be chosen.
- **Ask before writing files.** With this on, the agent shows you each file and waits for your yes before saving it. It is on by default.
- **Most steps.** The limit on how many tool uses an agent may make before it must answer, from 1 to 20.

Agents run on the active chat model, and how well they work depends on it. Larger models handle long tasks better. Small models can lose track after a few steps. The **Agents** test suite shows how a model copes. A web page an agent reads is treated as information only, but a model can still be misled by what it reads, so check an agent's work before relying on it.

### Letting an agent use other apps

The model can work in another Mac app for you, for example to write a document, make a note, fill in a form or read a figure from a window.

**The quick way: Use my Mac.** After step 1 below, go to Chat and type what you want done, such as "open TextEdit and write a shopping list". The **Use my Mac** switch under the message box turns on by itself when your message asks for an app, or you can switch it on. The model asks before it uses each app and before each action; **Allow all for this task** lets it carry on without asking until the task ends.

**Your own agent.** To give an agent of your own the app tools and a fixed list of apps, follow all four steps.

1. In **Setup**, under **Seeing and using other apps**, press **Ask macOS for the permission** and switch C31.localai on under Accessibility in System Settings. Only you can switch this on. Quit and reopen the app afterwards.
2. Open the app you want the agent to use. In **Agents**, edit or create an agent and tick the app tools: **See an app's window**, **Press a button in an app**, **Type into an app** and **Send a key to an app**.
3. Under **Apps this agent may use**, tick the apps it may touch. Tick as few as the job needs.
4. Choose the agent in Chat and give it the task. It shows a card before each press, each text and each key, and waits for **Allow**.

What to know:

- The agent reads a window as text through the macOS Accessibility interface. It takes no screenshots, so it cannot see pictures, and apps that draw their own controls may show little.
- An agent of your own works in the front window of the ticked apps only. Use my Mac works in any app you allow when asked. Terminal, System Settings, Keychain Access, password managers, code editors and C31.localai itself can never be used.
- It never types into a password field. Fill those in yourself.
- Press **Control and Escape** at any time to stop it.
- Leave **Ask before each action** on. A local model makes mistakes, and text inside a window could try to mislead it. Do not point an agent at an app where a wrong press would cost you something.
- Text the agent reads from a window goes to the model on your Mac. If the same agent also has the web tools, it could use what it read in a search, so give an agent the app tools or the web tools, not both, unless you need both.

### Documents

1. Open the **Documents** tab and press **Open the documents folder**.
2. Put your files there: text, Markdown, PDF, Word (.docx, .doc, .rtf, .odt) and Excel (.xlsx, .xlsm).
3. Press **Index documents now**. Do this again whenever you add or change files.
4. In Chat, switch on **My documents** and ask your question. The answer lists the passages it used, and says so when your files do not cover the question.

### Settings

![The Settings tab](docs/settings.jpg)

Each model has its own settings. Changed rows are marked, and nothing applies until you save.

| Setting | What it changes |
|---|---|
| Temperature | How varied the wording is. Lower is steadier, higher is more inventive. |
| Top P and Top K | How wide a choice of words the model considers. |
| Repeat penalty | Discourages repeating the same words. 1 is off. |
| Longest answer | A cap on answer length. -1 means no cap. |
| Thinking by default | Whether new chats start with thinking on. |
| System prompt | Standing instructions the model reads before every chat. |
| Context size | How much text the model can hold at once. Larger needs more memory. |
| Flash attention, memory cache type, parallel chats | How the model is loaded. The defaults suit most Macs. |

Press **Save and reload model** to apply. Reloading takes up to a minute.

### Tests

The **Tests** tab runs four suites against the active model: 12 basic tasks, 15 hard tasks, 8 document search questions on built-in sample files, and 8 agent tasks that check tool use. Run them after changing settings or switching model. Answers that a rule cannot judge are marked **Read** for you to check yourself.

### Marking a model as abliterated

"Abliterated" models have had their refusals removed. The Models tab lets you label any model as abliterated or standard, so you always know which kind you are talking to. Such a model will answer questions a standard model declines, including unsafe ones. You are responsible for how you use it.

## Where your files live

The app creates a **C31.localai** folder in your home folder.

| Folder | Contents |
|---|---|
| `~/C31.localai/models` | Your model files (.gguf). A file you put here appears in the Models tab. Image models are in `models/image`. |
| `~/C31.localai/images` | The pictures you make, each with a small file recording its settings. |
| `~/C31.localai/engine` | The image engine, if you installed it. |
| `~/C31.localai/documents` | Your own files for "My documents". |
| `~/C31.localai/workspace` | The work folder agents read from and write to. |
| `~/C31.localai/data` | Settings, saved chats, saved prompts, agents, the document index, test results and logs. |
| `~/C31.localai/searxng` | The web search engine, if you set it up. |

To keep this folder somewhere else, quit the app, move the folder, and write its new full path into a plain text file at `~/Library/Application Support/C31.localai/home`.

## Privacy

Your chats, pictures, attached files, documents and settings stay on your Mac. The app has no account, no analytics and no telemetry. The model runs locally and the app's own server listens on your Mac only.

The app contacts the internet only for these things:

- **Model search and downloads** go to Hugging Face.
- **Web search**, when switched on, sends the search query (not your chat) from the SearXNG engine on your Mac to public search engines.
- **Agents** with the web tools send search queries the same way, and fetch the web pages they choose to read.
- **Agents with the app tools** read windows on your Mac only. Nothing they read leaves your Mac unless the same agent also has the web tools and uses what it read in a search or page request.
- **The new version check** asks GitHub for the latest version number when the app opens. It sends nothing about you or your Mac, and can be switched off in Setup.
- **Setup** downloads llama.cpp and Python through Homebrew, and SearXNG and the image engine from GitHub.

## Troubleshooting

| Problem | What to do |
|---|---|
| macOS says the package cannot be opened | Download it again from the release page; version 1.3.1 and later are notarised by Apple. For older versions, right-click the file and choose Open. |
| The app asks for Apple's developer tools | Press Install, finish Apple's prompt, then open the app again. |
| "Homebrew is needed first" | Install Homebrew from brew.sh, then press Check again in the Setup tab. |
| The model is slow or the Mac stutters | The model is too large for your memory. Close other apps, lower the context size in Settings, or choose a smaller file. |
| Generate says the image engine is missing | Install it in the Setup tab, then install an image model in the Models tab. |
| A picture fails or the Mac slows badly while drawing | Choose the Small shape, switch on Low memory mode, or close other heavy apps. |
| "Apply the edit" is greyed out | No installed model can edit. Install one marked "Edits pictures". |
| A download stops | Start it again from the Models tab. It resumes where it stopped. |
| "My documents" finds nothing | Press Index documents now after adding files, and check the document search model is installed in Setup. |
| Web search returns nothing | Open the Documents tab and check the Web search panel. Public search engines sometimes limit requests; try again later. |
| Something else | Logs are in `~/C31.localai/data/logs`. |

## Update and uninstall

**Update:** download the newer package and install it over the old one. Your models, documents and settings are kept.

**Uninstall:** quit the app and drag C31.localai from Applications to the Trash. To remove your data too, delete the `~/C31.localai` folder and `~/Library/Application Support/C31.localai`. llama.cpp and Python, if installed through Homebrew, can be removed with `brew uninstall llama.cpp`.

## Third-party software

C31.localai does not include the following. It installs or downloads them at your request, and each remains under its own licence.

| Software | Used for | Licence |
|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Running the models | MIT |
| [SearXNG](https://github.com/searxng/searxng) | Web search | AGPL-3.0 |
| [Homebrew](https://brew.sh) | Installing the above | BSD 2-Clause |
| [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | Drawing and editing pictures | MIT |
| nomic-embed-text v1.5 | Document search | Apache-2.0 |
| AI models from Hugging Face | Chat and images | Each model's own licence. Read it on the model's page. |

## Licence

Copyright © 2026 Company31 (C31). C31.localai is licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/) (CC BY-NC-ND 4.0). The full text is in [LICENSE](LICENSE).

- You may copy and share C31.localai, unchanged, for non-commercial purposes, with credit to Company31.
- You may not use it commercially without written permission from Company31.
- You may not distribute modified versions.

For commercial licensing, contact Company31 through [c31.ai](https://c31.ai). The software is provided as is, without warranty.
