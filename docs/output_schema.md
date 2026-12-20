# Output fields and post-processing

Each prompt asks the model for one JSON object with the fields below, plus a free-text `reasoning` field (useful for error review, not scored). Blank (`""` or `null`) means *not reported / not assessable*.

---

## Aortic dissection

### Classification (prompt 1)

| Field | Values | Definition |
|---|---|---|
| `dissection` | `y` / `n` / blank | Active dissection flap, or history of a repaired dissection |
| `type` | `A` / `B` / blank | Stanford type from the original (historical) dissection. Type A requires involvement of the ascending aorta (Zone 0) |
| `repaired` | `y` / `n` / blank | Prior surgical or endovascular aortic repair |

### Zones (prompt 2)

| Field | Values | Definition |
|---|---|---|
| `prox_dissec_zone` | integer 0–11 / blank | Most proximal zone the dissection involves |
| `dist_dissec_zone` | integer 0–11 / blank | Most distal zone the dissection involves |
| `malperfusion` | comma-separated zones / blank | Zones with *documented* ischemia or compromised flow. A branch arising from the false lumen does not count by itself |

Zone map used by the prompt:

| Zone | Segment |
|---|---|
| 0 | Ascending aorta (root to just before the innominate artery) |
| 1 | Innominate to left common carotid artery |
| 2 | Left common carotid to left subclavian artery |
| 3 | First 2 cm distal to the left subclavian artery |
| 4 | Mid to distal descending thoracic aorta |
| 5 | Mid descending thoracic aorta to celiac (diaphragm, hiatus, supraceliac) |
| 6 | Celiac to SMA |
| 7 | SMA to renal arteries |
| 8 | At the renal arteries |
| 9 | Infrarenal aorta to the aortic bifurcation |
| 10 | Common iliac arteries |
| 11 | External iliac arteries |

### Diameters (prompt 3): all in **mm**

| Field | Location |
|---|---|
| `sinus` | Aortic root at the sinuses of Valsalva |
| `stj` | Sinotubular junction |
| `mid_asc` | Mid ascending aorta |
| `prox_arch`, `mid_arch` | Proximal / mid aortic arch |
| `2_dist_lcca` | 2 cm distal to the left common carotid artery |
| `2_dist_lsca` | 2 cm distal to the left subclavian artery |
| `mid_desc` | Mid descending thoracic aorta |
| `2_prox_cel` | 2 cm above the celiac axis |
| `celiac`, `sma` | At the celiac axis / superior mesenteric artery |
| `sup_ra`, `inf_ra` | At the superior / inferior renal artery |
| `15_dist_ira` | 15 mm below the inferior renal artery |
| `aortic_bifur` | Aortic bifurcation |
| `aaa` | Abdominal aortic aneurysm |
| `max_aorta` | A global "maximum aortic diameter" line with no location given |
| `rcia_max/min`, `lcia_max/min` | Right / left common iliac artery, max and min |
| `reia_max/min`, `leia_max/min` | Right / left external iliac artery, max and min |
| `rcfa_max/min`, `lcfa_max/min` | Right / left common femoral artery, max and min |
| `max_asc_diameter` | Max of `sinus`, `stj`, `mid_asc` (Zone 0) |
| `max_arch_diameter` | Max of `prox_arch`, `mid_arch`, `2_dist_lcca` (Zones 1–2) |
| `max_desc_thoracic_diameter` | Max of `2_dist_lsca`, `mid_desc`, `2_prox_cel` (Zones 3–5) |
| `max_desc_abd_diameter` | Max of `celiac`, `sma`, `sup_ra`, `inf_ra`, `15_dist_ira`, `aortic_bifur`, `aaa` (Zones 6–9) |
| `max_diameter` | **Computed after the model** (not asked for): see rule 4 below |

### Post-processing applied after the model

These rules were applied in code to every dissection answer. Results in the paper include them.

1. **Value checks.** Yes/no fields accept y/yes/true/1 and n/no/false/0. `type` must be A or B. Zones must be whole numbers 0–11. Diameters must be positive numbers. Anything else is set to blank.
2. **Unit correction (cm → mm)**, applied to each prompt's answer separately:
   - `rcia_max`, `lcia_max`, `reia_max`, `leia_max`: a value below 5 is taken as cm and multiplied by 10.
   - *Aortic fields*: the four group max fields (`max_asc/arch/desc_thoracic/desc_abd_diameter`), `sinus` through `aortic_bifur`, and `max_aorta`. If **every** aortic value present is below 10, the report is in cm and all of them are multiplied by 10. Otherwise, each aortic value below 10 is blanked if the median of the aortic values ≥ 10 is above 15 (treated as an outlier), and multiplied by 10 if not.
   - Iliac/femoral min fields, femoral max fields and `aaa` are never changed.
3. **Merging the three prompts.** Start with every field blank. Copy the classification answer (`dissection`, `type`, `repaired`). Then the zones answer, and then the diameters answer, fill in any field for which they return a non-blank value. A report counts as failed if any of the three answers has no parseable JSON.
4. **`max_diameter`** = the largest value among all individual measurement fields except `sinus` (that is, `stj` … `aaa`, including `max_aorta` and the iliofemoral fields) and `max_arch_diameter`, `max_desc_thoracic_diameter`, `max_desc_abd_diameter`.
5. **Dissection keyword gate**, applied last. If `dissection = y` but the report text never contains *dissect*, *flap*, *false lumen* or *intimal tear* (case-insensitive), `dissection` is set to `n`, and `type`, `repaired`, both zones and `malperfusion` are blanked. Diameters are kept.

---

## Osteomyelitis

### Classification (`osteo_classification_prompt.txt`, radiology report)

| Field | Values |
|---|---|
| `osteo_class` | `1` no osteomyelitis, `2` possible / uncertain, `3` radiologically confirmed |
| `laterality` | `left` / `right` / `bilateral` |
| `osteo_location` | Free-text bone(s), lower-cased (e.g. `metatarsal`, `calcaneus`, `none`) |

An answer with a missing or invalid `osteo_class` or `laterality` was counted as a parse failure. `osteo_location` was lower-cased; blank became `unknown`.
