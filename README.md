# Night Sky: a fill-in e-portfolio template

A one-page portfolio website that you **fill in**, not build. You write plain text in one file, `index.md`, and GitHub Pages turns it into a designed web page for free.

You need a free GitHub account and a web browser. You do not need to install anything: a phone is enough.

Step-by-step help with screenshots: the free handout on the [design gallery](https://digiedupath.github.io/e-portfolio-designs/).

The text in this template belongs to **Amna Elnour, a fictional student**. You replace her text with yours, one section at a time.

> [!WARNING]
> **Everything in this repository is public.**
> A free GitHub Pages site needs a public repository. Anyone can see every file in it, every change and every old version, not only your web page. Deleting something later does not remove it from the history.
> Put here only what you are happy for anyone in the world to see. Read [Stay safe](#stay-safe) before you start.

> [!IMPORTANT]
> **Free, as is, and at your own risk.**
> You decide what you share, whether you publish and which tools and AI chats you use. You are responsible for your own online safety, your account and everything in your repository. The author is not responsible for any outcome of using this template. See [Licence](#licence).

## Make it yours in four steps

1. **Copy the template.** On the template page, tap **Use this template**, then **Create a new repository**.
   - Repository name: `portfolio` (or `YOUR-USERNAME.github.io` for a shorter link).
   - Leave the description empty. Choose **Public**. Tap **Create repository**.
   - If you are reading this in your own repository, you have already done this step.
2. **Check Pages.** In your new repository, open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to **main** and the folder to **/ (root)**. Tap **Save**.
3. **Edit index.md.** Open the file `index.md` and tap the pencil icon (**Edit**). Replace **one** section of Amna's text with yours. Tap **Commit changes…**, write a short message such as `Add my About section`, then tap **Commit changes**.
4. **See your page.** Wait 1–2 minutes. Your link is at the top of **Settings → Pages**, for example `https://YOUR-USERNAME.github.io/portfolio/`. Open it, and reload it after each change.

Repeat steps 3 and 4 for each section. Small steps are easier to check and to fix.

## How to write in index.md

| You type | You get |
|---|---|
| `# Amna Elnour` | your name, once, at the top |
| `## Projects {#projects}` | a section. Change the words, keep `{#projects}` |
| `### Household slow sand filter` | an item: a project, a job or a degree |
| `- Excel and Google Sheets` | a point in a list (a dash and a space first) |
| `*Tools: Excel*` | a grey line for places, dates and tools |
| `**Arabic**` | bold text |
| `<your.name@example.com>` | an email link |

- Leave one empty line between paragraphs, headings and lists.
- Keep the labels in curly brackets, such as `{#about}`. They tell the design how to show each section. Without its label, a section still appears, in a plainer style.
- To remove a section, delete its `##` line and all its text, down to the next `##`.
- To add a section, copy one, change the words and give it a new label, such as `{#volunteering}`.
- Do not use the `|` sign in your text, because it can turn a line into a table. Use `·` or `–` instead.

## Stay safe

**Never put these on your page, in any file here, or into an AI chat:** your phone number, home address, the name of your camp or shelter, ID or passport numbers, date of birth, names of family members, passwords or bank details.

Because this repository is public:

- **The history is public.** Every version of every file stays visible, even after you change or delete it. Commit messages are public too.
- **Keep your email address private.** Before your first change, tap your profile picture, then **Settings → Emails**, and check that **Keep my email addresses private** is ticked. Otherwise your email address can be recorded in every change you make on the website.
- **Your GitHub profile is public:** your username, name, photo, bio and location. Fill in only what you are happy to share.
- **Do not upload documents** such as a CV file, certificates or transcripts. They often show a date of birth, ID numbers or an address. Write "available on request" instead.
- **Photos can carry hidden location data.** Read the photo steps below before you add one.
- **`show_in_search: false`** in `_config.yml` only asks search engines not to list your page. It does not make the page private: anyone with the link can open it.

## When you are stuck, ask an AI tool (HELP)

Use a free AI tool, for example Duck.ai (duck.ai, no account needed). Do not paste private information. Ask about one small thing at a time:

> **H**ere's what I'm doing: I am editing `index.md` for my GitHub Pages portfolio on my phone.
> **E**xactly what I see: (copy the error message, or describe the screen)
> **L**ist what I tried: (one or two things)
> **P**lease give me beginner steps, one at a time.

Check every answer yourself. AI tools can be wrong.

## Optional changes

### Colours

Open `_config.yml` and change the three colours. Keep the quotation marks and the `#`.
Night Sky has a dark background: choose a **light** main colour and a very light soft colour, so that the text stays easy to read.

### Arabic

- **Arabic only:** in `_config.yml`, change `lang: en` to `lang: ar`, then write the text in `index.md` in Arabic. The page turns right to left, and the buttons and notes change to Arabic.
- **English and Arabic:** keep `index.md` in English. Add a new file named `ar.md` (**Add file → Create new file**) and write the Arabic version there, with the same `#` signs and `{#…}` labels. Each page then shows a button that opens the other language.

### A photo instead of your initials

A photo is optional. Think first: a photo makes you easier to recognise, and it stays in the public history even if you delete it later.

1. Prepare a small photo without location data, for example by taking a screenshot of the photo and cropping it. Rename it `photo.jpg` (or `photo.png`).
2. Upload it: **Add file → Upload files**, choose the photo, then **Commit changes**.
3. In `index.md`, add this line under your name: `![Photo of me](photo.jpg)`. The photo appears in place of your initials.

## If something goes wrong

- **The page shows "404":** wait two more minutes, then check step 2. Check the link: it ends with your repository name, for example `/portfolio/`.
- **A change does not show:** wait, then reload. Open the **Actions** tab: a red ✗ means the update failed. Open it, copy the error message and ask your AI tool with the HELP prompt.
- **A section lost its style:** put its label, such as `{#projects}`, back at the end of the heading line.
- **A line turned into a table:** remove the `|` sign.
- **The photo does not show:** the name in `index.md` must match the file name exactly, including capital letters: `photo.jpg` is not `Photo.JPG`.
- **The note about Amna stays on the page:** some of her text is still there. Find it and replace it.

## Licence

The Night Sky design is © 2026 Elena Paspel and licensed under CC BY-NC-SA 4.0, with an extra permission: you may use it free for your own personal portfolio, without credit. Your words and photos belong to you. See [LICENSE.md](LICENSE.md).

The template is provided free of charge and as is, without any warranty. As far as the law allows, the author is not liable for any loss, damage or harm that results from using it. Each person who uses it is responsible for their own online safety and for what they publish.
