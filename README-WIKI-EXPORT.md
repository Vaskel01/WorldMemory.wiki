# WorldMemory GitHub Wiki Export

This folder is ready to use as a GitHub Wiki repository.

## Publish to an existing GitHub repository wiki

GitHub stores a repository wiki in a separate Git repository named:

```text
<repository-url>.wiki.git
```

Typical workflow:

```bash
git clone https://github.com/OWNER/REPO.wiki.git
cd REPO.wiki
# Copy all .md files from this export into the folder.
git add .
git commit -m "Add WorldMemory alpha.53.1 wiki"
git push
```

`Home.md` is the landing page. `_Sidebar.md` and `_Footer.md` are recognized by GitHub Wiki.

## Scope

The documentation was built from the actual `WorldMemory 0.1.0-alpha.53.1` JAR, bundled configs/content examples, command classes, pass notes, and migration schema. Foundation-only database/content surfaces are explicitly labeled so they are not confused with finished gameplay.
