# Neural Circuits & Algorithms website

Source for https://neural-circuits-and-algorithms.github.io.

The site is a [Jekyll](https://jekyllrb.com/) site, originally forked from an early (~v0.3.x) version of the
[al-folio](https://github.com/alshedivat/al-folio) theme. The source lives on the `main` branch, and the built
site is published from the `gh-pages` branch (see [Deploy](#deploy)).

# Common Use Cases

## Add a team member to "People" section
1. Create a new markdown file in the `_people` folder, `YOUR_NAME.md`.
2. Fill out the file, using a previous file as a guide (`_people/example.md` is a template).
3. Add your headshot or photo to `assets/img/`.

## Add a publication to "Publications" section
1. Add the BibTeX citation to `_bibliography/papers.bib`.
2. If a publication from a new year is added, also add that year to the `years` list in `_pages/publications.md`.
3. If you want an author's name to link to a personal website, Google Scholar page, etc. throughout the site,
   add an entry to `_data/coauthors.yml`.
4. If you want the paper to appear in the Selected Publications section on the main page, set `selected={true}`
   in the BibTeX entry.

## Add a project to "Projects" section
1. Create a new markdown file in the `_projects` folder, `PROJECT_NAME.md`.
2. Fill out the file, using a previous file as a guide (`_projects/example.md` is a template).
3. Add the photo for the project to `assets/img/`.

## Create blog post for "Blog" section
1. Create a new markdown file in the `_posts` folder.
2. The file must be named `YEAR-MONTH-DAY-SHORTTITLE.md` (example: `2016-11-03-bio-conventional.md`).
3. For content, see the `example_*.md` files in `_posts` for the different layouts. `example_distill.md` is recommended.

## Add a new announcement in "News" section on landing page
1. Create a new markdown file in the `_news` folder, `announcement_N.md`.
2. Fill out the file, using a previous file as a guide (`_news/example.md` is a template).

# Running Locally

The site is built with Ruby 2.7, which the gem versions pinned in `Gemfile.lock` are known to work with.
The easiest way to get it is with conda, using `conda-env.yaml`, which works on both macOS and Linux.

## One-time setup

1. Install ImageMagick (used to generate responsive image sizes):
   - macOS: `brew install imagemagick`
   - Linux (Debian/Ubuntu): `sudo apt install imagemagick`
2. Create the conda environment and install the gems into it:
   ```bash
   conda env create -f conda-env.yaml
   conda activate nca-website
   gem install bundler -v 1.17.2   # matches "BUNDLED WITH" in Gemfile.lock
   bundle install
   ```
   The gems are installed inside the conda environment, so nothing touches your system Ruby.

## Build and serve

```bash
conda activate nca-website
bundle exec jekyll serve
```
Then navigate in your browser to http://127.0.0.1:4000. The site rebuilds automatically when files change
(except `_config.yml`, which requires restarting the server).

To just build the static site into `_site/` without serving, run `bundle exec jekyll build`.

# Deploy

Deployment is automatic: the [Build and deploy site](.github/workflows/deploy.yml) GitHub Actions workflow
builds the site and publishes it to GitHub Pages whenever changes land on `main` (usually by merging a pull
request). The same workflow builds every pull request as a check, so a broken build shows up on the PR before
it is merged. Progress and errors are visible in the repo's **Actions** tab.

To re-deploy without a new commit, run the workflow manually from the **Actions** tab ("Run workflow").

<details><summary>Legacy manual deploy (fallback only)</summary>

Before the workflow existed, the site was deployed by running `./bin/deploy` from an up-to-date `main`, which
builds locally and force-pushes the result to the `gh-pages` branch. This only takes effect if
Settings → Pages → Source is switched back to "Deploy from a branch" (`gh-pages`).

</details>

# Beginner's Guide to Making a Change and Opening a PR

## Create or switch to your branch
1. `git checkout -b BRANCH_NAME` to create a new branch, or `git checkout BRANCH_NAME` to switch to an existing one.
2. `git pull` to get the latest version of the repo.

## After you make your changes locally
1. `git add .`
2. `git commit -m 'MESSAGE DESCRIBING YOUR CHANGE'`
3. `git push` (or `git push --set-upstream origin BRANCH_NAME` if prompted).

## Open a pull request
1. Go to the repo on GitHub: https://github.com/neural-circuits-and-algorithms/neural-circuits-and-algorithms.github.io
2. Go to the "Pull requests" tab and click "New pull request".
3. Set "base: main ← compare: *YOUR_BRANCH*". You should see a diff of all your changes.
4. Click "Create pull request" (twice).
5. Notify the website admin to review and merge your pull request.

# Other Documentation Resources

- Jekyll docs: https://jekyllrb.com/docs/
- Markdown cheat sheet: https://www.markdownguide.org/cheat-sheet/
- Original al-folio theme: https://github.com/alshedivat/al-folio. Its current docs describe a much newer
  version than this site uses, so features and config options may differ.
