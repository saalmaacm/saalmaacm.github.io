# How to edit and publish your portfolio

This folder is your whole website: `index.html` (the page) and the `images` folder (your photo and the charts). Nothing else is needed. You don't need to install anything. Everything below happens in your web browser.

---

## 1. Put it online for free with GitHub Pages (about 15 minutes)

1. **Make a GitHub account** at [github.com/signup](https://github.com/signup), or sign in if you already have one. Your username becomes part of your web address, so pick a professional one (for example `salmacharaf`).
2. **Create a repository** (GitHub's word for a project folder). Click the **+** at the top right, then **New repository**.
   - Repository name: type exactly `YOUR-USERNAME.github.io`, using your real username (for example `salmacharaf.github.io`).
   - Choose **Public**.
   - Click **Create repository**.
3. **Upload your files.** On the new repository page, click the link **uploading an existing file**.
   - Unzip `portfolio-site.zip` on your computer first.
   - Drag `index.html` **and** the whole `images` folder into the upload box. Drag the folder itself, not the files inside it, so the folder structure stays the same.
   - Click **Commit changes** (this means "save").
4. **Turn on the website.** Go to **Settings**, then **Pages** in the left menu. Under "Branch", choose **main** and **/ (root)**, then click **Save**.
5. **Wait 1 to 2 minutes**, then open `https://YOUR-USERNAME.github.io`. That's your website. Put the link on your CV and LinkedIn.

From now on, any change you save on GitHub shows up on the site within a minute or two.

---

## 2. Edit the text

1. In your repository, click `index.html`, then click the **pencil icon** (Edit) at the top right of the file.
2. Find the words you want to change. Use **Ctrl+F** (or **Cmd+F** on a Mac) to search.
3. Change only the words **between** the tags. For example, in
   `<h1>Numbers, but make them useful.</h1>`
   change only `Numbers, but make them useful.` and leave `<h1>` and `</h1>` alone.
4. Click **Commit changes**.

The grey lines that start with `<!--` and end with `-->` are notes for you. Visitors never see them. Look for the ones that say **EDIT**.

**Fix your LinkedIn link first.** Search for `linkedin.com/in/salma` and replace it with your real profile link. It appears once, in the contact section.

---

## 3. Swap in your photo

1. Choose a clear, well-lit photo. Portrait shape works best (taller than wide).
2. Rename the file on your computer to exactly `photo.jpg`.
3. In your repository, open the `images` folder, click **Add file**, then **Upload files**, and drag in your `photo.jpg`. It replaces the placeholder.
4. Click **Commit changes**.

If your photo is a `.png`, either convert it to `.jpg`, or upload it and change `images/photo.jpg` to `images/photo.png` in `index.html`.

---

## 4. Replace a sample chart with your real one

The charts on the site use sample numbers until you finish each project.

1. When a project is done, take a screenshot of your real Power BI or Tableau dashboard, or export a chart from Python, and save it as a `.png`.
2. Upload it to the `images` folder (for example `suppliers-dashboard.png`).
3. In `index.html`, find that project's line that says something like
   `<img src="images/chart-suppliers.svg" ...>`
   and change the file name to `images/suppliers-dashboard.png`.
4. Under "Results", replace `Coming soon.` with two or three sentences on what you found, and add the link to your code. There's a ready-made example line inside each project.
5. Change the status (for example `Starting first`) to `Finished`.
6. When **all** charts are real, delete the line that starts with "The charts show what each finished project will look like".

---

## 5. Add a new project (for example a university project)

Each project in `index.html` sits between two lines like these:

```
<!-- ================= PROJECT 1 START ================= -->
...
<!-- ================= PROJECT 1 END ================= -->
```

1. Copy everything from a **START** line down to its **END** line.
2. Paste it straight after another project's **END** line.
3. Change the number in the START and END lines, then change the text inside: the label line (`<p class="k">`), the title (`<h3>`), the question, the status, and the plan.
4. Change `id="..."` to a new short name with no spaces, for example `id="thesis"`.
5. Point the `<img src="...">` to your new chart in the `images` folder.
6. To delete a project, delete everything from its START line to its END line.

**Layout tip:** projects sit two per row. A project with `class="proj wide"` takes the whole row. Keep the regular (not wide) projects in pairs so the rows stay even. With 7 projects, for example, make one more of them wide.

---

## 6. Change the colours

Near the top of `index.html` there's a line starting with `:root{`. Change the colour codes there:
- `--plum:#8a2f62` is the accent colour (links, labels, the contact section).
- `--peach:#f3c7ae` is the soft second colour.
- `--bg:#fbf6f1` is the background.

You can pick colour codes at [htmlcolorcodes.com](https://htmlcolorcodes.com).

---

## If something breaks

On GitHub, open `index.html` and click **History**. You'll see every saved version, and you can copy back an older one. Most problems come from accidentally deleting a `<` or `>` or a closing tag like `</p>`.

## Prefer not to touch code?

Canva Sites, Notion or Carrd let you build a similar page by dragging and dropping. You'd rebuild it there by hand, using this page as the model.
