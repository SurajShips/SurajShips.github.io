# How to edit your website

Your site is built from plain text files. Change a file on GitHub, save it, and the live site updates by itself in about a minute. No software to install.

## Make an edit (2 minutes)

1. Go to **github.com/SurajShips/SurajShips.github.io** and sign in.
2. Click the file you want to change (see the table below).
3. Click the **pencil icon** (Edit this file), top right of the file.
4. Change the text.
5. Click **Commit changes…**, then **Commit changes** again. That's "save".
6. Wait about a minute, then refresh **surajships.github.io**.

To check progress, open the **Actions** tab: a green tick means the update is live, a red cross means something broke (see "If something breaks").

## Which file holds what

| To change… | Edit this file |
| --- | --- |
| Your name, title line, email, LinkedIn, location, Google title/description, menu | `_config.yml` |
| Your booking link (Calendly) for every "Book a call" button | `_config.yml` → `booking_url` |
| Home page: headline, intro, the four big numbers, featured cards (and their tags), "What I work on" chips, quote | `index.md` |
| Testimonials on the home page | `_data/testimonials.yml` |
| Writing notes | the `_posts` folder (one file per note) |
| Work page: the list of case studies | `work/index.md` |
| Case study 1 (M2P) | `work/m2p-microfinance-los.md` |
| Case study 2 (FinBox) | `work/finbox-multi-lender-orchestration.md` |
| Case study "At a glance" box and tags | the `snapshot:` and `tags:` lines at the top of each case study file |
| Case study diagrams | `_includes/visuals/mfi-journey.html` and `_includes/visuals/multi-lender.html` |
| Services | `work-with-me.md` |
| About story | `about.md` |
| Career timeline, skills, education | `experience.md` |
| Contact page | `contact.md` |
| Resume PDF | `assets/Suraj_Singh_Resume.pdf` (see below) |
| Site colour | `assets/css/style.css` → change `--accent: #1f4fd1;` to another colour code |

## The two parts of each page file

Every page file starts with a block between two `---` lines, then the page text:

```
---
title: "About"
heading: "I build financial products by…"
---

## Where I started

I began my career in business development…
```

- **Top block (between the `---` lines):** short settings like the title and headline. Change only the words **inside the quotes**, and keep the quotes. If your text itself needs a double quote, use a single quote (') instead.
- **Below the block:** normal text. `## ` starts a heading, `- ` starts a bullet point, `**words**` makes words bold, and `[link text](https://address)` makes a link. Leave a blank line between paragraphs.

## Common jobs

**Add your Calendly link.** Open `_config.yml` and change `booking_url: ""` to your link, for example `booking_url: "https://calendly.com/your-name/intro-call"`. Every "Book a call" and "Discuss a project" button then opens your calendar, and the Contact page shows it embedded. Until then, those buttons open an email to you.

**Change a number on the home page.** In `index.md`, edit the `figure` and `label` lines under `stats`.

**Replace your resume.** Open the `assets` folder, click **Add file → Upload files**, and upload your new PDF named exactly `Suraj_Singh_Resume.pdf`. It replaces the old one. Remove your phone number first, since the file is public.

**Add a third case study.** Copy `work/m2p-microfinance-los.md` (open it, click the copy-raw button, then in the `work` folder use **Add file → Create new file**), name it something like `work/new-project.md`, and change the text. Then add a card for it in `work/index.md`, copying one of the existing `<a class="card" …>…</a>` blocks.

**Add a testimonial.** Open `_data/testimonials.yml` and follow the example in the file. The "What people say" section appears on the home page as soon as there is one quote. Use real quotes only, with permission.

**Show the Writing section.** It's hidden for now. To turn it on: in `writing/index.md` and in each note in `_posts`, delete the `published: false` line; then in `_config.yml` add a menu item under `navigation` (label "Writing", url "/writing/"). Only notes without `published: false` appear.

**Write a new note.** In the `_posts` folder, use **Add file → Create new file** and name it with the date first, like `2027-01-15-my-title.md`. Copy the top block from an existing note (title, summary, read_time), then write the note below it. It appears on the Writing page and, if it's one of the latest two, on the home page.

## If something breaks

A red cross in the **Actions** tab means a file couldn't be read. It's almost always the top block: a missing quote, or a line that lost its indentation. Open the file you last changed, click **History**, compare with the previous version, and fix or undo it. The live site keeps showing the last working version until you do.

You can always ask Claude: "Here's my site repo, change X".

## Using your own domain later

Buy a domain (e.g. surajsingh.in), then in this repository go to **Settings → Pages → Custom domain**, type the domain and click **Save**. GitHub shows the DNS records to add at your domain registrar. Tick **Enforce HTTPS** once it's available. Also update `url:` in `_config.yml` to the new address.
