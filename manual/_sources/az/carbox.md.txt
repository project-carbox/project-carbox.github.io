# Carbox Elmi Kitabxanası — Əmrlər, Kodlar və API Təlimatı

**Carbox** makromolekulyar kristal strukturlarında protonlaşma halları və hidrogen rabitələrini tədqiq edən yüksək məhsuldarlıqlı elmi hesablama biologiyası mühərrikidir. Bu sənəd bütün terminal əmrlərini, parametrləri, terminal çıxışlarını, Python kodlarını və riyazi düsturları tam şəkildə təqdim edir.

---

## 1. Əmr Sətiri İnterfeysi (CLI)

Əsas istifadə sintaksisi:

```bash
$ carbox <əmr> [seçimlər]
```

Dəstəklənən bütün alt-əmrlərə və ya hər hansı bir əmrin köməyinə baxmaq üçün:

```bash
$ carbox --help
$ carbox <əmr> -h
```

### Dəstəklənən Əsas Əmrlər
- **`analyze`**: Tək PDB kodu / mmCIF faylının analizi və ya minlərlə PDB strukturu üzərində kütləvi skrining.
- **`validate`**: Şübhəli atomların auditi və Carbox Refinement xarici məhdudiyyətlərinin çıxarılması.
- **`refine`**: Anomal karboksil təmaslarının həndəsi nizamlanması və dəqiqləşdirilməsi.
- **`ligands`**: HETATM liqand karboksilatlarının Asp/Glu ilə qarşılıqlı təsir analizi.
- **`plot`**: 300 DPI çap keyfiyyətli paylanma qrafiklərinin yaradılması.
- **`pdblist`**: RCSB API-dən yüksək ayırdetməli PDB siyahısının çəkilməsi.
- **`density`**: 2Fo-Fc / Fo-Fc elektron sıxlığı nümunələnməsi və proton piklərinin təhlili.
- **`macro`**: `.CXL` makro skriptinin generasiyası.
- **`serve`**: Lokal WebGL Studiya və API serverinin işə salınması.

---

## 2. Əmr: `carbox analyze`

Tək PDB strukturunu, **PDB-də olmayan istənilən lokal zülal faylını** (`.cif`, `.mmcif`, `.pdb`, `.ent`, `.bcif`, `.gz`) lokal refleksiya/xəritə faylları (`.mtz`, `-sf.cif`, `.ccp4`, `.mrc`, `.map`) ilə birlikdə, bütöv bir lokal qovluğu və ya RCSB PDB üzrə kütləvi skriningi icra edir.

### Nümunə 1: Tək PDB Strukturunun Analizi
```bash
$ carbox analyze 8JZ8 -o 8jz8_results.csv
```

#### Terminal Çıxış Loqu:
```text
==============================================================
  Carbox – Anomalous Carboxyl Contact Analysis
  Version 0.4.5
  Mode: Single Structure Analysis  |  Entry: 8JZ8
==============================================================

[+] Found 1 anomalous carboxyl contact(s) (d <= 3.00 A):

Entry      Res_A  pH_cr  Residue 1        Residue 2        Dist(A) B1/B2         Mean+-SD(B)   RSCC1/2       FisherZ(u+-s)   PROPKA pKa1/2 Protonation Verdict
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
8JZ8       0.89   6.0    A_89_GLU_OE1     A_101_ASP_OD1    2.503   6.5/6.4       8.85+-5.76    0.997/0.998   2.85+-0.47      3.60/9.76     Confirmed Protonated (COOH...COO-) - PROPKA pKa=9.76 > 8.0
```

### Nümunə 2: PDB-də Olmayan Lokal `.cif`/`.pdb` + `.mtz` / `-sf.cif` / `.ccp4` Faylları
```bash
# Lokal .cif + .mtz (həm FWT/PHWT, DELFWT/PHDELWT, həm də yalnız FP/I amplitudalı MTZ-lər)
$ carbox analyze my_enzyme.cif --mtz my_enzyme.mtz -o results.csv

# Avtomatik qonşu fayl tapılması: eyni qovluqda my_enzyme.mtz / my_enzyme.ccp4 varsa
$ carbox analyze my_enzyme.cif -o results.csv

# Lokal .pdb.gz + 2mFo-DFc / mFo-DFc xəritələri və ya -sf.cif
$ carbox analyze my_enzyme.pdb.gz --map my_2fofc.ccp4 --diffmap my_fofc.ccp4 -o results.csv
$ carbox analyze my_enzyme.cif --sf my_enzyme-sf.cif -o results.csv

# Bütün bir lokal qovluqdakı strukturların skan edilməsi
$ carbox analyze ./my_unpublished_crystals/ -o local_survey.csv
$ carbox batch ./my_unpublished_crystals/ -o local_survey.csv --report summary.html
```

### Parametrlər Cədvəli
| Seçim | Tip | Standart | Təsvir |
| :--- | :--- | :--- | :--- |
| `-p`, `--pdb`, `-i`, `--input` | `str` | `None` | 4 simvollu PDB kodu (`8JZ8`), lokal `.cif`/`.mmcif`/`.pdb`/`.ent`/`.bcif`(`.gz`) faylı və ya qovluq yolu. |
| `-m`, `--mtz`, `--hklin` | `str` | `None` | Lokal MTZ refleksiya faylı (`FWT`/`PHWT`, `DELFWT`/`PHDELWT` və ya fazasız `FP`/`I`). |
| `--sf` | `str` | `None` | Lokal mmCIF struktur faktoru faylı (`-sf.cif` / `.sf.cif.gz`). |
| `--map` | `str` | `None` | Lokal real-fəza `2mFo-DFc` elektron sıxlığı xəritəsi (`.ccp4` / `.mrc` / `.map`). |
| `--diffmap` | `str` | `None` | Lokal `mFo-DFc` fərq xəritəsi (`.ccp4` / `.mrc` / `.map`) — model səhvi və proton piki yoxlaması. |
| `--symmetry` | `flag` | `False` | Kristal simmetriya kontaktlarını da skan edir. |
| `--limit` / `--all` | `int` / `flag` | `None` | RCSB-dən çəkiləcək struktur sayı (`--all` eksperimental SF datası olan bütün strukturları skan edir). |
| `--resume` / `--overwrite` | `flag` | `False` | Təhlükəsiz CSV davametdirmə (`~/.carbox/checkpoints`) və ya yenidən yazma. |
| `--resolution` | `float` | `2.00` | Maksimum kristal ayırdetmə həddi ($\text{Å}$). |
| `--max-distance` | `float` | `3.00` | Maksimum oksigen-oksigen məsafəsi $d_{O\cdots O}$ ($\text{Å}$, Prof. Qərib Mürşüdov protokolu). |
| `--water-burial` | `float` | `3.00` | Ən yaxın kristal suyuna olan məsafə həddi ($d_w$). |
| `--min-occupancy`| `float` | `1.00` | Natamam doluluğu olan atomları kənarlaşdırmaq üçün minimum doluluq. |
| `--exclude-metals`| `flag`| `False` | Metal koordinasiyasında ($d \le 2.80\,\text{Å}$) olan cütləri kənarlaşdırır. |
| `-o`, `--output` | `str` | `None` | 32 sütunlu təmiz CSV faylının çıxış yolu (`pKa_Engine` yalnız 1-ci sətirdə yazılır). |

### Təmiz 32 Sütunlu CSV Sxemi (`OUTPUT_FIELDS`)
- **Struktur və Həndəsə:** `PDB`, `Resolution`, `Crystal_pH`, `Occupancy`, `Res1`, `Res2`, `Distance_A`
- **B-Faktor Statistikası ($z = (B_0 - \bar{B})/\sigma_B$, outlier $z > 3$):** `B1_iso`, `B2_iso`, `Struct_Mean_B`, `Struct_SD_B` (Tukey IQR ilə təmizlənmiş polimer ağır-atom bazası, $Q_1 - 1.5\cdot\text{IQR} \le B \le Q_3 + 1.5\cdot\text{IQR}$ — nizamsız səth ilmələrinin $\sigma_B$-ni şişirtməsinin qarşısını alır), `B_Quality`
- **Elektron Sıxlığı RSCC və Fisher Z-Çevrilməsi ($z = \frac{1}{2}\ln\frac{1+\text{CC}'}{1-\text{CC}'}$):** `RSCC_Res1`, `RSCC_Res2`, `FisherZ_Res1`, `FisherZ_Res2`, `Struct_Mean_FisherZ`, `Struct_SD_FisherZ`, `Density_Status`
- **Həlledici və Metal:** `Closest_Water_A`, `Environment`, `Nearest_Metal`, `Nearest_Metal_Dist_A`, `Is_Metal_Coordinated`
- **pKa / pH Termodinamikası (Henderson–Hasselbalch $\text{Pct} = \frac{100}{1 + 10^{\text{pH} - \text{p}K_a}}$):** `pKa_Res1`, `pKa_Res2`, `pKa_Max`, `pKa_Engine` (cədvəldə yalnız 1 dəfə qeyd olunur), `Protonated_Pct_pH74`, `Protonated_Pct_Crystal_pH` (termodinamik tarazlıq standartı: $\ge 99.95\%$ üçün `>99.9`, $\le 0.05\%$ üçün `<0.1` yazılır, heç vaxt qeyri-fiziki `100.0` və ya `0.0` göstərilmir), `pKa_Assessment`, `Protonation_Verdict`

---

## 3. Əmr: `carbox validate`

Struktur daxilindəki konkret atomu yoxlayır, sterik toqquşmaları, B-faktor kənarlaşmalarını analiz edir və Carbox Refinement məhdudiyyətlərini çıxarır:

```bash
$ carbox validate -p 4LGN --atom "A:75:OD2" --clash-cutoff 2.40 --out-restraints restraints.txt
```

---

## 4. Kvant Proton Ötürülməsi: `simulate_proton_transfer`

Carbox donor və akseptor oksigenləri arasında 1D kvant proton ötürülməsini qoşalaşmış Morse potensialı ilə simulyasiya edir:

### Python Kodu: Düzünə, Əksinə ("Əks Ağız") və İkiistiqamətli Simulyasiya

```python
import numpy as np
from carbox.simulation.proton_transfer import simulate_proton_transfer

# Karboksil oksigenlərinin koordinatları
coord_donor = (10.12, 14.50, 22.30)     # Asp25 OD2
coord_acceptor = (10.12, 14.50, 24.75)  # Glu102 OE2 (d = 2.45 Å)

# 1. Düzünə simulyasiya (Asp25 -> Glu102)
res_fwd = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="forward",
    num_steps=50
)
print("Düzünə Maneə :", res_fwd.barrier_height_kcal, "kcal/mol")
print("Rejim        :", res_fwd.hbond_regime)

# 2. Əks simulyasiya ("Əks Ağız": Glu102 -> Asp25)
# Ağızları dinamik dəyişir və əks maneəni yenidən hesablayır
res_rev = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="reverse",
    num_steps=50
)
print("Əks Maneə    :", res_rev.barrier_height_kcal, "kcal/mol")
print("Tunelləmə    :", res_rev.tunneling_probability)

# 3. İkiistiqamətli tam dövrə simulyasiyası
res_bidi = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    direction="bidirectional",
    num_steps=40
)
print("Trayektoriya Nöqtələri:", len(res_bidi.trajectory))
```

---

## 5. Doğma Topoloji Qraf Mühərriki: `carbox.graph`

Heç bir xarici asılılıq olmadan, 100% təmiz daxili qraf alqoritmləri:

```python
import carbox.graph as cg

# Qeyri-istiqamətli molekulyar əlaqə qrafı yarat
G = cg.MolecularGraph()

# Qovşaqlar əlavə et
G.add_node("Asp25", resn="ASP", chain="A", pka=8.75)
G.add_node("Asp25_prime", resn="ASP", chain="B", pka=3.90)
G.add_node("Thr26", resn="THR", chain="A")
G.add_node("Wat501", resn="HOH", chain="A")

# Çəkili tillər əlavə et
G.add_edge("Asp25", "Asp25_prime", weight=2.45, interaction="LBHB")
G.add_edge("Asp25", "Thr26", weight=2.85, interaction="H-bond")
G.add_edge("Thr26", "Wat501", weight=2.72, interaction="Solvation")

# 1. Ən qısa yol (Deykstra)
path = cg.shortest_path(G, "Asp25_prime", "Wat501", weight="weight")
print("Proton xətti yolu:", path)

# 2. Mərkəzilik dərəcəsi
deg_cent = cg.degree_centrality(G)
print("Dərəcə Mərkəziliyi:", deg_cent)

# 3. Minimum tsikl bazisi
cycles = cg.cycle_basis(G)
print("Aşkar edilən halqalar:", cycles)

# 4. Fruchterman-Reingold 2D yay düzülüşü
layout_coords = cg.spring_layout(G, iterations=50, seed=42)
for node, (x, y) in layout_coords.items():
    print(f"Qovşaq {node:12s} -> 2D Koordinat: ({x:+.3f}, {y:+.3f})")
```

---

## 6. Carbox Refinement və Carbox Refinement İnteqrasiyası

```bash
$ carbox refine \
    --model model.cif \
    --hklin data.mtz \
    --restraints carbox_restraints.txt \
    --hydrogen all \
    --ncycle 10 \
    -o refined_carbox
```
