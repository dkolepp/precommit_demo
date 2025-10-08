
# Customizing pre-commit for Your Environment (Demo)

This section shows practical ways to tune `.pre-commit-config.yaml` so it fits **your repo, tech stack, and team conventions**. The goal is to get **fast, relevant feedback** without overwhelming developers—especially on legacy repos.

---

## What you’ll be able to do

- Scope hooks to **only** the files and folders you care about
- Phase changes in **incrementally** (start small, expand safely)
- Add **local hooks** for proprietary formats and enterprise policies
- Share **team/company** hook packs and keep them pinned & updated
- Choose the **right stages** (pre-commit, pre-push, commit-msg)
- Keep things **fast** (exclude big dirs, cache deps, avoid noisy checks)

> Tip: Align these knobs to your Lean goal: **shorter feedback loops, less rework**.

---

## Common knobs you’ll use (quick reference)

- `files` / `types` / `types_or`: limit by regex or file types
- `exclude`: ignore paths (e.g., vendors, generated, build outputs)
- `stages`: `pre-commit`, `commit-msg`, `pre-push` (defaults to pre-commit)
- `args`: pass CLI flags to a hook
- `additional_dependencies`: pin versions of linters/formatters
- `language_version`: pin Python/Node/Ruby version per hook
- `pass_filenames`: false → run without passing filenames (for repo-wide checks)
- Top-level `default_language_version`: global pin for languages

---

## Strategy for legacy repos (phased rollout)

Start **narrow**, ship wins, then expand.

1. Add **one low-friction hook** in a **narrow path**.
2. Land 1–3 PRs that fix existing issues in that path.
3. Expand `files:` regex or add a second hook.
4. Repeat until coverage is where you want it.

Example (start in `terraform/security/` only):

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: check-yaml
        files: ^terraform/security/.*\.ya?ml$
      - id: end-of-file-fixer
        files: ^terraform/security/
```

Later, widen the net:

```yaml
      - id: check-yaml
        files: ^(terraform/|k8s/|cf/).+\.ya?ml$
```

Exclude heavy directories to keep runs snappy:

```yaml
exclude: |
  ^(\.terraform/|node_modules/|dist/|build/|\.venv/)
```

---

## Scoping by stack (Terraform, CloudFormation, Kubernetes, proprietary YAML)

Examples of targeted configuration that keeps noise low and value high.

```yaml
repos:
  # Generic hooks
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer

  # Terraform: fmt/validate (runs only on *.tf)
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.88.0
    hooks:
      - id: terraform_fmt
        types: [tf]          # equivalent to files: \.tf$
      - id: terraform_validate
        types: [tf]

  # CloudFormation YAML under cf/
  - repo: https://github.com/aws-cloudformation/cfn-lint
    rev: v1.12.4
    hooks:
      - id: cfn-lint
        files: ^cf/.*\.(ya?ml|json)$
        additional_dependencies: ["cfn-lint==1.12.4"]

  # Kubernetes manifests under k8s/
  - repo: https://github.com/yannh/kubeconform
    rev: v0.6.7
    hooks:
      - id: kubeconform
        files: ^k8s/.*\.ya?ml$
        args: ["-ignore-missing-schemas"]

  # Proprietary security-group YAML under sg/
  - repo: local
    hooks:
      - id: sg-policy
        name: Security Group Policy (CIDR + description)
        language: python
        entry: tools/sg_policy_check.py
        files: ^sg/.*\.ya?ml$
        additional_dependencies: ["pyyaml==6.0.2"]
```

> Keep versions **pinned**. Use `pre-commit autoupdate` to bump them in a controlled way.

---

## Local hooks for enterprise policies (example)

Create a local hook that enforces **CIDR safety** and **description conventions** for a proprietary SG spec.

**`.pre-commit-config.yaml`**

```yaml
repos:
  - repo: local
    hooks:
      - id: sg-policy
        name: Security Group Policy (CIDR + description)
        language: python
        entry: tools/sg_policy_check.py
        files: ^sg/.*\.ya?ml$
        additional_dependencies: ["pyyaml==6.0.2"]
```

**`tools/sg_policy_check.py`** (minimal illustration)

```python
#!/usr/bin/env python3
import sys, re, yaml

DESC_RE = re.compile(r"^[A-Z]{2,5}-\d{3,}-[\w-]+$")  # e.g., SEC-1042-allow-dns
OPEN_CIDR = "0.0.0.0/0"

exceptions = {"sg/allow-public-healthcheck.yaml"}

def fail(msg):
    print(msg, file=sys.stderr)
    return 1

def main(paths):
    code = 0
    for p in paths:
        if p in exceptions:
            continue
        try:
            with open(p) as f:
                doc = yaml.safe_load(f)
        except Exception as e:
            code |= fail(f"YAML parse error in {p}: {e}")
            continue

        desc = (doc or {}).get("description", "")
        if not DESC_RE.match(desc):
            code |= fail(f"{p}: description must match {DESC_RE.pattern}")

        for rule in (doc or {}).get("ingress", []):
            cidr = rule.get("cidr")
            if cidr == OPEN_CIDR:
                code |= fail(f"{p}: open ingress {OPEN_CIDR} not allowed (add to exceptions if intended)")
    return code

if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

> Pattern: **codify policy** → get **fast local feedback** → scale across teams.

---

## Sharing a company/team config

Centralize a curated set of hooks so teams can consume them consistently.

```yaml
# In app repos
repos:
  - repo: git@github.example.com:platform/precommit-hooks.git
    rev: v2.3.1   # pin to a tag/commit
    hooks:
      - id: org-trailing-whitespace
      - id: org-yaml-style
```

Best practices:

- **Pin** to a tag/commit (`rev`) and bump with PRs.
- Document **how to opt out** of specific hooks (e.g., path scoping, `SKIP` for emergencies).
- Announce changes in Slack/Docs and ship **small batches** of updates.

---

## Picking the right stages

You can run hooks on different Git stages.

- `pre-commit` (default): run on staged changes — **fast feedback**.
- `commit-msg`: validate the commit message (e.g., Conventional Commits).
- `pre-push`: slower, broader checks before pushing.

**Example: commit message check + push-time policy**

```yaml
repos:
  - repo: https://github.com/conventional-changelog/commitlint
    rev: v18.6.1
    hooks:
      - id: commitlint
        stages: [commit-msg]

  - repo: local
    hooks:
      - id: sg-policy-pre-push
        name: Security Group policy must pass before push
        language: python
        entry: tools/sg_policy_check.py
        stages: [pre-push]
        files: ^sg/.*\.ya?ml$
```

---

## Performance tips

- Use top-level `exclude` for heavy dirs: `.terraform/`, `node_modules/`, `dist/`, virtualenvs
- Prefer **scoped** hooks (`files`, `types`) over repo-wide scans
- Pin `additional_dependencies` to avoid re-downloading changing versions
- For global checks, set `pass_filenames: false` and let the tool decide what to scan
- Keep hook output **brief** and actionable (fast to parse → fast to fix)

---

## CI alignment (pointer)

Run the exact same hooks in CI for parity with local checks. See the later section: **Integrating with CI/CD**.

---

## Practice: start small, widen safely

1. Pick one directory with active work (e.g., `sg/`).
2. Enable 1–2 hooks that provide clear value.
3. Land the fixes; measure friction.
4. Expand coverage by path or add a second hook.

> Small batches → fast feedback → sustained adoption.
