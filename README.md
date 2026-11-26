# Alexander Glantz | Resume

Online resume of Alexander Glantz, Technical Product Owner & AI Engineer for ML platforms, MLOps and computer vision in Berlin.

Live at [alexglantz.github.io/resume](https://alexglantz.github.io/resume/).

Built with Jekyll and hosted on GitHub Pages, based on [jglovier/resume-template](https://github.com/jglovier/resume-template).

## Content

| What | Where |
| --- | --- |
| Name, title, intro, contact, social links, visible sections | `_config.yml` |
| Experience | `_data/experience.yml` |
| Education | `_data/education.yml` |
| Skills | `_data/skills.yml` |
| Certifications | `_data/certifications.yml` |
| Languages | `_data/languages.yml` |
| Projects (currently hidden) | `_data/projects.yml` |
| Page layout and section order | `_layouts/resume.html` |
| Avatar | `images/avatar.jpg` |

Sections are toggled via the `resume_section_*` options in `_config.yml`. Changes to `_config.yml` require a restart of the local Jekyll server.

## Running locally

```sh
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

### With Docker

```sh
docker image build -t resume .
docker run --rm --name resume -v "$PWD":/home/app --network host resume
```

## Publishing

The site is served by GitHub Pages from the `gh-pages` branch. Pushing to `gh-pages` publishes the changes.

## License

Code and styles are MIT licensed, see [LICENSE](LICENSE). The resume content (text, data files, avatar) is personal and not covered by the license.
