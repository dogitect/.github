## Project Overview

This public repository supplies default community files for the dogitect account. Keep project-specific instructions and licences in each project.

## Architecture

GitHub reads the shared policies and pull request template from the root. The two Markdown issue templates and their chooser configuration live in `.github/ISSUE_TEMPLATE/`. Sponsorship uses `.github/FUNDING.yml`.

## Development & Verification

There is no build or dependency installation. From the repository root, run `git diff --check` and parse the YAML and Markdown front matter with Ruby.

```sh
ruby -ryaml -e '
  ARGV.each do |path|
    text = File.read(path)
    text = text.split(/^---$/, 3).fetch(1) if path.end_with?(".md")
    abort path unless YAML.safe_load(text).is_a?(Hash)
  end
' .github/FUNDING.yml .github/ISSUE_TEMPLATE/*.yml .github/ISSUE_TEMPLATE/*.md
```

Check the template names, types, labels and assignee against a project that uses the defaults. Check links from each document and confirm that the chooser points to private reporting instructions.

## Project-specific Constraints

Issues are disabled here. The templates serve other projects. A project's valid local issue templates or chooser configuration replace the [whole shared set](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file). Other community files fall back individually. The root `LICENSE` applies here only.
