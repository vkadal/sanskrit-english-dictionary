# Sanskrit–English Dictionary (Cleaned, Consolidated)

This repository contains a **cleaned and unified Sanskrit–English dictionary**, built by merging multiple online dictionaries and processing the glosses into a consistent English-only form.

---

## 📂 Files

- **unified_dictionary.csv**  
  The main dictionary file (162,542 entries).  
  Columns: `slp1, iast, deva, gloss, source, L, H, key2`

- **unified_dictionary_multi.json**  
  JSON version of the dictionary. Each entry is indexed by `slp1`, `iast`, and `deva`.  
  ⚠️ Duplicates are overwritten.

- **unified_dictionary_multi_list.json**  
  JSON version (preferred). Duplicate keys are preserved as **lists of entries**.

---

## 🔄 How This Dictionary Was Created

The process followed these stages:

### 1. Source Data
- Dictionaries downloaded from Cologne Digital Sanskrit Lexicon (C-SALT API).  
- Headwords collected into a combined CSV (`unified_dictionary.csv`).

### 2. Gloss Cleaning
The **gloss column** was cleaned in several passes:
1. Remove non-English words (IAST/SLP1 echoes).  
   → Used an English word list (`wordfreq`) to keep only English.  
2. Remove **brackets** (`[ ... ]`, `( ... )`) and contents inside them.  
3. Remove **ALL-CAPS tokens** (e.g. `AKA`, `PWG`, `A-KA`).  
4. Remove **grammatical abbreviations** (`m.`, `f.`, `adj.`, etc.).  
5. Remove **prefixes** like `a.`, `1.`, `2.` at the start of glosses.  
6. Remove **inline numbering** (`; 2.`, `, b.`, etc.).  
7. Collapse repeated punctuation (`;.;.` → `;`).  

### 3. JSON Conversion
- Converted CSV to JSON for easier programmatic use.  
- Each entry is indexed by `slp1`, `iast`, and `deva`.  
- Two modes:
  - **Overwrite mode**: one entry per key (`unified_dictionary_multi.json`)  
  - **List mode**: all duplicates preserved as lists (`unified_dictionary_multi_list.json`)

---

## ▶️ How to Reproduce (with ChatGPT)

If you want to **re-generate** this dataset yourself:

1. Start with the raw `unified_dictionary.csv`.  
2. Ask ChatGPT to generate Python cleaning scripts for each stage above.  
   Example:  
   > *"Write a Python script that removes bracketed segments [ ... ] and ( ... ) from the gloss column of this CSV."*  
3. Apply each cleaning step in order (ChatGPT can refine regexes for you).  
4. Finally, convert the cleaned CSV into JSON:  
   > *"Write a Python script to convert a dictionary CSV into JSON, keyed by slp1, iast, and deva, preserving duplicates as lists."*  

This ensures the pipeline can be reproduced **with ChatGPT guidance** without needing to store the intermediate scripts here.

---

## 📜 License

- **Source dictionaries**: Cologne Sanskrit Lexicon (C-SALT) — subject to their license.  
- **Cleaned dataset**: This repo’s files are MIT licensed.  

---

## 🚀 Next Steps

- Use this JSON in APIs or dictionary apps.  
- Extend gloss cleaning rules as needed.  
- Publish online for easy Sanskrit–English lookup.  
## 🤖 Acknowledgements

This dictionary was generated and cleaned with the assistance of **ChatGPT (OpenAI)**.  
All Python scripts for cleaning and conversion were drafted interactively, refined, and executed locally.  

### Disclaimer
- The **source dictionaries** come from the Cologne Sanskrit Lexicon (C-SALT), and their licenses apply.  
- The **cleaning process** was semi-automated with AI help. While care was taken to preserve meaning, **some errors or omissions may remain**.  
- Users are encouraged to validate entries before relying on them for academic or production use.  
Large JSON files are stored as .json.gz. Decompress with gunzip filename.json.gz

