# Weaving Ashrei

An interactive study of Ashrei (Psalm 145 with its liturgical frame) as a woven text. It takes two figures, and the ways of praying the psalm described around them, from David R. Blumenthal's essay ["Praying Ashrei: Meditations on Psalm 145"](http://davidblumenthal.org/AshreiArticle.html) and turns them into things you can hover, tap, play and turn.

**Live page:** <https://hbleiberg.github.io/Weaving-Ashrei/>

The whole project is one file, `index.html`. There is no build step and nothing to install.

## The four views

### Threads (after figure 3)

The 24 lines of the prayer, with a thread from each word to the next word that shares its root. 103 of the 171 words belong to one of 26 repeated roots.

- Hover or tap a word, a thread or a root chip to follow that root alone. Tap again to release it. Several roots can be held at once.
- Line style shows how often a root returns: solid for five times or more, dashed for three or four, dotted for twice.
- **Recite slowly** walks through the prayer word by word. As each root word is said, every other occurrence of it lights up, including the ones still ahead.

### Weave (after figure 4)

Odd lines run across and even lines run down, crossing as a plain weave: each thread passes over one and under the next. Threads are numbered 1 to 24 at the end where they start.

- Hover or tap a thread to lift its line out.
- **Weave line by line** adds the lines one at a time, in order.

### Spiral

One line to each full turn of a coil. Every line starts at the same seam, so the first words stack in a column and the alphabetical acrostic runs straight down it.

- Drag sideways, or use the left and right arrow keys, to read along the spiral. Up and down move one line.
- **One circle at a time** shows a single verse as a level ring, replaced by the next verse when you come full circle.
- **Recite around the spiral** draws one line per turn while the view turns with it.
- **Step inside** puts you within the coil, just inside the near wall, looking across.

### Sphere

Odd lines circle the sphere horizontally. Even lines circle it vertically: overhead, down the front, underneath, and up the far side. Crossings are woven over and under, as in the flat weave.

- Drag, or use the arrow keys, to turn it.
- **Step inside** moves you to the center, where every word faces you.
- **Wind line by line** draws each ring in order.

### Across all four

- A reader panel shows the line you are on (its reference and a working English translation) and the root you picked (its gloss, its count, and where it falls in the acrostic).
- Roots and lines picked in one view stay picked in the others.
- In the spiral and the sphere the text is written on the inside. From in front you look through the faint near threads at the far wall. Each line begins at its bold word.
- Light and dark themes follow the system setting, and motion is reduced when the system asks for that. `Esc` clears the selection.

## Running it

Open `index.html` in a browser.

The page loads two typefaces from Google Fonts (Frank Ruhl Libre for the Hebrew, IBM Plex Sans for the interface) and falls back to system fonts without a connection. It loads nothing else.

To put it on the web, serve the file from any static host. On GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Editing it

Everything on the page is worked out at load time from the text in the HTML, so most changes are small.

- **The text.** Each of the 24 lines is a `<p class="ln">` inside `#psalm`, and each word is a `<span class="w">`.
- **Which words are linked.** A linked word carries `data-r` (a root key from the table below) and `data-h` (that root's thread color, 1 to 8). Add or remove those two attributes and the threads, counts, chips, line styles and all four views follow. The sentence in the page footer that says "26 roots in all" is plain text and has to be changed by hand.
- **Roots and translations.** Near the top of the script, `ROOTS` maps each key to its Hebrew label, English gloss and color, and `LINES` holds each line's reference and translation. A new root key needs an entry in `ROOTS`.
- **Layout.** `weaveLayout` places the words of the flat weave so that none collide and none covers a crossing where the other thread is on top. `orbPlace`, `orbProject` and `coilProject` are the geometry of the sphere and the spiral. They are plain functions with no dependencies.
- **Color.** The theme tokens are at the top of the first `<style>` block, with separate light and dark values. The eight thread colors `--d1` to `--d8` were chosen by script to stay distinguishable under red-green color blindness in both themes. No view relies on color alone, because every thread joins identical words.

## The text and the roots

- The text is Psalm 84:5, Psalm 144:15, Psalm 145:1–21 without its superscription, and Psalm 115:18.
- It is set without vowels, with the divine names written as they are in Blumenthal's figures.
- Words are linked when they share a root. Particles such as את are left unlinked.
- The English is a plain working translation written for this page, for orientation only.

| Root | Gloss | Times | Key | Forms in the text |
|---|---|---:|---|---|
| כל | all, every | 17 | `kol` | בכל · לכל · כל |
| ה׳ | the Name | 11 | `hashem` | שה׳ · ה׳ · י־ה |
| הלל | praise | 5 | `hll` | יהללוך · ואהללה · ומהלל · תהלת · הללוי־ה |
| מלך | king, kingdom | 5 | `mlk` | המלך · מלכותך · מלכותו · מלכות |
| ברך | bless | 5 | `brk` | ואברכה · אברכך · יברכוכה · ויברך · נברך |
| עולם | forever, all time | 5 | `olm` | לעולם · עלמים · עולם |
| עשה | do, deeds | 5 | `asa` | מעשיך · מעשיו · יעשה |
| עד | ever | 4 | `ad` | ועד |
| גדל | great | 4 | `gdl` | גדול · ולגדלתו · וגדלתך · וגדל |
| דור | generation | 4 | `dor` | דור · לדור · ודר |
| אשרי | happy | 3 | `ashr` | אשרי |
| שם | name | 3 | `shm` | שמך · שם |
| גבורה | might | 3 | `gbr` | וגבורתיך · וגבורתך · גבורתיו |
| כבוד | glory | 3 | `kvd` | כבוד · וכבוד |
| דבר | speak, word | 3 | `dbr` | ודברי · ידברו · ידבר |
| חסד | love, devotion | 3 | `hsd` | חסד · וחסידיך · וחסיד |
| עם | people | 2 | `am` | העם |
| אלקים | God | 2 | `el` | אלקיו · אלקי |
| הדר | splendor | 2 | `hdr` | הדר |
| ירא | awe | 2 | `yra` | נוראתיך · יראיו |
| אמר | say | 2 | `amr` | יאמרו |
| טוב | good | 2 | `tov` | טובך · טוב |
| צדק | righteous | 2 | `tzdk` | וצדקתך · צדיק |
| רחם | mercy | 2 | `rhm` | ורחום · ורחמיו |
| רצון | will, favor | 2 | `rtz` | רצון |
| קרא | call | 2 | `kra` | קראיו · יקראהו |

## Where it departs from the source

- **The links are by shared root.** The lines in figure 3 were drawn by hand and may join different words in places.
- **The weave is regularized.** Figure 4 prints the horizontal and vertical text over each other. Here the words are spaced along each thread so that every one stays legible.
- **The spiral and the sphere are built from the written descriptions alone.**
- **Direction.** Blumenthal has you circle clockwise. Hebrew read from the center of a ring runs to the left, so the spiral and the sphere wind counterclockwise to keep the text readable from inside.
- **The spiral's inside view** stands just within the near wall instead of at the exact center, where the words at the edges of the frame ballooned.

## Testing status

- Threads, weave and sphere were checked in still renders in Chrome, at desktop width in the light theme and at phone width in the dark theme.
- The spiral was checked in still renders at desktop width in the light theme only. Its inside view was adjusted after that and has not been looked at since.
- The layout and geometry functions were checked numerically: no overlapping words, reading direction right to left, nothing mirrored.
- Not yet tested live: dragging, the step-inside transitions, the slow turning and the play buttons in motion.
- Not yet tested at all: Safari and Firefox.
- On a phone the flat weave and the sphere seen from in front are small. Use **Enlarge** on the weave and **Step inside** on the sphere.

## Sources and credits

- David R. Blumenthal, ["Praying Ashrei: Meditations on Psalm 145"](http://davidblumenthal.org/AshreiArticle.html), for figures 3 and 4 and the ways of praying the psalm. The same passage appears in his ["Praying the Prayerbook"](http://davidblumenthal.org/PrayingthePrayerbook.html).
- Typefaces: [Frank Ruhl Libre](https://fonts.google.com/specimen/Frank+Ruhl+Libre) and [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans), both under the SIL Open Font License.
