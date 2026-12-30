# Shared community files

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

Check template names, types, labels and assignees against a project that uses the defaults. Review the [pull request template](PULL_REQUEST_TEMPLATE.md) for both an Issue-linked change and a change whose project permits a scope summary. Check links from each document and confirm that the chooser points to private reporting instructions.

## Project-specific Constraints

Issues and pull requests are disabled here. These templates serve other projects. Preserve both paths for recording scope and keep private reports out of public forms. A template cannot confer permission to omit a required record. A project's valid local issue templates or chooser configuration replace the [whole shared set](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file). Other community files fall back individually. The root `LICENSE` applies here only.
