# AGENTS.md

Guidance for coding agents working in this repository.

`django-richtext-link` (formerly django-quilljs-link - the checkout directory keeps the old name; the
package is `richtext_link`): model based linking for rich text editors (TipTap 3 default, Quill 2,
bring-your-own CKEditor 5) in Django. The README is the user-facing spec and is kept detailed - read
it before changing behavior.

## Commands

```bash
pip install -r requirements_dev.txt          # includes the soft deps (lxml, cssselect, formfieldstash), selenium, tox
./manage.py test                              # settings: richtext_link.tests.settings (manage.py default)
./manage.py test richtext_link.tests.test_utils                          # one module
./manage.py test richtext_link.tests.test_utils.SerializeLinkDataTests.test_round_trip  # one test
RICHTEXT_LINK_SKIP_SELENIUM=1 ./manage.py test  # skip browser tests explicitly
tox                                           # py311-313 x django42/52, coverage env, pre-commit
pre-commit run --all-files                    # black, ruff --fix, django-upgrade (4.2), prettier (JS/CSS)
./richtext_link/tests/get_ckeditor5.sh        # once: fetch CKEditor 5 (GPL, gitignored) for its selenium tests
cd frontend && npm ci && npm run build        # rebuild vendored TipTap bundle (maintainers only)
```

Demo project: `./manage.py migrate && ./manage.py loaddata test_app && ./manage.py rebuild_richtext_link_index && ./manage.py runserver`,
then `/admin/test_app/testmodel/2/change/` (all editors) and `/testmodel/2/` (rendered output). DB is `db.sqlite` in the repo root.

Selenium tests (`tests/test_editor.py`, editor check command) need Firefox + geckodriver and skip
otherwise (`tests/utils/selenium_utils.py`). CKEditor tests additionally skip without the downloaded build.

## Architecture

**Core contract - the stored format.** A link is `<a data-richtext-link='{json}'>` where the json is
the link model's field values (sorted keys, empty omitted). Nothing is ever saved to the link model's
table; `href` is resolved at render time. Legacy formats (marker `"true"` + one `data-<field>` per
field, with markers `data-richtext-link` / `data-quilljs-link` / `data-ckeditor-link`) must be *read
forever* and upgraded on next editor save. This logic is duplicated on both sides and must stay in
sync:
- Python: `richtext_link/utils.py` (`MARKER_ATTRIBUTES`, `serialize_link_data`, `link_kwargs_from_element`, `lost_link_data`)
- JS: `static/richtext_link/js/richtext-link-core.js` (`MARKER`, `LEGACY_MARKERS`, `parseLinkData`, dialog, round-trip check)

**Request flow.** `RichtextField` → `RichtextFormField` (forces `RichtextWidget`, defeating admin
`formfield_overrides`) → widget picks a config from `RICHTEXT_LINK_CONFIGS` by `config_name`, its
`editor` key selects the JS assets in `widgets.py:media`, and missing `iframeUrl`/`verifyUrl` are
filled from `RICHTEXT_LINK_MODEL`'s admin (Quill: under `modules.djangolink`; TipTap/CKE5: top-level
`djangolink`). `widget-init.js` boots the editor per textarea and syncs HTML back. The link dialog is
the link model's admin *add* form in an iframe; `DjangoLinkAdmin` (`admin.py`) adds `verify/` (form
validation, returns data, never saves) and `search/` (fk-target quick search via target admins'
`search_fields`). Rendering: `richtext_link_add_links` filter (`templatetags/`) instantiates the
unsaved link model from the payload and calls `get_link()` etc.

**Editor adapters** are vanilla JS on top of the core: `richtext-link-tiptap.js` (own config schema:
toolbar, `blockClasses`, `enterMode`), `richtext-link-quill.js` (config passed to `new Quill` as-is),
`richtext-link-ckeditor5.js` (BYO build; uses `LinkEditing` not `Link` to avoid the stock balloon),
`richtext-link-djangocms-text.js` (bridge into djangocms-text's bundled TipTap). The TipTap vendor
bundle is built from `frontend/tiptap-entry.js` and exposes `window.RichtextLinkTiptap`.

**Link-loss guards** (layered, all in service of "never silently destroy link data"):
1. `checks.py` - system checks `richtext_link.E001-E008`: round-trip probe links through
   `RICHTEXT_LINK_SANITIZER`, static editor config analysis.
2. Editor init round-trip check in the browser (core + `widget-init.js`), marking textareas with `data-richtext-link-checked`.
3. `richtext_link_editor_check` management command - drives (2) through every config in headless Firefox.
4. `guards.py` - `pre_save` comparison logging to the `richtext_link` logger (`RICHTEXT_LINK_SAVE_GUARD`).

**Optional sub-apps / soft deps.** `link_index/` (separate app, label `richtext_link_index`):
derived index maintained via `post_save`/`post_delete` signals, skips `raw` saves, rebuild with
`rebuild_richtext_link_index`; optional delete protection. `link_model/`: abstract `LinkBase` +
`LinkBaseAdmin` (uses django-formfieldstash only if installed). `lxml`/`cssselect` are imported
lazily inside functions - keep it that way.

**Integrations must stay opt-in.** The package must work with plain Django, with/without django-cms,
djangocms-text, djangocms-baseplugins. No `cms`/`djangocms_*` imports outside `contrib/` and
`tests/`. `contrib/djangocms_text/__init__.py` guards the import (raises `AttributeError` via module
`__getattr__` so test discovery works without the dependency); its tests `skipUnless` installed.

**Settings are read lazily per call** (`conf.py`, `utils.get_link_model`) so `override_settings`
works in tests - don't cache them at import time.

## Conventions

- CKEditor 5 is GPL/commercial: never vendor or commit it (the package is MIT; vendored Quill is BSD-3, TipTap MIT).
- Vendored files under `static/richtext_link/vendor/` are excluded from ruff and pre-commit; don't hand-edit them.
- Test app migrations should stay compatible with Django 4.2 (oldest supported).
- Python >= 3.11, Django 4.2 and 5.2 tested.

## Release

Version lives in `richtext_link/__init__.py` (hatchling dynamic version); update `CHANGELOG.md`.
Pushing a tag `v<version>` triggers `.github/workflows/release.yml`: it runs the full CI workflow
first, checks the tag matches the built package version, then publishes to PyPI via trusted
publishing. Step-by-step checklist: `release.txt`.
