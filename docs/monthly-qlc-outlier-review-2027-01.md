# Monthly QLC outlier review — January 2027

Review of public QLC NVMe classification in [vmware/vcf-readiness](https://github.com/vmware/vcf-readiness) at commit `378dd1948d504206ffb33b6d57d361a79f0d319d` (31 December 2026, “Add 9.17.1 minimal source inventories”). This repository stores the review. The code under review is the public VCF Readiness tree.

Vendor NAND type below is taken from the cited product specification, product brief, or datasheet, checked on 1 January 2027.

## What changed since the December review

December reviewed `210f213a8a7746ad80de289029998ea45a9a4019` (9.14.0). Current `main` is 9.17.1. The QLC classifier changed in `c88cd8555521cd7103e1c4c0cc583b3a0ec2028e` (“Fix QLC drive classification false positives”, 26 November 2026) and that change is present in 9.17.1. `RI_SOURCES` and `namespace_candidate_source()` are unchanged from December. `memory_tiering.py` did not move.

The 9.15.1b2 change did four things:

- Dropped the blanket `MTFDL`, `MTFDKCC`, `MTFDKBN`, and `KCD8` prefixes.
- Added full 6500 ION ordering codes `MTFDKCC30T7TGR` and `MTFDKBN30T7TGR`.
- Matched Micron 6600 ION through `re.match(r"MTFDL[A-Z0-9]*QHF", model)` in `detect_qlc_nvme()`.
- Narrowed the Micron HCL aliases to those same product codes, and added a `7500` alias for `MTFDKCC7T6TGP`.

Those edits stop 9550, 6550 ION, 7600, 9400, and CD8 models from being marked QLC. They leave the 6500 ION marked QLC even though Micron’s own brief says the drive is TLC. The older false prefixes `KCF8`, `KFF8`, `SHGP`, `WUS4CB`, `CM5`, and `STJN` are still in `QLC_NVME_PREFIXES`.

## What was reviewed

`detect_qlc_nvme()` in `vcf_hci/hcl/cross_reference.py` returns true when the uppercased model contains the substring `QLC`, when the model matches `MTFDL…QHF`, or when the model starts with any entry in `QLC_NVME_PREFIXES` (`vcf_hci/constants.py`). The collector sets `is_qlc` from that function for direct-attached NVMe (`vcf_hci/collector/drive_topology.py`). Later uses:

- If a drive has no vSAN HCL match, `evaluate_drive_hcl_tier()` labels it “QLC NVMe — Not vSAN Certified” instead of the generic unverified badge.
- `namespace_candidate_source()` in `vcf_hci/hcl/memory_tiering.py` returns no TLC 1 DWPD evidence when `detect_qlc_nvme()` is true. That check runs before the `RI_SOURCES` patterns.
- MTAT hardware gating in `vcf_hci/plugins/mtat/hardware_gate.py` treats a QLC NVMe drive as unsupported for Memory Tiering. A host whose only NVMe drives are classified QLC is a hard block.

An HCL match still wins the vSAN badge. A false QLC prefix does not relabel a drive that already matched ESA or OSA. It does block the memory-tiering TLC candidate path, it supplies the QLC badge when the drive is off the HCL, and it can hard-block MTAT Memory Tiering.

Fuzzy HCL scoring is a separate path. `_MODEL_FAMILY_ALIASES` adds short family names when the model matches a pattern. An alias hit scores 5. When the drive capacity is known and the HCL row also contains that capacity token, the score gains 20. A total of 15 is enough to accept the row.

Checked on this tree:

| Model | `detect_qlc_nvme` |
| --- | --- |
| `MTFDLAL15T3THA` (9550 PRO) | false |
| `MTFDLAL30T7THL` (6550 ION) | false |
| `MTFDLBQ3T8THG` (7600 PRO) | false |
| `MTFDLAL30T7QHF` (6600 ION) | true |
| `MTFDKCC30T7TGH` (9400 PRO) | false |
| `MTFDKCC7T6TGP` (7500 PRO) | false |
| `MTFDKCC30T7TGR` (6500 ION) | true |
| `KCD81RUG15T3` (CD8-R) | false |
| `WUS4CB032D7P3E` (SN640) | true |
| `SHGP31-1000GM-2` (Gold P31) | true |
| `SSDPF2NV153TZN1` (D5-P5316) | false |

`KCD81RUG15T3` now reaches the CD8-R entry in `RI_SOURCES`. That path was blocked in December.

## Outliers that remain

These prefixes or product codes still classify TLC, SCM, or the wrong product as QLC.

### `MTFDKCC30T7TGR` and `MTFDKBN30T7TGR` — 6500 ION is TLC

The comment calls these “30.72 TB QLC ordering codes”. Micron’s 6500 ION product brief says “Micron 232-layer 3D TLC NAND”. The part chart prints the NAND character as `T` and the family as `GR`: `MTFDKCC30T7TGR` (U.3) and `MTFDKBN30T7TGR` (E1.L). Micron markets the drive as “QLC value. TLC performance.” Sequential endurance is 1.0 DWPD; 4 KB random endurance is 0.3 DWPD. The list header says matching prefixes have endurance below 1 DWPD and QLC NAND. The 6500 ION fails that NAND test.

Lenovo withdrew the ThinkSystem 6500 ION from marketing on 3 September 2026. The Lenovo guide still lists `MTFDKCC30T7TGR-1BK4DFCYY` and “Micron 232-layer 3D TLC NAND”. Drives already in the field keep the TLC classification.

The 9.15.1b2 change correctly stopped the shared `MTFDKCC` stem from catching 9400 PRO (`MTFDKCC30T7TGH`) and 7500 PRO (`MTFDKCC7T6TGP`). The remaining 6500 codes are still the wrong NAND call. `detect_qlc_nvme("MTFDKCC30T7TGR")` is true, so a 6500 ION that otherwise qualifies as an ESA TLC candidate is excluded from `namespace_candidate_source()`.

Sources: [6500 ION product brief](https://assets.micron.com/adobe/assets/urn:aaid:aem:7ae292a2-7897-4328-90e1-1485146834c1/renditions/original/as/6500-ion-nvme-ssd-product-brief.pdf), [6500 ION technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:55527cf3-550d-4873-b99b-4f02404ac36d/renditions/original/as/6500-ion-nvme-ssd-tech-prod-spec.pdf) (Rev. A, June 2023; features list “Micron 3D TLC NAND Flash”), [Lenovo ThinkSystem 6500 ION product guide](https://lenovopress.lenovo.com/lp1843-thinksystem-6500-ion-read-intensive-nvme-ssd) (withdrawn 3 September 2026).

### `WUS4CB` — Ultrastar DC SN640 TLC, not SN860 QLC

The comment says “WD Ultrastar DC SN860 (QLC NVMe)”. The SN640 data sheet lists `WUS4CB080D7P3E`, `WUS4CB016D7P3E`, `WUS4CB032D7P3E`, and `WUS4CB064D7P3E` as the 2 DW/D SKUs, with BiCS4 3D TLC NAND. The 0.8 DW/D siblings are `WUS4BB*`, which this prefix does not match. Published SN860 listings use `WUS4BA*`, not `WUS4CB`. `detect_qlc_nvme("WUS4CB032D7P3E")` is true.

Source: [Ultrastar DC SN640 data sheet](https://documents.sandisk.com/content/dam/asset-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-nvme-series/data-sheet-ultrastar-dc-sn640.pdf).

### `KCF8` and `KFF8` — not the published FL6 parts, and FL6 is not QLC

The comment says these are FL6 EDSFF QLC. Kioxia’s FL6 brief lists `KFL61HUL`, `KFL6XHUL`, `KFL6DHUL`, and `KFL6FHUL`: 2.5-inch U.3, XL-FLASH 1-bit/cell SLC, 60 DWPD. The brief is now marked end of sales. `KFL6` is not in `QLC_NVME_PREFIXES`. This pass still found no Kioxia QLC model that starts with `KCF8` or `KFF8`. A model field that literally begins with those four characters is marked QLC.

Source: [FL6 product brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-FL6-product-brief.pdf), [FL6 EOL brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD_FL6_product_brief_EOL.pdf).

### `CM5` — three characters, and CM5 is TLC

The comment says “Dell Express Flash CM5 NVMe (OEM-branded QLC)”. Kioxia’s CM5-R brief, marked end of sales, says 64-layer BiCS FLASH TLC, 1 DWPD. Published part numbers start with `KCM5` (`KCM51RUG15T3` and the SIE, SED, and FIPS variants), so `startswith("CM5")` misses those strings. It matches a model field that literally begins with `CM5`.

Source: [CM5-R product brief (EOL)](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD_CM5_R_2_5inch_Product_brief_EOL.pdf).

### `SHGP` — Gold P31 client TLC, not PE8010

The comment says “SK Hynix PE8010 / PE8011 (QLC NVMe U.2)”. SK hynix’s PE8000 page describes PE8010 and PE8030 as V5 TLC, 1 DWPD and 3 DWPD. The PE8010 datasheet lists `HFS960GETFEI-D430A`, `HFS1T9GETFEI-D430A`, `HFS3T8GETFEI-D430A`, and `HFS7T6GETFEI-D430A`. None of them start with `SHGP`. This pass did not find a public PE8011 ordering code that starts with `SHGP` either.

Model strings that do start with `SHGP` are the Gold P31 client SSD: `SHGP31-500GM-2`, `SHGP31-1000GM-2`, and `SHGP31-2000GM-2`. SK hynix’s Gold P31 product page lists “SK hynix 128L 3D TLC NAND Flash”. `detect_qlc_nvme("SHGP31-1000GM-2")` is true.

Sources: [PE8000 series](https://product.skhynix.com/products/ssd/essd/pe8000.go), [PE8010 datasheet](https://mis-prod-koce-homepage-cdn-01-blob-ep.azureedge.net/web/static_file/83013308663300.pdf), [Gold P31 product page](https://ssd.skhynix.com/gold_p31/), [Gold P31 launch note](https://news.skhynix.com/en/sk-hynix-to-expand-united-states-market-presence-with-the-launch-of-the-worlds-first-128-layer-nand-consumer-pcie-nvme-ssd/).

## Comment that still does not match a public model

`STJN` is commented as Seagate Nytro 5550H QLC, EDSFF E1.S. Seagate’s Nytro 5550/5350 data sheet lists 5550H as 3D eTLC, 3 DWPD, 2.5-inch 15 mm, with model numbers `XP12800LE70005` and the rest of the `XP*` set. No `STJN` model appears there, and the sheet does not describe an E1.S 5550H. This pass still found no public part that starts with `STJN`, so the prefix may be unused. The product named in the comment is eTLC either way. `detect_qlc_nvme("STJN")` is true; `detect_qlc_nvme("XP12800LE70005")` is false.

Source: [Nytro 5550/5350 data sheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/enterprise-rebranding/nytro-5550-5350-ssd/nytro-5550-5350-ssd-DS2099-2-2209US-en_US.pdf).

## Prefixes and tokens that were not false positives in this pass

- The `MTFDL…QHF` check matches Micron 6600 ION. The 6600 specification (Rev. A, September 2026) is G9 QLC. The chart marks NAND character `Q` and family `HF`. Form factors in that chart are U.2 (`AL`), E3.S (`BQ`), and E3.L (`BX`). Examples `MTFDLAL30T7QHF-1BQ1JABYY` and `MTFDLBX245T7QHF-1BQ1DFCYY` both return true. The same check leaves 9550 (`THA` / `THB`), 6550 ION (`THL`, G8 TLC, Rev. B February 2026), and 7600 (`THG` / `THS`, G9 TLC) false. The detector comment still mentions only 9550; 6550 ION and 7600 also use `MTFDL`. Sources: [6600 ION technical product specification](https://www.micron.com/content/dam/micron/global/public/products/storage/ssds/data-center/6600/6600-ion-ssd-technical-product-specification.pdf), [6550 ION technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:823ddb16-1baa-4439-b06c-da66b36274d5/renditions/original/as/6550-ion-nvme-ssd-tech-prod-spec.pdf), [7600 technical product specification](https://www.micron.com/content/dam/micron/global/public/products/storage/ssds/data-center/7600/7600-ssd-tech-spec.pdf), [9550 technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:8c1e2b9b-d81a-45f0-9a9f-8edcd6c23ec9/renditions/original/as/9550-nvme-ssd-tech-prod-spec.pdf).
- `RLC9` matches the Kioxia LC9 series. The 2026 briefs call it BiCS FLASH generation 8 QLC. U.2 parts include `RLC9CZB122T` and `RLC9CZB30T7`. E3.S parts use `RLC9CZR` / `RLC9CDR`. The 245.76 TB E3.L part is `RLC9CZV245T`. All of those start with `RLC9`. Sources: [LC9 U.2 brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-LC9-Product-brief.pdf) (Rev. 1.1, 2026), [LC9 E3.S brief](https://europe.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-LC9-E3.S-Product-brief.pdf), [LC9 E3.L brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-LC9-E3.L-Product-brief.pdf).
- `SBFPF` is commented as Solidigm D5-P5430 only. P5430 is 192-layer QLC, and `SBFPF2BU` is the U.2 series. `SBFPF2BV` is D5-P5336, also 192-layer QLC, so the prefix is wider than the comment and still QLC for those two series. D7-P5520 and D7-P5620 TLC parts use `SSDPF*`, which is a different alias (`P5520` / `P5620`) and is not in the QLC list. Sources: [D5-P5430 product brief](https://www.solidigm.com/content/dam/solidigm/en/site/products/technology/p5430-product-brief/documents/read-dominant-workloads-qlc-performance-white-paper.pdf), [D5-P5336 product brief](https://www.solidigm.com/content/dam/solidigm/en/site/products/technology/p5336-product-brief/documents/solidigm-d5-p5336-product-brief.pdf).
- `SSDPE2NV` matches Intel D5-P4326 (`SSDPE2NV153T8`, QLC) and D5-P4320 (`SSDPE2NV076T8`, QLC). The comment names only P4326. Both published series behind this prefix are QLC. The E1.L P4326 ordering code is `SSDPEWNV`, which this prefix does not match.
- `MZWMO` and `MZ3MO` match Samsung BM1743. Lenovo’s BM1743 guide lists `MZWMO15THCLF-00AW7`, `MZWMO30THCLF-00AW7`, `MZWMO61THCLF-00AW7`, and `MZWMOA2THCPA-00AW7` and calls the NAND QLC V-NAND. Broadcom’s HBA compatibility table also lists BM1743 E3.S parts `MZ3MO15THCLC`, `MZ3MO30THCLF`, and `MZ3MO61THCPA`. Samsung’s PM1743 U.2 datasheet uses `MZWLO*` and decodes the line-up character as “VNAND 3bit MLC”, Samsung’s name for TLC. The QLC prefixes do not match PM1743.

Micron 9650 uses `MTFDM*` (`MTFDMBQ30T7THM`, G9 TLC). That stem is outside both the old `MTFDL` prefix and the current `QHF` check. `detect_qlc_nvme("MTFDMBQ30T7THM-2BP1JABYY")` is false.

## Related alias outliers

`_MODEL_FAMILY_ALIASES` still groups `MZWMO` and `MZ3MO` with `PM1743` and `BM1743` in one alias. PM1743 and BM1743 are different NAND generations. A BM1743 model such as `MZWMO15THCLF` can score against a PM1743 HCL row when the row contains `PM1743` and the 15.36 TB token. The QLC flag on `MZWMO` is the correct NAND call. The shared alias is not.

The alias pattern `KCD6|KCD8|KCD9` still awards the tokens `CD6`, `CD8`, and `CD9` together. A CD8-R 15.36 TB model can therefore score against a CD6 HCL row that contains `CD6` and `15.36`. Dropping `KCD8` from the QLC list did not split that alias.

`SBFPF` still aliases only to `P5430`. A D5-P5336 model `SBFPF2BV153T` is marked QLC, which is the right NAND call, and can still score as P5430 when an HCL row contains `P5430` and the matching capacity token.

The Micron alias cleanup is otherwise holding. `MTFDLAL30T7THA` no longer scores as `6600`. `MTFDKCC30T7TGH` no longer scores as `6500`. `MTFDKCC7T6TGP` now scores as `7500`.

## Coverage gaps, separate from the false positives

- The constants comment still says “Samsung PM9C3 (PCIe Gen5 QLC)” and that `MZWL` is not a safe prefix because `MZWLJ` is PM9A1 TLC. Samsung’s public enterprise SSD page lists BM1743 and BM1773 as the QLC families and uses PM names for the TLC lines (PM1743, PM1753, PM1763, PM9A3). This pass did not find an official Samsung datasheet that identifies a product named PM9C3 as QLC, and it did not find a unique PM9C3 ordering prefix. The comment’s “>4 TB capacity heuristic” is not what `detect_qlc_nvme()` does. A drive over 4 TB with no HCL match gets a separate “Large NVMe (>4TB)” badge, which does not set the QLC flag.
- Intel / Solidigm D5-P5316 QLC parts use `SSDPF2NV…` (U.2) and `SSDPFWNV…` (E1.L). The list has `SSDPE2NV` (P4320 / P4326) and does not have `SSDPF2NV`. `detect_qlc_nvme("SSDPF2NV153TZN1")` is false. The `SSDPF` alias maps those models to `P5520` / `P5620`, which is a separate HCL-scoring issue. Solidigm D5-P5336 `SBFPF2BV` is already covered by `SBFPF`. Source: [D5-P5316 product brief](https://www.solidigm.com/content/dam/solidigm/en/site/products/data-center/d5/p5316/documents/d5-p5316-series-product-brief.pdf).
- SK hynix PS1101 is a QLC enterprise SSD. SK hynix’s FMS 2026 note describes the PS1101 as QLC and says sample shipments to major cloud customers were planned from August 2026. This pass did not find a published ordering code, so there is no prefix to add without guessing. A model string that is only `PS1101` does not contain the literal `QLC`. Source: [SK hynix FMS 2026 note](https://news.skhynix.co.kr/fms-2026/).
- Samsung BM1773 is a PCIe Gen5 QLC SSD, up to 245.76 TB, U.2 and E3.S, announced on Samsung’s site and in a 16 September 2026 tech blog. This pass did not find a published BM1773 ordering code. Do not assume it reuses `MZWMO` / `MZ3MO`. Sources: [BM1773 product page](https://semiconductor.samsung.com/ssd/enterprise-ssd/bm1773/), [BM1773 tech blog](https://semiconductor.samsung.com/news-events/tech-blog/samsung-bm1773-ultra-high-density-storage-solution-for-ai-data-centers/).

## Suggested correction, not applied here

This review does not change vmware/vcf-readiness.

1. Drop `MTFDKCC30T7TGR`, `MTFDKBN30T7TGR`, `WUS4CB`, `KCF8`, `KFF8`, `CM5`, and `SHGP` from `QLC_NVME_PREFIXES`. Keep the 6500 alias if HCL matching still needs it; stop treating those codes as QLC.
2. Leave the `MTFDL…QHF` check. Add regressions that `MTFDLAL15T3THA` (9550 PRO), `MTFDLAL30T7THL` (6550 ION), and `MTFDLBQ3T8THG` (7600 PRO) stay false, and that `MTFDLAL30T7QHF` stays true.
3. Keep `KCD8` off the QLC list. Keep the regression that `KCD81RUG15T3` stays false and still resolves through the CD8-R entry in `RI_SOURCES`.
4. Split the `PM1743` / `BM1743` alias so an `MZWMO` model cannot score as PM1743. Split the `KCD6|KCD8|KCD9` alias so a CD8 model is not also a CD6 or CD9 candidate. Split the `SBFPF` alias so a `SBFPF2BV` model is not scored as P5430.
5. Leave `STJN` out until a vendor part list shows a model that starts with it. Leave `SBFPF`, and extend its comment to include D5-P5336 (`SBFPF2BV`). Extend the `SSDPE2NV` comment to include D5-P4320.
6. Do not add a PS1101 or BM1773 prefix until the vendor publishes an ordering code. Re-check the PM9C3 comment against an official Samsung datasheet before treating that name as a QLC coverage gap.
7. Add `SSDPF2NV` only after confirming the P5316 U.2 ordering codes still use that stem, and add `SSDPFWNV` separately if E1.L P5316 models need the same QLC flag.
