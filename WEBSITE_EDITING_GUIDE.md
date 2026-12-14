# MERIT Website Editing Guide

This guide explains where and how to update every active part of the MERIT website. Jekyll, the site's static-site generator, turns these source files into the public website. Most routine edits are in Markdown or YAML files. Files in `_layouts/` and `_sass/` control the visual design and should be changed only for deliberate design work.

> Warning: Make a branch or backup before editing. YAML is sensitive to indentation, so keep the existing spacing exactly.

<!--ts-->

- [Quick workflow](#quick-workflow)
- [Source map](#source-map)
- [Common editing rules](#common-editing-rules)
- [Homepage](#homepage)
- [People](#people)
- [Research and projects](#research-and-projects)
- [Publications](#publications)
- [News](#news)
- [Gallery](#gallery)
- [Join Us and Teaching](#join-us-and-teaching)
- [Optional and hidden pages](#optional-and-hidden-pages)
- [Site-wide settings](#site-wide-settings)
- [Images and files](#images-and-files)
- [Check, commit, and publish](#check-commit-and-publish)
- [Troubleshooting](#troubleshooting)

<!--te-->

## Quick Workflow

1. Open the repository folder in VS Code or another editor.
2. Find the source file in the table below.
3. Make the smallest needed edit, keeping the current style and indentation.
4. Check changed image paths and links.
5. Format and preview the website when possible.
6. Commit and push to `main`. GitHub Actions builds and deploys the live website.

Useful Git commands:

~~~bash
git status
git add path/to/changed-file
git commit -m "Describe the update"
git push origin main
~~~

Run `git status` before committing. Avoid `git add .` unless every changed file belongs to the same update.

## Source Map

| Visible website area | Primary source file(s) | Use it for |
| --- | --- | --- |
| Homepage | `_pages/about.md`, `_layouts/about.liquid` | Director message, home news, conference logos, homepage behavior |
| People | `_pages/profiles.md`, `_pages/profile_*.md` | Director, current members, alumni, optional biographies |
| Research | `_pages/projects.md`, `_projects/*.md` | Research introduction, funding portfolio, project cards |
| Publications | `_pages/publications.md`, `_bibliography/papers.bib` | Publications introduction and individual papers |
| News archive | `_pages/news.md` | Full year-by-year News page |
| Homepage news | `_news/*.md` | Short recent announcements on the homepage |
| Gallery | `_data/gallery.yml`, `assets/img/gallery/` | Categories, images, captions, and alt text |
| Join Us / Teaching | `_pages/opening.md` | Recruiting cards, email links, courses, and ratings |
| Global identity | `_config.yml`, `_data/socials.yml` | Site title, site address, logo, and global contact links |

## Common Editing Rules

### Markdown and front matter

Most content files begin with a **front matter** block, the YAML between two `---` lines. Do not delete either line.

~~~yaml
---
layout: page
title: Example title
permalink: /example/
---

The text below this block is the page content.
~~~

Use Markdown for normal content:

~~~markdown
**bold text**
[link text](https://example.org)
![Meaningful image description](/assets/img/example.jpg)
~~~

### YAML

- Use two spaces for each nested level. Do not use tabs.
- Quote a value that contains `:`, `#`, or `&`.
- A leading `-` starts a new list item.
- Keep URLs and image paths on one line.
- Copy a nearby entry before editing it whenever possible.

~~~yaml
members:
  - name: Example Student
    email: example.student@uga.edu
    project: "Project title: with a colon"
~~~

### Dates, capitalization, and links

- Use `YYYY-MM-DD` where a field expects a date.
- Use full external URLs beginning with `https://`.
- Test each new link in a browser.
- Do not rename a file until every reference to its old filename has been updated.

## Homepage

**Content source:** `_pages/about.md`  
**Layout and animation source:** `_layouts/about.liquid` and related files in `_sass/`

The Markdown body of `_pages/about.md` is the **Message from the Director**. Edit this body to update the welcome text, director message, or research overview.

### Homepage front-matter fields

| Field | What it controls | How to use it |
| --- | --- | --- |
| `layout` | Page template | Keep `about` unless a developer is redesigning the page. |
| `title` | Browser/page metadata | Normally leave as `MERIT`. |
| `permalink` | Homepage URL | Keep `/`. |
| `nav` | Navigation entry | Keep `false` for the homepage. |
| `news` | Recent-news feed | `true` shows it; `false` hides it. |
| `announcements.scrollable` | Homepage news scrolling | Normally keep `true`. |
| `announcements.limit` | Number of homepage news entries | Set the maximum shown. |
| `latest_posts` | Latest-blog block | Enable only when the blog is actively used. |
| `selected_papers` | Selected-publications block | Enable only when that homepage block is wanted. |
| `social` | Social-links block | Enable only when that homepage block is wanted. |

### Conference logos

The `conference_logos` list controls the moving conference-logo strip. Upload the logo to `assets/img/conferences/`, then add an item:

~~~yaml
conference_logos:
  - image: conference-logo.jpg
    label: Conference Name
~~~

`image` is the filename relative to `assets/img/conferences/`. `label` is the visible caption.

### Homepage alumni data

`_pages/about.md` also contains an `alumni` list with `name`, `image`, and `bio`. This data is retained in the homepage source but is not rendered by the active homepage template. Public alumni updates belong on the People page. Restoring an alumni block to the homepage requires a change in `_layouts/about.liquid`.

### Changes that need template work

The main homepage headline, animated sections, card movement, and structural layout are in `_layouts/about.liquid`. Change this file only for an intentional visual redesign, then check desktop and mobile results before publishing.

## People

**Content source:** `_pages/profiles.md`  
**Template:** `_layouts/profiles.liquid`

The People page has three separate parts: `principal` for the director, `member_groups` for current members, and `alumni_groups` for former members. Copy a nearby block and change its values.

### Director fields

~~~yaml
principal:
  name: Dr. Hongyue Sun
  role: Associate Professor
  image: Hongyue_Sun.jpg
  email: hongyuesun@uga.edu
  office: 000 Example Building
  address: Athens, GA
  scholar: https://scholar.google.com/...
  content: profile_hongyue_sun
~~~

| Field | Meaning |
| --- | --- |
| `name` and `role` | Displayed director name and role. |
| `image` | Filename in `assets/img/`. |
| `email` | Address used by the Email link. |
| `office` and `address` | Displayed contact details. |
| `scholar` | Google Scholar URL. |
| `content` | Director biography filename in `_pages/`, without `.md`. |

The longer director biography is the body of the file named by `content`, for example `_pages/profile_hongyue_sun.md`.

### Current-member groups

Each item under `member_groups` has a `title`, optional `description`, and `members` list.

~~~yaml
- title: Undergraduate Students
  description: Current undergraduate researchers.
  members:
    - name: Example Student
      role: Undergraduate Researcher
      unit: College of Engineering
      image: example-student.jpg
      email: example.student@uga.edu
      focus: Robotics and manufacturing AI
      project: Example research project
      links:
        - label: LinkedIn
          url: https://www.linkedin.com/in/example
        - label: Website
          url: https://example.org
~~~

| Member field | Meaning |
| --- | --- |
| `name` | Member's displayed name. |
| `role` | Displayed role, such as `PhD Student` or `Undergraduate Researcher`. |
| `unit` | Optional degree program, department, or college. |
| `image` | Optional filename in `assets/img/`. Omit it to use initials instead. |
| `email` | Email used by the Email contact link. Use the supplied address, or follow the lab convention `FirstName.LastName@uga.edu` for current students. |
| `focus` | Optional short research-focus statement. |
| `project` | Optional current project. |
| `links` | Optional contact links. Use `LinkedIn`, `Website`, or a label containing `Portfolio`; other labels are not displayed by the current template. |

To move someone between current groups, cut the entire member block and paste it under the destination group's `members:` list. Do not leave a duplicate entry.

### Alumni groups

Alumni are grouped by `title`, such as `PhD Alumni` or `Undergraduate and Pre-College Alumni`.

~~~yaml
alumni_groups:
  - title: Undergraduate and Pre-College Alumni
    people:
      - name: Example Alum
        degree: BS in Mechanical Engineering, 2025
        image: example-alum.jpg
        affiliation: Example Company
        occupation: Research Engineer
        project: Example lab project
        links:
          - label: LinkedIn
            url: https://www.linkedin.com/in/example
~~~

| Alumni field | Meaning |
| --- | --- |
| `name` | Alumnus/alumna name. |
| `degree` | Degree and graduation year. |
| `image` | Optional filename in `assets/img/`. |
| `affiliation` | Current employer or institution. |
| `occupation` | Current role. |
| `project` | Work completed in the lab. The page displays this as `Projects:`. |
| `links` | Optional LinkedIn, Website, or Portfolio links. |

### Individual profile pages

Files such as `_pages/profile_nitesh_silwal.md` hold optional longer biographies:

~~~markdown
---
layout: page
title: Person Name
---

Biography text goes here.
~~~

These pages are not automatically linked from every People card. Add or edit one only when there is a direct page that should be maintained.

## Research and Projects

**Research page:** `_pages/projects.md`  
**Project entries:** `_projects/*.md`  
**Template/animation:** `_layouts/projects-scroll.liquid`

### Research introduction and funding portfolio

The Markdown body of `_pages/projects.md` is the research introduction. Its `funded_projects` front matter supplies the funding cards.

~~~yaml
funded_projects:
  current:
    - name: Project title
      agency: Funding agency
      role: PI
      award: "$100,000"
      period: 2025-2028
  completed:
    - name: Completed project title
      agency: Funding agency
      role: Co-PI
      award: "$75,000"
      period: 2022-2024
~~~

| Funding field | Meaning |
| --- | --- |
| `current` | List of active awards. |
| `completed` | List of completed awards. |
| `name` | Award or project title. |
| `agency` | Funding organization. |
| `role` | Lab/director role, such as PI or Co-PI. |
| `award` | Dollar amount or award description. Quote dollar amounts. |
| `period` | Award dates. |

The project-card order follows `importance` in the files under `_projects/`. Use distinct consecutive numbers to make the desired order clear.

### Individual project pages

Copy an existing `_projects/*.md` file to create a project:

~~~markdown
---
layout: page
title: Project Title
description: One-sentence project summary
importance: 5
category: research
link: /publications/#citation-key
img: /assets/img/research/project-folder/project-image.jpg
---

## Overview

Project description in Markdown.
~~~

| Project field | Meaning |
| --- | --- |
| `layout` | Keep `page`. |
| `title` | Project-card title. |
| `description` | Short card description. |
| `importance` | Sort order. |
| `category` | Keep `research` for this page. |
| `link` | Optional title/image destination. Use an internal `/publications/#key` link or an external `https://` URL. |
| `img` | Project graphic path, normally under `assets/img/research/`. |
| body | Longer project explanation. |

Use similarly sized landscape graphics so project cards remain visually uniform. If a diagram is replaced, update the image file and `img` path together.

## Publications

**Page source:** `_pages/publications.md`  
**Bibliography source:** `_bibliography/papers.bib`  
**Optional previews:** `assets/img/publication_preview/`

### Publication-page introduction

Edit `_pages/publications.md` for the introductory text, page-level Google Scholar link, and bibliography-search include. Individual papers come from `papers.bib`; do not manually list them in the Markdown page.

### Add or update a paper

Add a BibTeX entry to `_bibliography/papers.bib`. Copy the punctuation and author format of a nearby entry.

~~~bibtex
@article{surname2026shorttitle,
  title        = {Paper Title},
  author       = {Last, First and Last, First},
  journal      = {Journal Name},
  year         = {2026},
  volume       = {12},
  number       = {3},
  pages        = {1--10},
  doi          = {10.0000/example},
  html         = {https://doi.org/10.0000/example},
  abbr         = {Journal},
  bibtex_show  = {true}
}
~~~

| BibTeX field | Meaning |
| --- | --- |
| Entry type and key | Use `@article`, `@inproceedings`, and so on. The key must be unique. |
| `title`, `author`, `year` | Core citation metadata. |
| `journal` or `booktitle` | Publication venue. |
| `volume`, `number`, `pages` | Optional journal/proceedings details. |
| `doi` | Persistent DOI identifier when available. |
| `html` | Canonical paper or Google Scholar URL used for the paper title/link in the current bibliography style. |
| `pdf` and `arxiv` | Optional links to an uploaded PDF or arXiv record. |
| `preview` | Optional preview filename in `assets/img/publication_preview/`. |
| `abbr` | Short venue label. |
| `selected` | Optional flag for selected-paper displays. |
| `award` | Optional award or recognition text. |
| `bibtex_show` | Set `true` to let visitors reveal the BibTeX citation. |

Use the title's existing link rather than adding a separate Scholar button. Preview images are optional and should be paper-relevant graphics, not decorative icons.

## News

The website has two news sources that serve different purposes:

1. `_pages/news.md` is the complete News archive, organized by year.
2. `_news/*.md` supplies the short recent-news feed on the homepage.

Update both when a news item should appear in both places.

### Complete News archive

In `_pages/news.md`, add a new `<li>` under the correct year, newest first. Follow the nearest existing item.

~~~html
<li>
  <span class='news-label news-label-award'>[Award]</span>
  Dr. Sun received an example recognition from Example Organization.
  <span class='news-date-inline'>(2026/10)</span>
</li>
~~~

| Label | Typical use |
| --- | --- |
| `[Event]` | Conference attendance, workshops, or lab events. |
| `[Seminar]` | Invited talks and seminars. State that Dr. Sun presented when applicable. |
| `[Award]` with `news-label-award` | Honors, awards, grants, and recognitions. |
| `[Service]` with `news-label-service` | Editorial, committee, or professional service. |
| `[Media]` | Press or public coverage. |

Write formal, factual items and use the existing `(YYYY/MM)` date form.

### Homepage recent-news feed

Create the next available announcement file in `_news/`, for example `_news/announcement_19.md`:

~~~markdown
---
layout: post
date: 2026-10-01 09:00:00-0400
inline: true
related_posts: false
---

Dr. Sun received an example recognition from Example Organization.
~~~

| Field | Meaning |
| --- | --- |
| Filename | Use the next available `announcement_N.md` number. |
| `date` | Determines newest-first homepage order. |
| `inline` | Keep `true` for a compact announcement. |
| `related_posts` | Keep `false` for announcements. |
| body | Short homepage summary. |

The homepage shows no more than `announcements.limit` entries from `_pages/about.md`.

## Gallery

**Data:** `_data/gallery.yml`  
**Photo files:** `assets/img/gallery/`  
**Gallery styling:** `_pages/gallery.md`

Upload new photos to `assets/img/gallery/` first. Then add each photo to the appropriate category in `_data/gallery.yml`.

~~~yaml
- id: lab-facilities
  title: Lab Facilities
  images:
    - src: /assets/img/gallery/new-equipment.jpg
      alt: Laboratory equipment used for robotic testing
      caption: Robotic testing equipment
      featured: true
~~~

| Gallery field | Meaning |
| --- | --- |
| `id` | Unique internal category ID. Use lowercase words with hyphens. |
| `title` | Visible category heading. |
| `images` | List of photos in that category. |
| `src` | Full path beginning `/assets/img/gallery/`. |
| `alt` | Accurate non-decorative photo description for screen readers. |
| `caption` | Visible photo caption. |
| `featured` | Optional `true` for a wider featured card. Use sparingly. |

Keep the current category titles `Lab Facilities` and `Events and Gatherings` unless the gallery organization is intentionally changing. Do not add summary text, photo counts, collection labels, or category buttons unless the gallery design is being redesigned.

## Join Us and Teaching

**Source:** `_pages/opening.md`  
**Published URL:** `/teaching/`

This custom page contains both Join Us and teaching content. It has HTML, CSS, and Liquid code, so change only the text, link, icon, or repeated card relevant to the update.

| Area | What to edit |
| --- | --- |
| Page title, description, and navigation | Front matter at the top of `_pages/opening.md`. |
| Recruiting heading and introduction | The first `join-section` HTML block. |
| Join Us cards | Each card's icon class, `<h3>` title, and descriptive paragraph. |
| Email contact | The `mailto:` URL and linked `Email` text in the relevant card. |
| Join-page graphic | The `join-visual` background-image path. Upload the asset before changing this path. |
| Teaching heading and description | The teaching-section heading and paragraph. |
| Course cards | Icon, course title, course metadata, description, and rating stars. |
| Class rating | Use `fa-solid fa-star` for filled stars and `fa-regular fa-star` for empty stars. |
| Repeated teaching block | The `for copy in (1..2)` Liquid loop intentionally renders two card groups. Change it only if the duplicated design is no longer wanted. |

Reuse existing Font Awesome icon classes, such as `fa-solid fa-graduation-cap`, instead of adding custom SVG icons.

## Optional and Hidden Pages

These pages are present in the repository but currently hidden or not primary navigation pages. Update them only when they are intentionally activated.

| Page | Source | Content source/details |
| --- | --- | --- |
| Blog | `_pages/blog.md` | Posts are `_posts/YYYY-MM-DD-title.md`. Set `published: true` to publish the index. |
| CV | `_pages/cv.md` | Main data is `_data/cv.yml`; optional PDF files are in `assets/pdf/`. |
| Books | `_pages/books.md` | Book entries are in `_books/`. |
| Repositories | `_pages/repositories.md` | Repository lists are in `_data/repositories.yml`. |
| Dropdown example | `_pages/dropdown.md` | Sample navigation page; normally leave unpublished. |
| 404 page | `_pages/404.md` | Content displayed for an unknown URL. |

### Blog post template

~~~markdown
---
layout: post
title: Post title
date: 2026-10-01
categories: lab-news
description: Short summary
---

Post content in Markdown.
~~~

The filename must begin with the date, for example `_posts/2026-10-01-post-title.md`.

## Site-Wide Settings

### `_config.yml`

This is the global configuration file. A YAML error here can stop the entire site from building.

| Field/group | Use |
| --- | --- |
| `title`, `first_name`, `middle_name`, `last_name` | Site and owner identity. |
| `description`, `keywords`, `lang` | Browser and search metadata. |
| `logo`, `icon` | Site logo and browser icon paths. |
| `url`, `baseurl` | Production website address. Update them together only when hosting changes. |
| `navbar_fixed`, `footer_fixed`, `search_enabled` | Global layout and behavior settings. |
| `collections` | Defines source folders such as projects and news. Do not remove active collections. |

> Warning: Keep `url` and `baseurl` consistent with the deployed GitHub Pages address. A mismatch causes broken links and missing assets.

### `_data/socials.yml`

This controls global social/contact links. Common fields include `email`, `scholar_userid`, `orcid_id`, and `rss_icon`. Leave a field blank or remove it when that global link should not appear.

### Other data files

| File | Purpose |
| --- | --- |
| `_data/cv.yml` | CV/resume content used by the CV page and related workflows. |
| `_data/coauthors.yml` | Optional coauthor names and links in publications. |
| `_data/venues.yml` | Venue abbreviations/styles for bibliography entries. |
| `_data/citations.yml` | Automatically maintained citation data. Do not manually edit it unless intentionally overriding an automated workflow. |
| `_data/repositories.yml` | GitHub user and repository lists for the optional repositories page. |

## Images and Files

Use the content-specific asset folder:

| Asset type | Folder | Reference style |
| --- | --- | --- |
| Director and people photos | `assets/img/` | `image: person.jpg` in `_pages/profiles.md` |
| Project graphics | `assets/img/research/<project-folder>/` | `img: /assets/img/research/.../image.jpg` |
| Gallery photos | `assets/img/gallery/` | `src: /assets/img/gallery/image.jpg` |
| Conference logos | `assets/img/conferences/` | `image: logo.jpg` in `conference_logos` |
| Publication previews | `assets/img/publication_preview/` | `preview = {image.jpg}` in `papers.bib` |
| PDFs | `assets/pdf/` | Link as `/assets/pdf/file.pdf` |

Before adding an asset:

1. Use a short descriptive filename with lowercase letters, numbers, and hyphens where practical.
2. Verify the crop and orientation before uploading.
3. Optimize unusually large images so the site stays responsive.
4. Write meaningful alt text for public photos.
5. Confirm the filename and extension exactly match its reference.

## Check, Commit, and Publish

### Format and preview

Run Prettier before committing. The repository workflow rejects formatting errors.

~~~bash
npx prettier . --write
~~~

For a local preview, Docker is recommended:

~~~bash
docker compose pull
docker compose up
~~~

Open `http://localhost:8080` and check affected pages, image loading, navigation, and desktop/mobile layout. Stop the server with `Ctrl+C`.

For a production-style build when the environment is available:

~~~bash
bundle exec jekyll build
~~~

### Final review checklist

- [ ] YAML indentation and `---` front-matter markers are intact.
- [ ] Names, titles, dates, and email addresses are correct.
- [ ] Image paths and external links work.
- [ ] A moved person appears in only one appropriate group.
- [ ] A new news item appears in both `_pages/news.md` and `_news/` when it needs to be shown in the archive and on the homepage.
- [ ] Project `importance` values give the intended order.
- [ ] Prettier has been run.
- [ ] The site builds or has been previewed locally.
- [ ] `git status` shows only intended changes.

### Commit and deployment

~~~bash
git status
git add _pages/profiles.md assets/img/new-photo.jpg
git commit -m "Update lab member profiles"
git push origin main
~~~

Pushing to `main` triggers deployment. Check the repository's GitHub Actions page after pushing. A successful deploy can still take a few minutes to appear; use a hard refresh or private browser window if an old cached version remains visible.

## Troubleshooting

### An image is missing

1. Confirm the image exists in the expected `assets/img/...` folder.
2. Check that the extension and capitalization exactly match the reference.
3. Use `/assets/img/...` for `src` and `img` paths, except People-page `image` values, which use only the filename because the template adds `assets/img/`.

### A member card is missing a link

The current People template displays member links labeled `LinkedIn`, `Website`, or labels containing `Portfolio`. Rename the link label to one of those recognized forms.

### A news item appears on one page but not the other

The News archive and homepage feed use different files. Update `_pages/news.md` for the archive and add/update `_news/announcement_N.md` for the homepage.

### A publication is missing or its title link is broken

Check for balanced BibTeX braces and commas, a unique citation key, a year, and a valid `html` URL. Confirm any `preview` filename exists in `assets/img/publication_preview/`.

### The live site still shows an old version

1. Confirm the intended commit was pushed to `main`.
2. Check whether the deployment GitHub Action completed successfully.
3. Hard-refresh the browser or open a private window.
4. If an asset was renamed, search the repository for its old filename and update every remaining reference.

### GitHub Actions reports a formatting error

Run `npx prettier . --write`, inspect the resulting changes, and commit the formatting changes. Do not manually fight Prettier unless the relevant file has a documented ignore rule.
