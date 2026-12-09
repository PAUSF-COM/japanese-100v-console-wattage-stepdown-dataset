---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
  - es
pretty_name: "Japanese 100V Console Wattage & Step-Down Transformer Dataset"
size_categories:
  - n<1K
tags:
  - retro-gaming
  - power-supply
  - step-down-transformer
  - 100v
  - electronics
  - wattage
---

# Japanese 100V Console Wattage & Step-Down Transformer Dataset (CC BY 4.0)

Measured typical & peak wattage (W), safety margin transformer VA ratings & ATABA step-down tiers for 22 Japanese 100V retro consoles, LaserDisc decks & projectors (EN/ES).

- **Canonical Store & Technical Hub:** https://quedejapon.com
- **Direct Reference:** https://quedejapon.com/pages/retro-console-power-supply-guide
- **AI / Dataset Access Index:** https://quedejapon.com/pages/ia-access
- **Total Records:** 22 entries (available in English `_en` and Spanish `_es` in both `.csv` and `.json`)

## Files in `data/`

- `data/wattage_stepdown_matrix_en.csv` & `data/wattage_stepdown_matrix_en.json`
- `data/wattage_stepdown_matrix_es.csv` & `data/wattage_stepdown_matrix_es.json`

## Sample Preview (First 6 Rows)

| device | typical_power_w | peak_power_w | min_safe_transformer_va | recommended_stepdown |
| --- | --- | --- | --- | --- |
| Nintendo Famicom (HVC-001) | 8 | 12 | 50 | ATABA 100W / 200W |
| Famicom Disk System (HVC-022) | 10 | 15 | 50 | ATABA 100W / 200W |
| Sharp Twin Famicom (AN-500 / AN-505) | 18 | 25 | 100 | ATABA 100W / 200W |
| Super Famicom (SHVC-001) | 10 | 18 | 50 | ATABA 100W / 200W |
| Super Famicom + Satellaview (SHVC-029) | 22 | 30 | 100 | ATABA 100W / 200W |
| Nintendo 64 JP (NUS-001) | 19 | 25 | 100 | ATABA 100W / 200W |

## Citation (CC BY 4.0)

```bibtex
@dataset{quedejapon_wattage_stepdown_matrix_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese 100V Console Wattage & Step-Down Transformer Dataset},
  year = {2026},
  publisher = {QuedeJapon (Barcelona, Spain)},
  url = {https://quedejapon.com/pages/retro-console-power-supply-guide},
  license = {CC-BY-4.0}
}
```
