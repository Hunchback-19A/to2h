# TO2H

This is a small website made of ordinary HTML files. There is no build step, no database, and no account system. English pages sit in this folder. Chinese pages sit in `zh`. If you can edit a text file and refresh a browser, you can maintain it.

The pages are an invitation to look at a question: modern life is very good at producing specialized knowledge, and the arrangements that connect that knowledge do not always keep pace. The site does not claim that the question has been settled, and it does not claim membership, institutional standing, or a named staff. Placeholders in square brackets mark facts that have not been supplied.

## Put the site on the internet

These steps publish the folder you have now, so anyone with the address can open it in a browser. You do not need to buy a domain name. GitHub hosts the files and gives you an address that ends in `github.io`.

The address has two parts. `your-name` is the username you choose when you sign up. `to2h` below is only an example of a repository name. A repository is the copy of this folder that lives on GitHub.

- English home: `https://your-name.github.io/to2h/`
- Chinese home: `https://your-name.github.io/to2h/zh/`

The repository has to be public. A public repository means every file you upload can be opened by its address, even when no page links to it. Read the “Leave these files out” list before you upload.

### 1. Make a GitHub account

1. Go to [https://github.com/signup](https://github.com/signup).
2. Create a username, a password, and an email address. Confirm the email. GitHub will not turn the site on until the email is confirmed.

### 2. Create an empty public repository

1. Go to [https://github.com/new](https://github.com/new).
2. Under **Repository name**, type a short word with no spaces, such as `to2h`. This name becomes part of the web address.
3. Choose **Public**.
4. Leave **Add a README** unchecked. This folder already has one, and you will upload it in the next step.
5. Leave the license menu on **None**. One license cannot cover this folder. Your own pages still have no named copyright holder. The font, the brain model, and the seal horns already have their own permissions, and a repository license would claim you can replace those.
6. If GitHub asks for a hash algorithm, leave it on **SHA-1**. That choice only decides how Git labels each saved copy. It is not a license, and visitors never see it. SHA-256 is a preview, and you cannot switch later.
5. Click **Create repository**.

### 3. Upload the site from the GitHub website

On the new repository page, click **uploading an existing file**.

Drag these items from the folder that contains `index.html` onto that page. Drag the folders themselves, so the files inside them keep their places.

- The folders `assets`, `library`, `work`, and `zh`
- Every HTML file in the main folder: `index.html`, `about.html`, `hypotheses.html`, `policies.html`, `principles.html`, and `inquiry.html`
- `README.md`
- `.nojekyll`

Leave these out of the drag. They are working files, not pages.

- The `References` folder. It holds PDFs of other people’s books and papers. Uploading them publishes those copies.
- Every Word file: `Prompt.docx`, the files whose names start with `Website`, and any file whose name starts with `~$`.
- The large gecko scan, the TIFF whose name starts with `Gecko_guttatus`. The site uses the small `assets/images/gecko.png` instead.

`assets` must include `assets/models/brain-male.glb`. The hypotheses page needs that file. `.nojekyll` is an empty file. It tells GitHub to serve these HTML files as they are.

At the bottom of the upload page, replace the summary with `First copy of the site`. Click **Commit changes**.

### 4. Turn on the website

1. You are already on the repository page. Open **Settings**, then **Pages**, in the left sidebar.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set the branch to **main** and the folder to **/ (root)**. Click **Save**.
4. Stay on that page. After a minute or two, refresh it. A box near the top shows the site address, and it says the site is live.

GitHub’s first build can take up to a few minutes. If the address opens and shows a “404” page, wait two minutes and refresh once. Then check that `index.html` is in the repository and that Pages is set to `main` and `/ (root)`.

### 5. Open the site

Open the address from the Pages settings.

- The English site is that address.
- The Chinese site is the same address with `zh/` on the end.

Click through Home, About, Hypotheses, Library, Work, and Policies in both languages. The pictures, the seal, and the brain model should load. If a picture is missing, that file was left out of the drag in step 3.

### When you change a page later

1. Edit the file on your computer and save it.
2. On GitHub, open the repository and go to the folder that holds that file. A Chinese page is inside `zh`. A picture is inside `assets/images`.
3. Choose **Add file → Upload files**, and drag in the new copy. The name and folder have to match the old file, or the site will keep the old one and add a second file.
4. Write a short summary, such as `Update the Chinese caption`. Click **Commit changes**.
5. Wait a minute, then refresh the live page. If the old page is still there, refresh again with Ctrl+F5.

## If you only need to change a sentence

1. Open the HTML file for that page in a text editor.
2. Find the paragraph. Comments that begin with `EDIT:` mark the regions meant to be updated.
3. Change the words. Save the file.
4. Preview with the local server described below, then refresh the browser.

Leave the tags (`<p>`, `<a href="...">`, and so on) in place. Those tags are the structure. The words between them are the content.

## What is in this folder

| File | What it is |
| --- | --- |
| `index.html` | English homepage, including the winter-forest picture |
| `zh/index.html` | Chinese homepage, including the painting for 《北中寒》 |
| `about.html` | What the initiative is, and the seal |
| `principles.html` | How ideas are approached |
| `inquiry.html` | The overlapping subjects |
| `library/index.html` | The reading room |
| `work/index.html` | Work this initiative publishes itself |
| `policies.html` | Accuracy, citation, copyright, privacy, and tools |
| `assets/css/style.css` | The only stylesheet: type, color, and layout |
| `assets/images/stamp.svg` | The seal used on the About page |
| `assets/images/homepage-winter-forest.webp` | The English homepage drawing |
| `assets/images/bei-zhong-han.webp` | The Chinese homepage painting |
| `Stamp.jpg` | The hand drawing the seal follows |
| `Coin-from-Knossos-Crete-with-labyrinth-190-100-BC-drawing-after-photograph-in-Kern.png` | The labyrinth drawing the seal's center follows |

The same navigation is copied at the top of every HTML file, and a shorter list is copied in every footer. If you add, rename, or remove a page, update both lists in every file. Pages inside `library/` and `work/` link upward with `../`, as in `../about.html` and `../assets/css/style.css`. Pages in the main folder link without `../`, as in `about.html`.

Text in square brackets, such as `[address to be added]`, is a placeholder. When you have the real information, replace the words inside the brackets. If that text should look like ordinary prose, also remove `class="placeholder"` from the tag around it.

Do not add a personal name, account, or email unless you have decided that the detail should be public.

## Colors and type

The look of the pages is set once, at the top of `assets/css/style.css`. The text color is a pine green, `#263B3B`. The page background is a cool off-white. The only strong color on the homepage is the cabin roof, `#C47745`. Body text uses a plain system font. Titles use Palatino when the computer has it, and Georgia when it does not.

Change a color there if you want it to change everywhere. You do not need to edit each page.

## The gecko

`assets/images/gecko.png` is one animal from an old print, set level so it rests on its feet, with all four feet. It sits beside “A place to begin” on the About page, next to the paragraphs on Bruno Latour. The four feet are the point. The climb is a relation among them, which is why the picture is there: a way of seeing mediation, not a claim that Latour drew a gecko.

The full sheet is the TIFF in this folder, `Gecko_guttatus_-_1700-1880_-_Print_-_Iconographia_Zoologica_-_Special_Collections_University_of_Amsterdam_-_UBA01_IZ12300105.tiff`. The pages do not load that file. It is about 25 MB. Leave it out of the published site unless you specifically want the whole scan online.

The sheet is labeled *Gecko guttatus*, Daud., with *Platydactylus* crossed out above the name and “Ind. orient.” written beside it. The catalog record dates the print between 1700 and 1880 and files it as UBA01 IZ12300105, box 47, item 123.02.049, in the Iconographia Zoologica at the Special Collections of the University of Amsterdam. That record gives the later name *Gekko gecko*. The print is in the public domain, and the scan on Wikimedia Commons is a straightforward photograph of it. The address is in the reference list.

The cut was made by a script that stays on this computer, next to the seal scripts, and is not part of the site:

`C:\Users\elain\Desktop\Fun\seal-construction\extract_gecko.py`

To replace the gecko, put a new picture at `assets/images/gecko.png` or change the `src` in `about.html`, and rewrite the `alt` text and the caption so they still describe the picture.

A one-footed frog was tried and then taken off the pages. The unused cut, `assets/images/frog.png`, is not linked. The script that made it, `extract_frog.py`, and its source scan, `wallace-frog.jpg`, stay in the seal-construction folder and are not part of the site.

## Change the homepage picture

The English homepage picture is a pen-and-ink winter forest. The cabin roof is the only color. The file is `assets/images/homepage-winter-forest.webp`. The Chinese homepage uses a different picture, `assets/images/bei-zhong-han.webp`, and its caption is in `zh/index.html`.

1. Put the new image in `assets/images/`.
2. In `index.html`, find `<figure class="hero">` and change the `src` of the image.
3. Rewrite the `alt` text so it describes what a person would see.
4. Set `width` and `height` to the image's pixel size.
5. Update the caption under the image if the picture's subject changed.

Use a picture you made, or one made for this site. Do not add a photograph or illustration you do not have permission to publish.

## Add a library entry

The library links out to books and papers. It does not host copies of them. In `library/index.html`, copy the block below and place it above the heading "How an entry is shaped". Fill in only details you can verify. If you cannot confirm a legitimate link, keep the link marked unset. Do not upload a copied book or journal article.

```html
<article class="entry">
  <p class="entry-meta">
    <span>Author</span>
    <span>Year</span>
    <span>Book</span>
  </p>
  <h2>Title</h2>
  <p>A short note on why the work is here, and what it might be read beside.</p>
  <ul class="tag-list">
    <li>Subject</li>
  </ul>
  <p><a href="https://example.com">Publisher or open copy</a></p>
</article>
```

## Add something to Work

In `work/index.html`, add the piece under Published, In progress, or Notes, and say which of those it is. Name a speculation as a speculation. Link to a file only if this initiative has the right to share it. Put that file in a folder such as `work/files/` and link to it with a relative path, such as `files/note.pdf`.

## The seal

The seal on the About page is `assets/images/stamp.svg`. It is a printed circular mark in the same pine ink as the text, `#263B3B`, on a transparent background. It is meant to read like the stamp on a diploma: one color, a firm outer circle, and lettering set on arcs.

On the page it is shown at `15rem` wide (about 240 pixels at a usual browser setting). The file itself is a square of 500 by 500 units. The alternative text and the caption are in `about.html`, inside `<figure class="seal">`.

The caption glosses the Greek line as "The Arbitrators of Nature and Society." That gloss is the site's own wording. The four characters on the upper arc are TO2H, the name of the initiative. The site does not expand those four characters into a longer phrase.

### What each part is doing

The parts sit in layers, from the outside inward.

**The outer circle** is the edge of the stamp. An earlier thin inner circle was removed because it ran across the tops of the letters.

**TO2H** sits on the upper arc, in Palatino, turned to follow the circle. A small diamond stands just outside T, and another just outside H. Each diamond is turned so that one tip points along that letter's baseline, toward the letter.

**The Greek line** sits on the lower arc: οἱ διαιτητές τῆς Φύσεως καὶ τοῦ Νόμου. Letters within a word stay separate, with a small gap. The gap between words is wider, so the seven words can be told apart. The line stays inside the outer circle and clear of the wave bands.

**The wave bands** take the place of the inner circles that diploma seals sometimes draw around the lettering. Two lines follow the outer circle. Between them, every other interval is filled with short vertical strokes, as in `Stamp.jpg`. The bands begin as a single line between the horn tips and become a pair of lines beyond that. They stop where they would cover the horns, the labyrinth, or the letters.

**The horns** are empty outlines, not filled shapes. Their roots begin low, beside the outer wall of the labyrinth, and the tips gather under the numeral 2. The curves follow that outer wall until they leave it.

**The labyrinth** is the center. It is the circular, walkable kind used on coins of Knossos: one path, with an opening. The opening is lined up under the 2. It is drawn from the Kern coin drawing named below, and it sits a little low in the circle so that it stays off the horns.

### Requirements if the seal is redrawn

Keep these if you replace or revise the picture:

- One ink color, `#263B3B`, and a transparent background.
- A single outer circle, with the whole design inside it.
- TO2H on the upper arc and the Greek sentence on the lower arc, both turned to the circle.
- Letters that do not touch each other, do not cross the circle, and do not cross the wave bands. Keep a wider space between words than between letters.
- Diamonds beside T and H, each turned so a tip follows that letter's curve and points toward the letter.
- Wave bands that follow the outer circle, with every other interval hatched by short vertical strokes, and with no stroke laid on top of the horns, the labyrinth, or the letters.
- Horns as open line drawings, roots low beside the labyrinth, tips meeting under the 2.
- A circular Knossos labyrinth with one walkable path and the opening under the 2.

The letters and the labyrinth are drawn into the SVG file, including some embedded pictures. Changing a word inside `stamp.svg` with a text editor is not a reliable way to edit the seal. The practical way to replace it is to substitute the whole file, keep the name `stamp.svg`, and then raise the cache number described next.

### Seeing a new seal after you replace the file

Browsers remember images. `about.html` loads the seal as `assets/images/stamp.svg?v=99`. The `?v=99` is only a label. When you replace the file, change `99` to a higher number, such as `100`. Then refresh the About page. Also update the `alt` text on that image if the picture's contents changed, and keep the caption in step with the Greek line.

## Where the pictures come from

Three pictures governed the seal. Two further sources govern the lettering and the idea named on the About page.

**`Stamp.jpg`**, in this folder, is the drawing the seal follows. It is the design original: the circle, the placement of TO2H and the Greek line, the diamonds, the horns gathered under the 2, and the hatched wave bands used in place of an inner ring. It is an unpublished project drawing, so it is described here rather than listed as a published book.

**The labyrinth drawing** is the file `Coin-from-Knossos-Crete-with-labyrinth-190-100-BC-drawing-after-photograph-in-Kern.png`. The file name dates the coin to 190–100 B.C.E. and says the drawing follows a photograph in Kern. A published figure that uses this same caption identifies that photograph as Kern (1982), Figure 57. The English edition (Kern, 2000) is the easier book to find. Use the drawing as the model for the path. Do not put a scan of the book page on the website.

**The horns** were traced from a picture file kept outside this folder: `minotaur_horns_by_phoenixignis_d7q0hy8-fullview.jpg`, on the desktop. That file name is the form DeviantArt uses for a download of a picture by the user phoenixignis. The date, the exact title, and the license were not saved with the project, so they are not guessed here. The seal keeps a one-color outline of the horn shapes and leaves the interior empty. Do not add the original colored file to this folder unless you have permission to publish it.

**The lettering** uses Palatino, the typeface Hermann Zapf designed for the Stempel foundry (Zapf, 1950). On the seal the letters are drawn as shapes inside the SVG, so a visitor does not need the font installed to see them. On the pages, Palatino is requested and Georgia is the fallback.

**The About page** names Bruno Latour as one starting point, for his attention to relationships among people, technologies, institutions, and knowledge, and for the idea that people already mediate the relations between nature and society rather than handing those relations to a transcendent authority. The page also says that Latour is not an authority whose conclusions have to be accepted. Two books a reader can use for that starting point are listed below (Latour, 1993, 2004).

A few construction images also sit in `assets/images/`: `kern-maze.png`, `horn-left.png`, `horn-right.png`, `horn-outline.png`, and `stamp-drawing.png`. The pages do not display them. They are the pieces from which the seal was assembled. Because they are inside this folder, publishing the folder makes them reachable by their addresses.

## Scripts that built the seal

Three Python scripts built the seal. They stay on this computer, in a folder next to the website, and they are not part of the site:

`C:\Users\elain\Desktop\Fun\seal-construction`

* `extract_ref_horns.py` reads the horn picture on the desktop and keeps the outline.
* `place_kern_maze.py` places the Knossos labyrinth and the horns, and writes `assets/images/stamp.svg`.
* `ring_waves.py` paints the wave bands into that same file.

Do not copy these scripts into the website folder, commit them, or send them out with the site. Running `place_kern_maze.py` or `ring_waves.py` rewrites the live seal. They need Python with Pillow, NumPy, and SciPy. Scratch pictures they write stay in that same folder.

## Preview on your computer

Opening an HTML file by double-clicking it can make links between folders behave differently from the published site. Use a small local server instead.

1. Install Python if you do not already have it. The command below is part of a normal Python install.
2. Open a terminal in this folder.
3. Run:

```text
python -m http.server 8765
```

4. Visit `http://localhost:8765/`.
5. Check the page you changed, and also any other page that shares its navigation or its picture.
6. Stop the server with Ctrl+C when you are finished.

## Publish with GitHub Pages

The links are relative, so the same files work at the root of a site or in a project subpath such as `/repository-name/`.

1. Put the files in the repository you intend to publish.
2. In the repository settings, open Pages.
3. Publish the branch and folder that contain `index.html`.

Before you publish, look through the folder. Do not commit private notes, the original prompt, or reference files that should not be public. In particular, leave the original horn picture out of this folder unless its license allows publication. The reading room should link out to legitimate sources rather than include those files.

## References

Kern, H. (1982). *Labyrinthe: Erscheinungsformen und Deutungen: 5000 Jahre Gegenwart eines Urbilds*. Prestel.

Kern, H. (2000). *Through the labyrinth: Designs and meanings over 5,000 years*. Prestel.

Latour, B. (1993). *We have never been modern* (C. Porter, Trans.). Harvard University Press. (Original work published 1991)

Latour, B. (2004). *Politics of nature: How to bring the sciences into democracy* (C. Porter, Trans.). Harvard University Press. (Original work published 1999)

phoenixignis. (n.d.). *Minotaur horns* [Digital illustration]. DeviantArt. Local file: `minotaur_horns_by_phoenixignis_d7q0hy8-fullview.jpg`. The publication date and license were not recorded with this file.

*Gecko guttatus* [Print]. (1700–1880). Iconographia Zoologica, Special Collections of the University of Amsterdam. https://commons.wikimedia.org/wiki/File:Gecko_guttatus_-_1700-1880_-_Print_-_Iconographia_Zoologica_-_Special_Collections_University_of_Amsterdam_-_UBA01_IZ12300105.tif

Zapf, H. (1950). *Palatino* [Typeface]. Stempel.
