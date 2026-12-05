---
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
# Obsidian Vault Auto-Categorization Guide

## Overview
This guide documents a safe, two-pass workflow for automatically adding `category` and `subcategory` YAML frontmatter properties to all Markdown notes in `PaulsNotesVault` using a local LLM via **Ollama** and **Python**.

### Key Answers & Behavior
* **YAML & Dataview Compatibility:** Adding `category` and `subcategory` to YAML frontmatter makes them native Obsidian Properties that work seamlessly with **Dataview** and **Obsidian Bases**.
* **Title + Content Analysis:**
  * **Taxonomy Proposal (`--propose`):** Analyzes every file path plus the first **200 characters** of note content.
  * **Classification (`--classify`):** Analyzes every file path plus the first **1,800 characters** (~300–350 words) of note content.
* **Existing YAML Handling:** All existing frontmatter keys (`tags`, `aliases`, `date`, etc.) are preserved. By default, `category` and `subcategory` are updated/overwritten unless you pass `--skip-existing`.

---

## 1. Prerequisites & Setup

Install Ollama and pull a fast model that supports strict JSON schema enforcement:

```bash
brew install --cask ollama
# Start Ollama from Applications (or run `ollama serve`), then pull the model:
ollama pull qwen2.5:7b
```

Install the required Python packages:

```bash
pip3 install requests pyyaml
```

---

## 2. Categorization Script (`categorize_vault.py`)

Save this script outside your vault (e.g., `~/Scripts/categorize_vault.py`).

```python
import argparse
import csv
import json
import os
import re
from pathlib import Path
import requests
import yaml

# --- CONFIGURATION ---
VAULT_PATH = Path("/Users/paulwinter/Documents/PaulsNotesVault")
OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:7b"

SKIP_DIRS = {".obsidian", ".copilot", "copilot", ".opencode", ".smart-env", "attachments", ".git"}
TAXONOMY_FILE = Path("taxonomy.json")
PREVIEW_CSV = Path("classification_preview.csv")


def get_markdown_files(vault_path: Path):
    md_files = []
    for root, dirs, files in os.walk(vault_path):
        dirs[:] = [d for d in dirs if d not in SKIP_DIRS and not d.startswith(".")]
        for f in sorted(files):
            if f.endswith(".md"):
                md_files.append(Path(root) / f)
    return md_files


def split_frontmatter(text: str):
    """Safely separates existing YAML frontmatter from Markdown body."""
    match = re.match(r"^---\s*\n(.*?)\n---\s*\n(.*)$", text, re.DOTALL)
    if match:
        try:
            data = yaml.safe_load(match.group(1)) or {}
            if not isinstance(data, dict):
                data = {}
            return data, match.group(2)
        except yaml.YAMLError:
            return {}, text
    return {}, text


def call_ollama_json(prompt: str, schema: dict) -> dict:
    payload = {
        "model": MODEL,
        "messages": [{"role": "user", "content": prompt}],
        "stream": False,
        "format": schema,
        "options": {"temperature": 0.1},
    }
    resp = requests.post(OLLAMA_URL, json=payload, timeout=120)
    resp.raise_for_status()
    return json.loads(resp.json()["message"]["content"])


def propose_taxonomy(files: list[Path]):
    print(f"Scanning {len(files)} Markdown files to propose a standardized taxonomy...")
    summaries = []
    for f in files:
        rel = f.relative_to(VAULT_PATH)
        _, body = split_frontmatter(f.read_text(encoding="utf-8", errors="ignore"))
        snippet = " ".join(body.split())[:200]
        summaries.append(f"- {rel}: {snippet}")

    prompt = (
        "Analyze this personal Obsidian vault of ~350 notes and design a clean, practical 2-level taxonomy "
        "(8 to 14 top-level Categories, each with 3 to 8 Subcategories). "
        "Include a 'Meta' category with subcategories like 'Dashboards & ToDos' and 'Templates & Settings' for system/index notes.\n\n"
        "Notes:\n" + "\n".join(summaries[:350])
    )

    schema = {
        "type": "object",
        "properties": {
            "taxonomy": {
                "type": "object",
                "additionalProperties": {
                    "type": "array",
                    "items": {"type": "string"},
                },
            }
        },
        "required": ["taxonomy"],
    }

    result = call_ollama_json(prompt, schema)
    TAXONOMY_FILE.write_text(json.dumps(result["taxonomy"], indent=2), encoding="utf-8")
    print(f"\nSaved proposed taxonomy to {TAXONOMY_FILE.resolve()}.")
    print("Review/edit taxonomy.json if desired, then run with --classify.")


def classify_notes(files: list[Path], apply_changes: bool, skip_existing: bool):
    if not TAXONOMY_FILE.exists():
        raise FileNotFoundError(f"{TAXONOMY_FILE} not found. Run with --propose first.")

    taxonomy = json.loads(TAXONOMY_FILE.read_text(encoding="utf-8"))
    categories = list(taxonomy.keys())

    schema = {
        "type": "object",
        "properties": {
            "category": {"type": "string", "enum": categories},
            "subcategory": {"type": "string"},
        },
        "required": ["category", "subcategory"],
    }

    rows = []
    total = len(files)

    for idx, f in enumerate(files, 1):
        rel_path = f.relative_to(VAULT_PATH)
        raw_text = f.read_text(encoding="utf-8", errors="ignore")
        fm, body = split_frontmatter(raw_text)

        if skip_existing and fm.get("category"):
            cat = fm.get("category", "")
            subcat = fm.get("subcategory", "")
            print(f"[{idx}/{total}] SKIPPED (existing): {rel_path} -> {cat} / {subcat}")
            rows.append({"file": str(rel_path), "category": cat, "subcategory": subcat, "status": "skipped"})
            continue

        if rel_path.parts[0] == "Restaurants":
            cat, subcat = "Food & Dining", "Restaurants"
        else:
            snippet = body[:1800].strip() or "(Empty note)"
            prompt = (
                "Classify this Obsidian note into the single best Category and Subcategory from the allowed taxonomy.\n\n"
                f"Allowed Taxonomy (JSON):\n{json.dumps(taxonomy, indent=2)}\n\n"
                f"File Path: {rel_path}\n"
                f"Content Preview:\n{snippet}"
            )
            res = call_ollama_json(prompt, schema)
            cat = res["category"]
            subcat = res["subcategory"]
            if subcat not in taxonomy.get(cat, []) and taxonomy.get(cat):
                subcat = taxonomy[cat][0]

        print(f"[{idx}/{total}] {rel_path} -> {cat} / {subcat}")
        rows.append({"file": str(rel_path), "category": cat, "subcategory": subcat, "status": "classified"})

        if apply_changes:
            fm["category"] = cat
            fm["subcategory"] = subcat
            new_yaml = yaml.safe_dump(fm, sort_keys=False, allow_unicode=True).strip()
            updated_text = f"---\n{new_yaml}\n---\n{body.lstrip(chr(10))}"
            f.write_text(updated_text, encoding="utf-8")

    with PREVIEW_CSV.open("w", newline="", encoding="utf-8") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=["file", "category", "subcategory", "status"])
        writer.writeheader()
        writer.writerows(rows)

    mode_msg = "UPDATED Markdown files and wrote" if apply_changes else "DRY RUN complete (no files modified). Wrote"
    print(f"\n{mode_msg} {PREVIEW_CSV.resolve()}.")


def remove_categories(files: list[Path]):
    """Utility to cleanly strip category and subcategory keys from YAML frontmatter."""
    cleaned = 0
    for f in files:
        raw_text = f.read_text(encoding="utf-8", errors="ignore")
        fm, body = split_frontmatter(raw_text)
        if "category" in fm or "subcategory" in fm:
            fm.pop("category", None)
            fm.pop("subcategory", None)
            if fm:
                new_yaml = yaml.safe_dump(fm, sort_keys=False, allow_unicode=True).strip()
                updated_text = f"---\n{new_yaml}\n---\n{body.lstrip(chr(10))}"
            else:
                updated_text = body.lstrip("\n")
            f.write_text(updated_text, encoding="utf-8")
            cleaned += 1
    print(f"Removed category/subcategory YAML properties from {cleaned} files.")


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Auto-categorize Obsidian Markdown notes via Ollama.")
    parser.add_argument("--propose", action="store_true", help="Step 1: Generate taxonomy.json from vault notes")
    parser.add_argument("--classify", action="store_true", help="Step 2: Classify notes (dry-run to CSV by default)")
    parser.add_argument("--apply", action="store_true", help="Write YAML frontmatter into the actual .md files")
    parser.add_argument("--skip-existing", action="store_true", help="Do not overwrite notes that already have a category")
    parser.add_argument("--remove-all", action="store_true", help="Strip category/subcategory YAML keys from all notes")
    args = parser.parse_args()

    md_files = get_markdown_files(VAULT_PATH)
    if args.propose:
        propose_taxonomy(md_files)
    elif args.classify:
        classify_notes(md_files, apply_changes=args.apply, skip_existing=args.skip_existing)
    elif args.remove_all:
        remove_categories(md_files)
    else:
        parser.print_help()
```

---

## 3. Execution Workflow

1. **Generate & review the AI taxonomy:**
   ```bash
   python3 categorize_vault.py --propose
   ```
   Inspect `taxonomy.json` to see what categories AI created and compare or merge with your own taxonomy.

2. **Run a dry-run preview (creates `classification_preview.csv`, edits zero files):**
   ```bash
   python3 categorize_vault.py --classify
   ```

3. **Apply YAML changes to your vault:**
   *(Pause Remotely Save or take a quick backup before running.)*
   ```bash
   # Overwrite all:
   python3 categorize_vault.py --classify --apply

   # Or preserve any existing category/subcategory values:
   python3 categorize_vault.py --classify --apply --skip-existing
   ```

4. **Optional Rollback (remove `category` and `subcategory` from all files):**
   ```bash
   python3 categorize_vault.py --remove-all
   ```

---

## 4. Example Dataview Queries

Once applied, you can query your vault with Dataview:

```dataview
TABLE category, subcategory
FROM ""
WHERE category = "Boating"
SORT subcategory ASC
```

```dataview
TABLE length(rows) AS "Note Count"
FROM ""
WHERE category
GROUP BY category
SORT length(rows) DESC
```