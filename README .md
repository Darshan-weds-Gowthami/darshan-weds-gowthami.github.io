# Darshan and Gowthami's Wedding Invitation

A digital wedding invitation for **Darshan M.P. and Gowthami M.**
The wedding is on **Sunday, 6 December 2026**, at Viva Fern Leaf Resorts, Devarayanadurga, Tumakuru.

The invitation is a single web page. Guests open a link on their phone, tap a guitar, and the invitation plays out with music, flowers and the event details.

## Open the invitation

| Language | Link |
|---|---|
| English | https://darshan-weds-gowthami.github.io/ |
| Kannada | https://darshan-weds-gowthami.github.io/kn |

No app or login is needed. It works on phones, tablets and laptops.

## What a guest sees

1. **The opener.** Darshan and Gowthami play guitars in front of Mysuru Palace, drawn like a 3D pop up card.
2. **The strum.** Tapping either guitar starts the music. The palace lights come on and flower petals start to fall.
3. **The scroll.** The page then scrolls down by itself. Guests can also scroll by hand at any time.
4. **The coconut.** Breaking the coconut opens a lotus that shows the muhurtha date and time.
5. **The details.** The couple, the full event schedule, the venues with Google Maps buttons, and a countdown.
6. **Save the dates.** One button adds all six events to iPhone, Mac, Samsung or Outlook calendars. A Google Calendar list adds them one by one.
7. **The ending.** A photo of the couple seated in a flower decorated mandapa.

## What is in this repository

| File | What it does |
|---|---|
| `index.html` | The English invitation |
| `kn.html` | The Kannada invitation |
| `bgm.mp3` | The background music. Both pages share this one file. |
| `calendar-en.ics` | All six events for the English "Add to calendar" button |
| `calendar-kn.ics` | All six events in Kannada, for the Kannada button |
| `README.md` | This guide |

Each HTML file holds everything it needs: the drawings, the photos and the fonts are all built into the file. Only the music is kept separate.

## How it works, in plain words

Think of the page as a café menu with everything printed on it. The guest does not need to ask the kitchen for anything else.

* **HTML** is the menu itself: the text and the layout.
* **CSS** is the styling: the colours, the fonts and the 3D pop up effect.
* **JavaScript** is the waiter: it notices the guitar tap, starts the music, runs the auto scroll and cracks the coconut.
* **SVG** is how the pictures are drawn. The palace, the couple and the mandapa are made of shapes, so they stay sharp on any screen.

**GitHub Pages** is the free host. It takes the files in this repository and shows them on the web at the links above. There is no server, no database and no code running in the background.

## How to update the invitation

Follow these steps every time a file changes. They keep both links the same.

1. **Clear your Downloads folder.** Delete any old copies of `index.html`, `kn.html` or `bgm.mp3`. If you skip this, your computer may save the new file as `index (1).html`, and the site will break.
2. **Download the new files.**
3. In this repository, click **Add file**, then **Upload files**.
4. Drag the new files in.
5. **Check the names in the list.** They must match exactly: `index.html`, `kn.html`, `bgm.mp3`, `calendar-en.ics`, `calendar-kn.ics`. No brackets, no numbers.
6. Click **Commit changes**.
7. Wait 1 to 2 minutes. You can watch the progress in the **Actions** tab. A green tick means it is live.
8. Open the link in a fresh tab. If you still see the old version, press **Ctrl + Shift + R** to skip the saved copy.

A file with the same name replaces the old one. You do not need to delete anything first.

## If something goes wrong

| Problem | Likely cause | Fix |
|---|---|---|
| "404 File not found" on the English link | `index.html` is missing or misnamed | Check the file list. Rename `index (1).html` to `index.html` |
| "404" on the Kannada link only | `kn.html` is missing or misnamed | Same fix, for `kn.html` |
| "Add all to calendar" does nothing | A `.ics` file is missing, or the page is open inside an app like Instagram | Check both `.ics` files are uploaded. Open the page in Safari or Chrome |
| No music after the strum | `bgm.mp3` is missing or misnamed | Upload `bgm.mp3` again and check the name |
| The old version still shows | Your browser saved a copy | Press Ctrl + Shift + R, or open a private tab |
| The site does not update at all | The deployment is still running or failed | Open the **Actions** tab and wait for the green tick |

## GitHub Pages settings

These are already set. They are here in case they ever need checking.

* **Settings > Pages > Source:** Deploy from a branch
* **Branch:** `main`, folder `/ (root)`
* The repository name must stay exactly `darshan-weds-gowthami.github.io`. Renaming it changes the link.

## Privacy

* The pages ask search engines not to list them, so they should not appear in Google results.
* This repository is public, so anyone who finds it can see the files. Share the links only with guests.

## Credits

* **Fonts:** Amita for English (SIL Open Font License). Mallige and Kedage for Kannada (free fonts under the GPL).
* **Music:** A short clip of the song "Leja", used for a private invitation. All rights belong to its owners.
* **Photos:** Darshan and Gowthami.
* **Made by:** Mohit Kumar ([@mo-it](https://github.com/mo-it)), with help from Claude.

Wishing Darshan and Gowthami a lifetime of shared songs. 🌼
