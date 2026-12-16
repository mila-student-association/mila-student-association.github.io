# Mila Student Association Website

This is the website of the Mila Student Association (AÉM): https://aem.quebec

The website exists in English and French. Most updates only need a small edit to a text file, in **both languages**.

- [Where to find what](#where-to-find-what)
- [How to make a change](#how-to-make-a-change)
- [Common updates](#common-updates)
- [Run the website on your computer](#run-the-website-on-your-computer)
- [Troubleshooting](#troubleshooting)
- [To do](#to-do)

## Where to find what

| I want to change... | Edit |
| --- | --- |
| The text of a page | `_texts/en/` and `_texts/fr/` |
| Team members | `_data/team.yml`, photos in `assets/images/team/` |
| The list on the Resources page | `_data/resources.yml` |
| The menu | `_data/navigation.yml` |
| The email or social media buttons in the menu | `_data/social.yml` |
| The text and link of the floating "Join AÉM" button | `_data/join.yml` |
| The land acknowledgement in the footer | `_data/footer.yml` |
| Small words such as "Website" or "Download / Link" | `_data/ui.yml` |
| A page's title or address | `_pages/en/` and `_pages/fr/` |
| The "page not found" page | `_pages/404.html` |
| The description shown by search engines | `_config.yml` (English at the top, French under "Defaults") |
| Colours, fonts and text size | `_sass/mystyles.scss` |

You should rarely need `_layouts/` and `_includes/`, which contain the page templates. Do not edit `_sass/bulma/` (the [Bulma](https://bulma.io/) design framework) or `_site/` (the generated website).

## How to make a change

1. Create a new branch. Do not work directly on `main`: whatever is on `main` gets published.
2. Make your change in English and in French.
3. Check the result by [running the website on your computer](#run-the-website-on-your-computer).
4. Open a pull request and, if you are unsure, please ask someone to review it, ideally including a French speaker.
5. Merge it into `main`. GitHub/Codeberg then updates the website, usually within a few minutes.

For a small text change you can skip the installation: open the file on GitHub/Codeberg, click the pencil icon, and choose to create a new branch when you commit.

Everything in this repository can end up in public. Do not add private documents or personal information, even temporarily: old versions stay in the history.

## Common updates

### Edit the text of a page

Every page has one text per language, with the same file name. For the About page these are `_texts/en/about.md` and `_texts/fr/about.md`.

The files start with a few lines between `---`. Leave them as they are, and write below them in [Markdown](https://www.markdownguide.org/basic-syntax/).


### Add a team member

1. Put a photo, ideally square, in `assets/images/team/`.
2. Add an entry to `_data/team.yml`:

```yaml
- fullname: Name Example
  photo: name_example.jpg
  alttext:
    en: Name smiling in front of a bookshelf
    fr: Name souriant devant une bibliothèque
  pronouns:
    en: they/them
    fr: iel
  affiliation: Université de Montréal & Mila
  bio:
    en: "Name is a PhD student working on machine learning."
    fr: "Name fait un doctorat en apprentissage automatique."
  email: none
  website: https://example.org
  linkedin: none
  twitter: none
```

- Write `none` if there is no photo, email, website, LinkedIn or Twitter. Do not delete the line, or an empty button or image appears.
- `alttext` describes the photo for people who cannot see it.
- `pronouns`, `affiliation`, `bio` and `alttext` can have one text per language, or a single text for both, as `affiliation` does here.
- The team is shown in random order, which changes each time the website is built.

To remove someone, delete their entry and their photo.

### Add a resource

Add an entry to `_data/resources.yml`. They are shown in the order of the file.

```yaml
- title:
    en: Annual Report
    fr: Rapport annuel
  link:
    en: https://example.org/report
    fr: https://example.org/rapport
  content:
    en: Our report for this year.
    fr: Notre rapport pour cette année.
```

If both languages use the same address, write it on one line: `link: https://example.org/report`.

To upload a PDF, put the file in `assets/documents/` and link to it with `link: /assets/documents/report.pdf`.

### Add a page

A page needs two files per language. This example adds a page called "Partners".

1. Create `_pages/en/partners.html`:

   ```yaml
   ---
   layout: text-page
   title: Partners
   lang: en
   translation_key: partners
   permalink: /en/partners/
   ---
   ```

2. Create `_pages/fr/partners.html`:

   ```yaml
   ---
   layout: text-page
   title: Partenaires
   lang: fr
   translation_key: partners
   permalink: /fr/partenaires/
   ---
   ```

3. Create `_texts/en/partners.md` with the English text:

   ```markdown
   ---
   lang: en
   translation_key: partners
   ---
   We work with these student unions.
   ```

4. Create `_texts/fr/partners.md` in the same way, with `lang: fr` and the French text.

5. To show the page in the menu, add it to `_data/navigation.yml`:

   ```yaml
   - key: partners
     name:
       en: Partners
       fr: Partenaires
   ```

The `translation_key` connects these files and makes the EN/FR button work, so it must be **exactly the same** in all of them.

### Change the address of a page

Change `permalink` in the page's file in `_pages/`, and add the old address so that existing links keep working:

```yaml
permalink: /en/about-us/
redirect_from:
  - /about
  - /en/about/
```

Keep any addresses already listed under `redirect_from`.

## Run the website on your computer

You need [Git](https://git-scm.com/), [Ruby](https://www.ruby-lang.org/en/documentation/installation/) (the website was last tested with version 3.0) and [Bundler](https://bundler.io/) (`gem install bundler`).

Once you have a copy of this repository, install everything else from inside its folder. You only need to do this once:

```
bundle install
```

Start the website:

```
bundle exec jekyll serve
```

Then open http://localhost:4000. The website rebuilds whenever you save a file; reload the page in your browser to see the change. Press `Ctrl+C` to stop.

Before you open a pull request, look at your change in both languages and in a narrow window (as on a phone), and click the EN/FR button.

## Troubleshooting

- **A change in `_config.yml` does not show up:** stop the website and start it again.
- **Menu links or the EN/FR button are outdated:** do not use the `--incremental` option, as it does not update all pages.
- **An error mentions a `.yml` file:** check that the indentation matches the other entries, using spaces and not tabs. Put texts that contain a colon followed by a space in quotes: `en: "Our goal: a better Mila"`.
- **A page has a title but no text:** `lang` and `translation_key` must be the same in the `_pages/` and `_texts/` files.
- **The EN/FR button is missing:** the page does not exist in the other language, or its `translation_key` is different.
- **A page is missing from the menu:** its `key` in `_data/navigation.yml` must be the same as its `translation_key`.

## To do

- [ ] Events page: add a calendar
- [ ] Homepage: add our partners (student unions, e.g. AÉDIROUM)
- [ ] Homepage: the English and French texts differ, decide on the last sentence (in or out?)
- [ ] Team page: divide the team into board and steering committee, and add past boards
- [ ] Resources page: upload the French version of the bylaws (only the English one is there)
- [ ] Resources page: check that these bylaws are the most up-to-date ones (there may be another version that was used for the official OBNL registration)
- [ ] Bylaws: replace the Google Drive links to the Democratic Rules of Order with a link to the entry on our Resources page
- [ ] Resources page: check if other documents should be added
- [ ] Resources page: decide if general assembly notes should be private or public (public notes can go on the website, private ones should probably live somewhere else)
- [ ] Contact page: add address etc.
- [ ] Team, Events, Resources and Contact pages: replace the placeholder texts, in English and French (the French versions are still partly in English)
- [ ] About page: ask a French speaker to check the French text, especially the FAQ
- [ ] Codeberg: find out how the website is built and published there, then update "How to make a change" above

## Credits

This website is based on the website of [Alex Hernandez-Garcia](https://alexhernandezgarcia.github.io/) and sites derived from it (ML4Cryo, Julia Kaltenborn's website). It is built with [Jekyll](https://jekyllrb.com/) and [Bulma](https://bulma.io/).
