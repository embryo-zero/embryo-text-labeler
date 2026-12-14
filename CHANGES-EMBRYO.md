# Changes made by Embryo-Zero (Embryo Zero Backyard Data Center Corporation) to doccano

Forked from ab6b765 (commit ab6b765) on 2026-11-16. All changes are on the `embryo` branch; `git log` has the full detail.

| Date | Files | Change |
|---|---|---|
| 2026-11-16 | EMBRYO.md, LEGAL.md, CHANGES-EMBRYO.md (new) | Fork notes, legal notes and this list. No original file changed yet. |
| 2026-11-16 | README.md | Embryo name at the top; the original README follows unchanged |

## 2026-12-13
- backend/pyproject.toml: django-filter ^24.3 (22.x uses pkgutil.find_loader, removed in Python 3.14). Works with Django 4.2.
- We run it with gunicorn bound to 127.0.0.1 (the doccano webserver command binds 0.0.0.0) and our own SECRET_KEY (the default one in settings is public).
