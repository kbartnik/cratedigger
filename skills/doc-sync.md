# Skill: Doc Sync

Run this after any structural change: new tool, new endpoint, schema change, renamed module, changed environment variable. Documentation drift is silent. This skill makes it loud.

---

## 1. CLAUDE.md integrity check

Read `CLAUDE.md` in full. Verify against the actual codebase:

- [ ] Slice roadmap reflects current state (completed slices marked, active slice accurate)
- [ ] Repository structure matches actual directory layout
- [ ] Tool definitions match the tools actually implemented in `cratedigger/tools/`
- [ ] Environment variables list matches `.env.example`
- [ ] Tech stack table matches `pyproject.toml`
- [ ] API endpoint list matches routes in `cratedigger/api/routes/`
- [ ] Database schema matches `cratedigger/db/schema.py`

For each discrepancy: propose the exact edit. Do not rewrite sections wholesale — surgical edits only.

## 2. Docstring coverage check

```bash
python - <<'EOF'
import ast
from pathlib import Path

for path in Path("cratedigger").rglob("*.py"):
    tree = ast.parse(path.read_text())
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef, ast.ClassDef)):
            if not (node.body and isinstance(node.body[0], ast.Expr) and isinstance(node.body[0].value, ast.Constant)):
                if not node.name.startswith("_"):
                    print(f"{path}:{node.lineno} — {node.name} missing docstring")
EOF
```

For each missing docstring on a public function or class: add a one-line summary of what it does and what it returns. Not a novel. One line.

## 3. .env.example sync

```bash
diff <(grep -E '^[A-Z_]+=.*' .env.example | sed 's/=.*//' | sort) \
     <(grep -E 'os\.getenv|os\.environ' cratedigger/**/*.py 2>/dev/null | \
       grep -oE '"[A-Z_]+"' | tr -d '"' | sort -u)
```

Verify every `os.getenv()` call in the codebase has a corresponding entry in `.env.example`. If a variable is used in code but not in `.env.example`, add it with a placeholder value and a comment.

## 4. API route documentation check

For each route in `cratedigger/api/routes/`:
- Does `CLAUDE.md` describe it?
- Does the route have a FastAPI docstring (shows up in `/docs`)?
- Does the request/response schema match the Pydantic model actually used?

## 5. ADR index check

If `docs/decisions/` exists, verify `CLAUDE.md` or a `docs/decisions/README.md` has an index of all ADRs. An undiscoverable ADR is the same as no ADR.

## 6. Commit documentation changes

```bash
git add CLAUDE.md .env.example docs/
git commit -m "docs: sync documentation to current codebase state"
```

Documentation commits are their own commit, not bundled with feature work.

---

*Documentation that doesn't match the code is not documentation. It's a trap.*
