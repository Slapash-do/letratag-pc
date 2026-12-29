# LetraTag 200B editor for PC

[🇫🇷 Français](README.md) · 🇬🇧 English

A simple web page to **design and print labels on a DYMO LetraTag 200B from a PC**, over Bluetooth, without the mobile app.

![Screenshot of the editor](capture.png)

> ⚠️ Personal project, built for my own needs (with help from the Claude AI). It is **not official and not supported by DYMO**. It works for me, with no guarantee: a printer firmware update could break it. The interface is in French.

## ✨ Features

- ✏️ One label per line, two lines on the same label with `|` (e.g. `Office | Drawer 2`)
- 🔢 Quantity from 1 to 100 (quick buttons 10 / 20 / 30 / 40), printed one after another on a single strip with a cut mark
- 🔤 Font choice (fonts installed on the PC), bold, italic, underline, inverted text, letter spacing
- ⭐ Small decorative symbol (star, heart, ball…), frame, today's date
- 📏 Fixed length (e.g. 30 mm), adjustable margins before and after
- 👀 Preview of every label before printing
- 💾 "Mes étiquettes" (My labels): save labels with their formatting, reprint in one click, export and import to a file
- 🎨 "Style appli Dymo" button that mimics the look of the official app

## 🧰 Requirements

- A **DYMO LetraTag 200B** (the Bluetooth model). Other label makers are not supported.
- A **PC with Bluetooth** (built-in or USB dongle)
- **Google Chrome** or **Microsoft Edge**. Firefox does not support Web Bluetooth.

## 🚀 How to use

1. Open the online page (GitHub Pages link in the "About" section of this repository), or download `index.html` and open it in Chrome or Edge.
2. Turn on the label maker and **close the LetraTag Connect app** on your phone (only one connection at a time).
3. Click **Connecter l'étiqueteuse** (Connect) and pick "Letratag…" in the list.
4. Type your labels, check the preview, click **Imprimer** (Print).

Nothing is installed and nothing is sent over the Internet: everything runs in your browser, and saved labels stay in that browser.

## 🛠️ Troubleshooting

- Nothing prints, text cut off or upside down: open **Réglages avancés** (Advanced settings): flip, mirror, packet size.
- Batches don't print: choose "Une impression par copie" (one print per copy) next to the quantity.
- The log under the preview shows what the printer replies.

## 🤖 For another Bluetooth label maker

This code only speaks the LetraTag 200B's "language". Another model needs its own Bluetooth protocol. You can give this code to an AI as a starting point, but without that protocol it won't work.

## 🙏 Credits

- The LT-200B Bluetooth protocol comes from the open source project [thermal-label/letratag](https://github.com/thermal-label/letratag) (MIT license). Thanks to them!
- Page written with help from Claude (Anthropic).
- DYMO and LetraTag are trademarks of their respective owners. This project is not affiliated with them.

## 📄 License

MIT: free to use, modify and share. See [LICENSE](LICENSE).
