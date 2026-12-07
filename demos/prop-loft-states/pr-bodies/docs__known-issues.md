**Problem.** Nothing in the repository says what doesn't work yet. A newcomer finds the phone-width bug, the admin-only data entry, and the untested PostgreSQL path by running into them, and can't tell a deliberate cut from an oversight.

**Approach.** `docs/known-issues.md`, in four groups: open bugs, temporary shortcuts, deliberate cuts, and things not yet checked. Each entry says what happens, who it affects, what to do meanwhile, and the issue that tracks it. Two entries had no issue, so they got one first: #31 (the viewport tag, a good first issue) and #32 (CI). The README's status line links the file, and the course-tags table gets its `session-23` row.

**Where to look first.** *Temporary shortcuts.* Those are the entries most likely to be mistaken for the real design.

**How you tested it.** Checked every claim against the code at `main`: the template has no viewport tag, the only write path is the admin, the tests and the setup guide use SQLite, and there's no workflow in `.github/`. Every link resolves, including the anchors into the design, roadmap, and setup guide.

### Self-review
- [x] One logical change
- [x] Commit message follows the seven rules
- [x] `python manage.py test` passes (2 tests, OK)
- [x] Docs updated: README links the file
