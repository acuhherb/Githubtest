# Githubtest

A practice repository for working through the full Git workflow:
clone, edit, commit, push.

## Purpose

Set up a local working copy and verify end-to-end sync with GitHub.

## Usage

```bash
git clone https://github.com/acuhherb/Githubtest.git
cd Githubtest
```

Make a change, then stage, commit, and push:

```bash
git add .
git commit -m "Describe the change"
git push
```

### Branching

Work on a feature branch rather than directly on `main`:

```bash
git checkout -b my-feature
# ...make changes, commit...
git push -u origin my-feature
```

Then open a pull request on GitHub to review the change before merging.
