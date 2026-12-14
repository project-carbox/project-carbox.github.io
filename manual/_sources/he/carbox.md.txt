# ספריית Carbox המדעית — פקודות, קודים וממשק תכנות API

**Carbox** היא ספריית מחשוב מדעית ייעודית לקריסטלוגרפיה מקרו-מולקולרית ברזולוציה גבוהה. מסמך זה מספק מדריך מקיף לכל פקודות שורת הפקודה (CLI), הפרמטרים, פלטי המסוף, דוגמאות קוד Python והניסוחים המתמטיים.

---

## 1. ממשק שורת הפקודה (CLI)

תחביר השימוש הכללי:

```bash
$ carbox <command> [options]
```

להצגת רשימת פקודות המשנה הנתמכות או עזרה עבור פקודה ספציפית:

```bash
$ carbox --help
$ carbox <command> -h
```

### פקודות משנה מרכזיות
- **`analyze`**: ניתוח מבנה PDB יחיד או סריקה מסיבית על גבי מאות מבנים.
- **`validate`**: ביקורת אטומים חשודים והפקת אילוצי מרחק עבור Carbox Refinement.
- **`refine`**: עידון ורגולריזציה גיאומטרית של מגעים קרבוקסיליים חריגים.
- **`ligands`**: סריקת קרבוקסילטים של ליגנדים (HETATM) מול שיירי Asp/Glu.
- **`plot`**: הפקת גרפי פיזור והתפלגות באיכות פרסום (300 DPI).
- **`pdblist`**: משיכת רשימת מבנים ברזולוציה גבוהה מ-RCSB API v2.
- **`density`**: דגימת מפות צפיפות אלקטרונים (2Fo-Fc / Fo-Fc) וניתוח פיק פרוטון.
- **`macro`**: הפקת סקריפט מאקרו אוטומטי `.CXL` עבור ויזואליזציה קריסטלוגרפית.
- **`serve`**: הפעלת שרת ה-API וסטודיו ה-WebGL המקומי.

---

## 2. פקודה: `carbox analyze`

מנתחת קוד PDB יחיד, **כל קובץ מבנה מקומי שלא פורסם ב-PDB** (`.cif`, `.mmcif`, `.pdb`, `.ent`, `.bcif`, `.gz`) יחד עם קבצי רפלקציה/מפות מקומיים (`.mtz`, `-sf.cif`, `.ccp4`, `.mrc`, `.map`), תיקייה מקומית של גבישים, או סריקה רחבה מ-RCSB PDB.

### דוגמה 1: ניתוח מבנה PDB יחיד
```bash
$ carbox analyze 8JZ8 -o 8jz8_results.csv
```

### דוגמה 2: קבצים מקומיים (ללא PDB) עם `.mtz`, `-sf.cif` או מפות `.ccp4`
```bash
# קובץ .cif מקומי + .mtz (תומך ב-FWT/PHWT, DELFWT/PHDELWT וגם ב-FP/I גולמי בלבד)
$ carbox analyze my_enzyme.cif --mtz my_enzyme.mtz -o results.csv

# זיהוי אוטומטי של קובצי .mtz / .ccp4 באותה תיקייה
$ carbox analyze my_enzyme.cif -o results.csv

# קובץ .pdb.gz עם מפות 2mFo-DFc ו-mFo-DFc או -sf.cif
$ carbox analyze my_enzyme.pdb.gz --map my_2fofc.ccp4 --diffmap my_fofc.ccp4 -o results.csv
$ carbox analyze my_enzyme.cif --sf my_enzyme-sf.cif -o results.csv

# סריקת תיקייה מקומית שלמה של מבנים
$ carbox analyze ./my_unpublished_crystals/ -o local_survey.csv
$ carbox batch ./my_unpublished_crystals/ -o local_survey.csv --report summary.html
```

### טבלת פרמטרים ואפשרויות
| אפשרות | סוג | ברירת מחדל | תיאור |
| :--- | :--- | :--- | :--- |
| `-p`, `--pdb`, `-i`, `--input` | `str` | `None` | קוד PDB בארבע אותיות (`8JZ8`), קובץ `.cif`/`.mmcif`/`.pdb`/`.ent`/`.bcif`(`.gz`) מקומי, או תיקייה מקומית. |
| `-m`, `--mtz`, `--hklin` | `str` | `None` | קובץ רפלקציות/מפה `.mtz` מקומי (`FWT`/`PHWT`, `DELFWT`/`PHDELWT`, או `FP`/`I` גולמי). |
| `--sf` | `str` | `None` | קובץ פקטורי מבנה mmCIF (`-sf.cif` / `.sf.cif.gz`). |
| `--map` | `str` | `None` | מפת צפיפות אלקטרונים `2mFo-DFc` מקומית (`.ccp4` / `.mrc` / `.map`). |
| `--diffmap` | `str` | `None` | מפת הפרש `mFo-DFc` מקומית לזיהוי שגיאות מודל ופיקי פרוטון. |
| `--symmetry` | `flag` | `False` | סריקת מגעי סימטריה גבישיים בין-מולקולריים. |
| `--limit` / `--all` | `int` / `flag` | `None` | מספר מבנים מ-RCSB (`--all` סורק את כל המבנים עם נתוני SF ניסיוניים). |
| `--resolution` | `float` | `2.00` | סף רזולוציה מקסימלי באנגסטרום ($\text{Å}$). |
| `--max-distance` | `float` | `3.00` | סף מרחק מקסימלי $d_{O\cdots O}$ ($\text{Å}$, פרוטוקול פרופ' גריב מורשודוב). |
| `--min-occupancy`| `float` | `1.00` | סף תפוסה אטומית לסינון קונפורמציות מפוצלות. |
| `--exclude-metals`| `flag`| `False` | סינון זוגות בתיאום יוני מתכת ($d \le 2.80\,\text{Å}$). |
| `-o`, `--output` | `str` | `None` | נתיב לקובץ פלט CSV נקי בן 32 עמודות (`pKa_Engine` מופיע פעם אחת בלבד בשורה 1). |

### סכמת CSV נקייה בת 32 עמודות (`OUTPUT_FIELDS`)
- **מבנה וגיאומטריה:** `PDB`, `Resolution`, `Crystal_pH`, `Occupancy`, `Res1`, `Res2`, `Distance_A`
- **סטטיסטיקת B-Factor ($z = (B_0 - \bar{B})/\sigma_B$, חריג $z > 3$):** `B1_iso`, `B2_iso`, `Struct_Mean_B`, `Struct_SD_B` (בסיס אטומים כבדים של הפולימר מנוקה באמצעות Tukey IQR, $Q_1 - 1.5\cdot\text{IQR} \le B \le Q_3 + 1.5\cdot\text{IQR}$, למניעת ניפוח $\sigma_B$ עקב לולאות לא-מסודרות), `B_Quality`
- **RSCC והתמרת Fisher-Z ($z = \frac{1}{2}\ln\frac{1+\text{CC}'}{1-\text{CC}'}$):** `RSCC_Res1`, `RSCC_Res2`, `FisherZ_Res1`, `FisherZ_Res2`, `Struct_Mean_FisherZ`, `Struct_SD_FisherZ`, `Density_Status`
- **ממס ומתכות:** `Closest_Water_A`, `Environment`, `Nearest_Metal`, `Nearest_Metal_Dist_A`, `Is_Metal_Coordinated`
- **תרמודינמיקת pKa / pH (הנדרסון-הסלבאך $\text{Pct} = \frac{100}{1 + 10^{\text{pH} - \text{p}K_a}}$):** `pKa_Res1`, `pKa_Res2`, `pKa_Max`, `pKa_Engine` (מצוין פעם אחת בלבד בטבלה), `Protonated_Pct_pH74`, `Protonated_Pct_Crystal_pH` (גבולות שיווי-משקל תרמודינמי: מדווח כ-`>99.9` עבור $\ge 99.95\%$ וכ-`<0.1` עבור $\le 0.05\%$, לעולם לא `100.0` או `0.0`), `pKa_Assessment`, `Protonation_Verdict`

---

## 3. פקודה: `carbox validate`

ביקורת אטום יחיד במבנה לזיהוי התנגשויות סטריות, חריגות פקטור B והפקת אילוצי מרחק:

```bash
$ carbox validate -p 4LGN --atom "A:75:OD2" --clash-cutoff 2.40 --out-restraints restraints.txt
```

---

## 4. העברת פרוטון קוונטית: `simulate_proton_transfer`

Carbox ממדלת את תנועת הפרוטון בין החמצנים באמצעות פוטנציאל מורס כפול מצומד:

### קוד Python: סימולציה קדימה, אחורה ("פיות הפוכות") ודו-כיווני

```python
import numpy as np
from carbox.simulation.proton_transfer import simulate_proton_transfer

# קואורדינטות אטומיות של חמצני הקרבוקסיל
coord_donor = (10.12, 14.50, 22.30)     # Asp25 OD2
coord_acceptor = (10.12, 14.50, 24.75)  # Glu102 OE2 (d = 2.45 Å)

# 1. סימולציה קדימה (Asp25 -> Glu102)
res_fwd = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="forward",
    num_steps=50
)
print("מחסום אנרגיה קדימה :", res_fwd.barrier_height_kcal, "kcal/mol")
print("משטר קשר מימן     :", res_fwd.hbond_regime)

# 2. סימולציה בכיוון הפוך ("פיות הפוכות": Glu102 -> Asp25)
# החלפת פיות החמצן וחישוב מחסום האנרגיה ההפוך
res_rev = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="reverse",
    num_steps=50
)
print("מחסום אנרגיה הפוך   :", res_rev.barrier_height_kcal, "kcal/mol")
print("הסתברות מנהור       :", res_rev.tunneling_probability)

# 3. סימולציה דו-כיוונית של תנועת הלוך-חזור
res_bidi = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    direction="bidirectional",
    num_steps=40
)
print("נקודות במסלול התנועה:", len(res_bidi.trajectory))
```

---

## 5. מנוע גרפים טופולוגי: `carbox.graph`

קוד Python עצמאי לחלוטין לבניית רשתות מולקולריות וחישוב פריסה מרחבית:

```python
import carbox.graph as cg

# יצירת גרף מגעים לא-מכוון
G = cg.MolecularGraph()

# הוספת שיירים ומשקולות מרחק
G.add_node("Asp25", resn="ASP", chain="A", pka=8.75)
G.add_node("Asp25_prime", resn="ASP", chain="B", pka=3.90)
G.add_node("Thr26", resn="THR", chain="A")
G.add_node("Wat501", resn="HOH", chain="A")

# הוספת קשתות מגע
G.add_edge("Asp25", "Asp25_prime", weight=2.45, interaction="LBHB")
G.add_edge("Asp25", "Thr26", weight=2.85, interaction="H-bond")
G.add_edge("Thr26", "Wat501", weight=2.72, interaction="Solvation")

# 1. מציאת מסלול קצר ביותר (דייקסטרה)
path = cg.shortest_path(G, "Asp25_prime", "Wat501", weight="weight")
print("נתיב חוט הפרוטונים:", path)

# 2. מדדי מרכזיות
deg_cent = cg.degree_centrality(G)
print("מרכזיות דרגה:", deg_cent)

# 3. זיהוי מעגלים מינימליים
cycles = cg.cycle_basis(G)
print("מעגלים וטבעות שזוהו:", cycles)

# 4. פריסת קפיצים דו-ממדית (Fruchterman-Reingold)
layout_coords = cg.spring_layout(G, iterations=50, seed=42)
for node, (x, y) in layout_coords.items():
    print(f"צומת {node:12s} -> קואורדינטת פריסה: ({x:+.3f}, {y:+.3f})")
```

---

## 6. שילוב עם Carbox Refinement ו-Carbox Refinement

```bash
$ carbox refine \
    --model model.cif \
    --hklin data.mtz \
    --restraints carbox_restraints.txt \
    --hydrogen all \
    --ncycle 10 \
    -o refined_carbox
```
