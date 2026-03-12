# Skill: Refactor Check

Run this after the slice done condition passes, before running slice-end. Purpose: clean the code without changing behavior. This is a separate commit with a separate concern.

---

## 1. Confirm green baseline

```bash
pytest tests/ -v --ignore=tests/integration
```

If anything is failing, stop. Do not refactor on a red baseline.

## 2. Function length scan

Flag any function longer than 25 lines:

```bash
python - <<'EOF'
import ast, sys
from pathlib import Path

for path in Path("cratedigger").rglob("*.py"):
    tree = ast.parse(path.read_text())
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
            length = node.end_lineno - node.lineno
            if length > 25:
                print(f"{path}:{node.lineno} — {node.name}() is {length} lines")
EOF
```

For each flagged function, ask: does it do one thing? If not, propose a name for each thing it does and extract accordingly.

## 3. Abstraction scan

Review code written this slice for patterns that emerged organically:

- Any block of logic repeated more than twice?
- Any inline logic that has a name that wants to exist (a concept that deserves a function)?
- Any data structure passed around in a raw form that deserves a Pydantic model?

Name the abstractions before extracting them. If you can't name it, don't extract it yet.

## 4. Complexity check

```bash
ruff check . --select C90
```

Flag any functions with cyclomatic complexity > 8. For each, ask whether the complexity is inherent (the problem is just complex) or accidental (a simpler structure exists).

## 5. Type annotation coverage

```bash
python - <<'EOF'
import ast
from pathlib import Path

for path in Path("cratedigger").rglob("*.py"):
    tree = ast.parse(path.read_text())
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
            missing = []
            for arg in node.args.args:
                if arg.annotation is None and arg.arg != "self":
                    missing.append(arg.arg)
            if node.returns is None:
                missing.append("-> return type")
            if missing:
                print(f"{path}:{node.lineno} — {node.name}() missing: {', '.join(missing)}")
EOF
```

Add annotations where missing. This is not optional — typed code is readable code.

## 6. Run tests again

```bash
pytest tests/ -v --ignore=tests/integration
```

Still green? Good. If refactoring broke something, fix it now. Refactors that change behavior are bugs.

## 7. Commit the refactor

```bash
git add -A
git commit -m "refactor([scope]): [what was cleaned up and why]"
```

Refactor commits are never mixed with feat or fix commits. If you find a bug during a refactor, commit the refactor first, then fix the bug in a separate commit.

---

*Clean code is not a personality trait. It's a practice. This is the practice.*
