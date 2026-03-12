# Skill: Dependency Audit

Run this occasionally — not every session. Good triggers: after adding 2+ new packages, before a slice that will add more dependencies, or when `pyproject.toml` starts to feel heavy.

---

## 1. List current dependencies

```bash
cat pyproject.toml
uv pip list
```

State the count of direct dependencies. If it's above 15 for a project this size, something has probably snuck in.

## 2. Check for unused imports (project-wide)

```bash
ruff check . --select F401
```

For each unused import flagged: is it truly unused, or is it re-exported intentionally? Remove genuinely unused imports. Commit the cleanup separately.

## 3. Check for unused packages

For each package in `pyproject.toml`, verify it is actually imported somewhere in `cratedigger/`:

```bash
python - <<'EOF'
import tomllib
from pathlib import Path
import ast

with open("pyproject.toml", "rb") as f:
    config = tomllib.load(f)

deps = config.get("project", {}).get("dependencies", [])
dep_names = [d.split("[")[0].split(">=")[0].split("==")[0].strip().lower().replace("-", "_") for d in deps]

all_imports = set()
for path in Path("cratedigger").rglob("*.py"):
    try:
        tree = ast.parse(path.read_text())
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    all_imports.add(alias.name.split(".")[0].lower())
            elif isinstance(node, ast.ImportFrom):
                if node.module:
                    all_imports.add(node.module.split(".")[0].lower())
    except Exception:
        pass

for dep in dep_names:
    if dep not in all_imports:
        print(f"Possibly unused: {dep}")
EOF
```

Note: this is a heuristic, not definitive. Some packages are used indirectly. Investigate before removing.

## 4. Stdlib alternatives check

For each dependency, ask: does Python's stdlib do this now?

Common cases to check:
- `requests` → `httpx` or `urllib.request` (we're already using `httpx`, so `requests` shouldn't be here)
- `attrs` → `dataclasses` (stdlib since 3.7)
- `toml` → `tomllib` (stdlib since 3.11)
- `typing_extensions` → may be unnecessary on 3.12+

## 5. Version pin audit

Scan for unpinned or overly loose version constraints:

- `>=X` with no upper bound: acceptable for stable, well-maintained packages; risky for fast-moving ones
- No version constraint at all: flag it

`uv` handles lockfile pinning, so loose constraints in `pyproject.toml` are less dangerous than they used to be — but they're still worth being intentional about.

## 6. Report and commit

State:
- Packages reviewed
- Unused packages removed (if any)
- Stdlib replacements made (if any)
- Anything kept despite looking unused, and why

```bash
git commit -m "chore(deps): dependency audit — [summary of changes]"
```

If nothing changed, that's a fine outcome too. State it explicitly.

---

*Dependencies are decisions. Each one is a maintenance burden, a supply chain surface, and a future upgrade. Keep the list honest.*
