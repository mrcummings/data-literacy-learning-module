The purpose of this project is to generate a data literacy learning module, using the lib-static "Bootstrap Workshop Template" (https://lib-static.github.io/models/workshop-template-b/).

The repo's starting place is that template, unedited except for the addition of this file and DATA-LITERACY-OUTLINE.md, an export of a Google Doc which the sections and basic content of each section listed. 

CLAUDE.md and DATA-LITERACY-OUTLINE.md should be excluded from the live site. This is a public-facing project I am doing for work, as opposed to my personal projects. You may refer to my CLAUDE-TEMPLATE.md files in personal GitHub repos such as familymemories or game-hub for my preferences, but this project should not include a CLAUDE-TEMPLATE.md file nor should it be tracked in that file. My personal style guide is also irrelevant here. 

Keep this file up-to-date as we work. 

## Git rules

- Never commit, push, or stage (including `git rm` or `git mv`, which stage changes) unless I explicitly tell you to. Delete or move files with ordinary file commands instead.
- When it's a good time to commit, suggest a commit message.
- Commit messages must read as if I wrote them: no references to me as the "owner", to Claude, AI, or Claude processes, and no Co-Authored-By or other attribution lines.

## Site structure

- `_config.yml`: site title, author, and repo settings. CLAUDE.MD and DATA-LITERACY-OUTLINE.md are in its `exclude:` list (keep them there).
- `index.md`: home page, which holds the module overview and "Before You Begin" (setup) material. There is no separate prep page.
- `content/`: one page per outline section, ordered by filename prefix and shown in the nav via the `nav:` front matter:
  1. `1-asking-questions.md`: Asking Questions with Data
  2. `2-what-is-data.md`: What Is Data?
  3. `3-finding-data.md`: Finding Data and Evaluating Data Sources
  4. `4-collecting-data.md`: Collecting Data and Evaluating Data Quality
  5. `5-conclusion.md`: Conclusion
  6. `6-resources.md`: Resources. It lists every external link used in sections 1 to 5, plus further-learning resources. When you add a link to a section, add it here too. URLs were last checked on 2026-12-03.
- Each section's italic "core message" from the outline is its `description:` front matter.

## Status

- Template demo pages removed; section pages created.
- Section pages currently contain only the outline's bullet lists as placeholder content. They still need to be written as full learner-facing prose with activities.
- Local build: `jekyll build` works (Ruby 3.3). The Sass deprecation warnings come from the template and are harmless.
- `images/uidaho-workshop.jpg` is a leftover template image, no longer used.