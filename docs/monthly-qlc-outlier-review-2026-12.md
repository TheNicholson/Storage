# Monthly QLC outlier review — December 2026

Review of public QLC NVMe classification in [vmware/vcf-readiness](https://github.com/vmware/vcf-readiness) at commit `210f213a8a7746ad80de289029998ea45a9a4019` (20 November 2026, “Add stable 9.14.0 customer inventories”). This repository stores the review. The code under review is the public VCF Readiness tree.

Vendor NAND type below is taken from the cited product specification, product brief, or datasheet, checked on 1 December 2026.

## What changed since the November review

`QLC_NVME_PREFIXES`, `detect_qlc_nvme()`, `_MODEL_FAMILY_ALIASES`, and `RI_SOURCES` are identical to the tree reviewed in November (`b278505964004e535d9f669790d91745431359b4`). The only commit after that point adds customer SBOM inventories. None of the November false prefixes were removed.

The new evidence this month is a third TLC family under `MTFDL`, a clearer view of the HCL alias collisions those prefixes create, and a published client model that `SHGP` actually matches.

## What was reviewed

`detect_qlc_nvme()` in `vcf_hci/hcl/cross_reference.py` returns true when the uppercased model contains the substring `QLC`, or when the model starts with any entry in `QLC_NVME_PREFIXES` (`vcf_hci/constants.py`). The collector sets `is_qlc` from that function for direct-attached NVMe (`vcf_hci/collector/drive_topology.py`). Two later uses matter:

- If a drive has no vSAN HCL match, `evaluate_drive_hcl_tier()` labels it “QLC NVMe — Not vSAN Certified” instead of the generic unverified badge.
- `namespace_candidate_source()` in `vcf_hci/hcl/memory_tiering.py` returns no TLC 1 DWPD evidence when `detect_qlc_nvme()` is true. That check runs before the `RI_SOURCES` patterns, so a prefix hit suppresses a later TLC product brief for the same model.

An HCL match still wins the vSAN badge. A false QLC prefix does not relabel a drive that already matched ESA or OSA. It does block the memory-tiering TLC candidate path, and it supplies the QLC badge when the drive is off the HCL.

Fuzzy HCL scoring is a separate path. `_MODEL_FAMILY_ALIASES` adds short family names when the model matches a pattern. An alias hit scores 5. When the drive capacity is known and the HCL row also contains that capacity token, the score gains 20. A total of 15 is enough to accept the row. An alias plus a matching capacity token is therefore a match.

## Outliers

These prefixes classify TLC, SCM, or the wrong product as QLC. The November conclusions still hold. `MTFDL` now also covers Micron 7600.

### `MTFDL` — Micron Gen5 interface, including 7600 TLC

The comment says every `MTFDL*` part is a 6600 ION QLC drive. Micron’s part charts use `L` as the PCIe Gen5 interface code on more than one NAND type. The 6600 discriminator is the `QHF` family code: NAND character `Q` and product family `HF`.

| Family | NAND in the vendor spec | Example that `MTFDL` marks QLC |
| --- | --- | --- |
| 9550 PRO / MAX | G8 TLC. Families `HA` / `HB`. 1 DWPD and 3 DWPD. | `MTFDLAL15T3THA` (9550 PRO) |
| 6550 ION | 3D TLC. Family `HL`. Rev. B, February 2026. | `MTFDLAL30T7THL` |
| 7600 PRO / MAX | G9 TLC. Families `HG` / `HS`. NAND character `T`. Rev. A, December 2025. | `MTFDLBQ3T8THG` (the figure in the 7600 specification) |
| 6600 ION | G9 QLC. Family `HF`. NAND character `Q`. Rev. A, September 2026. | `MTFDLAL30T7QHF` |

Sources: [9550 technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:8c1e2b9b-d81a-45f0-9a9f-8edcd6c23ec9/renditions/original/as/9550-nvme-ssd-tech-prod-spec.pdf) (Rev. A, February 2025), [6550 ION technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:823ddb16-1baa-4439-b06c-da66b36274d5/renditions/original/as/6550-ion-nvme-ssd-tech-prod-spec.pdf) (Rev. B, February 2026), [7600 technical product specification](https://www.micron.com/content/dam/micron/global/public/products/storage/ssds/data-center/7600/7600-ssd-tech-spec.pdf) (Rev. A, December 2025), [6600 ION technical product specification](https://www.micron.com/content/dam/micron/global/public/products/storage/ssds/data-center/6600/6600-ion-ssd-technical-product-specification.pdf) (Rev. A, September 2026).

The 7600 specification’s feature list stops at 15.36 TB PRO and 12.8 TB MAX. Micron’s [7600 product brief](https://www.micron.com/content/dam/micron/global/public/products/storage/ssds/data-center/7600/7600-nvme-ssd-product-brief.pdf) also prints a 30.72 TB PRO code (`30T7` / `HG`). A catalogued 1.92 TB PRO is `MTFDLAL1T9THG-1BP1JABYY`.

`_MODEL_FAMILY_ALIASES` maps every `MTFDL` model to the token `6600`. A 30.72 TB 9550 PRO (`MTFDLAL30T7THA`) or 6550 ION (`MTFDLAL30T7THL`) therefore scores 25 against an HCL row that contains both `6600` and `30.72`. The same rule applies to a 30.72 TB 7600 PRO if that brief’s code is what the BMC reports. The QLC flag and the 6600 alias are both wrong for those TLC parts.

### `MTFDKCC` and `MTFDKBN` — 6500 ION is TLC, and `MTFDKCC` is also 9400

The comment calls the 6500 ION a QLC drive. Micron’s 6500 ION product brief says “Micron 232-layer 3D TLC NAND” and decodes `CC` as U.3 and `BN` as E1.L. The same `CC` code is the 9400 PRO (`GH`) and 9400 MAX (`GJ`), also TLC. `MTFDKCC30T7TGH` is 9400 PRO. `MTFDKCC30T7TGR` is 6500 ION. The suffix distinguishes them.

Lenovo withdrew the ThinkSystem 6500 ION from marketing on 3 September 2026. The Lenovo guide still lists the supplier model as `MTFDKCC30T7TGR-1BK4DFCYY` and the NAND as 232-layer 3D TLC. Drives already in the field keep the TLC classification.

The alias table maps `MTFDKCC` and `MTFDKBN` to the token `6500`. A 30.72 TB 9400 PRO therefore scores against a 6500 HCL row when that row contains `6500` and `30.72`, and `detect_qlc_nvme` is also true.

Sources: [6500 ION product brief](https://assets.micron.com/adobe/assets/urn:aaid:aem:7ae292a2-7897-4328-90e1-1485146834c1/renditions/original/as/6500-ion-nvme-ssd-product-brief.pdf), [9400 technical product specification](https://assets.micron.com/adobe/assets/urn:aaid:aem:83accf2c-00af-4223-ab00-c40fb224ce6c/renditions/original/as/9400-nvme-ssd-tech-prod-spec.pdf) (Rev. B, April 2025), [Lenovo ThinkSystem 6500 ION product guide](https://lenovopress.lenovo.com/lp1843-thinksystem-6500-ion-read-intensive-nvme-ssd) (withdrawn 3 September 2026).

### `KCD8` — CD8-R and CD8P-V are TLC

The comment says `KCD8` is “CD8P-V (QLC)” and is broader than `KCD8P` so future CD8 variants are caught. Current Kioxia briefs say otherwise:

- CD8-R (`KCD81RUG`, `KCD8XRUG`, `KCD8DRUG`) is 112-layer BiCS FLASH TLC, 1 DWPD.
- CD8P-V (`KCD81PUG`, `KCD8XPUG`, `KCD8DPUG`) is BiCS FLASH generation 5 TLC, 3 DWPD.

`RI_SOURCES` treats `CD8-R` / `KCD8[1XD]RUG…` as reviewed TLC 1 DWPD evidence. `namespace_candidate_source()` never reaches that pattern, because `detect_qlc_nvme("KCD81RUG15T3")` is already true.

The alias pattern `KCD6|KCD8|KCD9` awards the tokens `CD6`, `CD8`, and `CD9` together. A CD8-R 15.36 TB model can therefore score against a CD6 HCL row that contains `CD6` and `15.36`.

Sources: [CD8-R product brief](https://americas.kioxia.com/content/dam/kioxia/shared/business/ssd/data-center-ssd/asset/productbrief/dSSD-CD8-R-U2-product-brief.pdf), [CD8P-V product brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/data-center-ssd/asset/productbrief/dSSD-CD8P-V-U2-product-brief.pdf).

### `WUS4CB` — Ultrastar DC SN640 TLC, not SN860 QLC

The comment says “WD Ultrastar DC SN860 (QLC NVMe)”. The SN640 data sheet lists `WUS4CB080D7P3E`, `WUS4CB016D7P3E`, `WUS4CB032D7P3E`, and `WUS4CB064D7P3E` as the 2 DW/D SKUs, with BiCS4 3D TLC NAND. The 0.8 DW/D siblings are `WUS4BB*`, which this prefix does not match. No SN860 model in that data sheet uses `WUS4CB`.

Source: [Ultrastar DC SN640 data sheet](https://documents.sandisk.com/content/dam/asset-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-nvme-series/data-sheet-ultrastar-dc-sn640.pdf).

### `KCF8` and `KFF8` — not the published FL6 parts, and FL6 is not QLC

The comment says these are FL6 EDSFF QLC. Kioxia’s FL6 brief lists `KFL61HUL`, `KFL6XHUL`, `KFL6DHUL`, and `KFL6FHUL`: 2.5-inch U.3, XL-FLASH 1-bit/cell SLC, 60 DWPD. `KFL6` is not in `QLC_NVME_PREFIXES`. This pass still found no Kioxia QLC model that starts with `KCF8` or `KFF8`.

Source: [FL6 product brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-FL6-product-brief.pdf).

### `CM5` — three characters, and CM5 is TLC

The comment says “Dell Express Flash CM5 NVMe (OEM-branded QLC)”. Kioxia’s CM5-R brief, now marked end of sales, says 64-layer BiCS FLASH TLC, 1 DWPD. Published part numbers start with `KCM5` (`KCM51RUG15T3` and the SIE, SED, and FIPS variants), so `startswith("CM5")` misses those strings. It matches a model field that literally begins with `CM5`.

Source: [CM5-R product brief (EOL)](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD_CM5_R_2_5inch_Product_brief_EOL.pdf).

### `SHGP` — Gold P31 client TLC, not PE8010

The comment says “SK Hynix PE8010 / PE8011 (QLC NVMe U.2)”. SK hynix’s PE8000 page describes PE8010 and PE8030 as V5 TLC, 1 DWPD and 3 DWPD. The published PE8010 part numbers are `HFS960GETFEI-D430A`, `HFS1T9GETFEI-D430A`, `HFS3T8GETFEI-D430A`, and `HFS7T6GETFEI-D430A`. None of them start with `SHGP`.

Model strings that do start with `SHGP` are the Gold P31 client SSD: `SHGP31-500GM-2`, `SHGP31-1000GM-2`, and `SHGP31-2000GM-2`. SK hynix’s launch note calls the Gold P31 a 128-layer consumer SSD. A teardown of `SHGP31-1000GM-2` identifies the package as 128-layer TLC (`H25T2TB88E`). `detect_qlc_nvme("SHGP31-1000GM-2")` is true.

Sources: [PE8000 series](https://product.skhynix.com/products/ssd/essd/pe8000.go), [Gold P31 launch note](https://news.skhynix.com/en/sk-hynix-to-expand-united-states-market-presence-with-the-launch-of-the-worlds-first-128-layer-nand-consumer-pcie-nvme-ssd/), [Gold P31 product page](https://ssd.skhynix.com/gold_p31/).

## Comment that still does not match a public model

`STJN` is commented as Seagate Nytro 5550H QLC, EDSFF E1.S. Seagate’s Nytro 5050 manual (202252400, Rev D, September 2024) lists 5550H as 3D eTLC, 3 DWPD, U.2/U.3, with model numbers `XP12800LE70005` and the rest of the `XP*` set. The internal characteristics table says “eTLC 3D NAND”. No `STJN` model appears there, and the manual does not describe an E1.S 5550H. The October 2024 data sheet repeats 3D eTLC and the same `XP*` models. This pass still found no public part that starts with `STJN`, so the prefix may be unused. The product named in the comment is eTLC either way.

Sources: [Nytro 5050 product manual](https://www.seagate.com/content/dam/seagate/assets/support/enterprise-storage/solid-state-drives/Nytro-5050-NVMe-SSD-Series/_shared/file/Seagat_Nytro_5050_NVMe_SSD-202252400D.pdf), [Nytro 5550/5350 data sheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/enterprise-rebranding/nytro-5550-5350-ssd/nytro-5550-5350-ssd-DS2099-4-2410US-en_US.pdf).

## Prefixes that were not false positives in this pass

- `RLC9` matches the Kioxia LC9 series. The 2026 briefs call it BiCS FLASH generation 8 QLC. U.2 SIE parts include `RLC9CZB122T` and `RLC9CZB30T7`. E3.S parts use `RLC9CZR` / `RLC9CDR`. The 245.76 TB E3.L part is `RLC9CZV245T`. All of those start with `RLC9`. Sources: [LC9 U.2 brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-LC9-Product-brief.pdf) (Rev. 1.1, 2026), [LC9 E3.L brief](https://www.kioxia.com/content/dam/kioxia/shared/business/ssd/enterprise-ssd/asset/productbrief/eSSD-LC9-E3.L-Product-brief.pdf).
- `SBFPF` is commented as Solidigm D5-P5430 only. P5430 is 192-layer QLC, and `SBFPF2BU` is the U.2 series. `SBFPF2BV` is D5-P5336, also 192-layer QLC, so the prefix is wider than the comment and still QLC for those two series. D7-P5520 and D7-P5620 TLC parts use `SSDPF*`, which is a different alias (`P5520` / `P5620`) and is not in the QLC list.
- `SSDPE2NV` matches Intel D5-P4326 (`SSDPE2NV153T8`, QLC) and D5-P4320 (`SSDPE2NV076T8`, QLC). The comment names only P4326. Both published series behind this prefix are QLC. The E1.L P4326 ordering code is `SSDPEWNV`, which this prefix does not match.
- `MZWMO` and `MZ3MO` match Samsung BM1743. Lenovo’s BM1743 guide lists `MZWMO15THCLF-00AW7`, `MZWMO30THCLF-00AW7`, `MZWMO61THCLF-00AW7`, and `MZWMOA2THCPA-00AW7` and calls the NAND QLC V-NAND. Samsung’s PM1743 U.2 datasheet uses `MZWLO*` and decodes the line-up character as “VNAND 3bit MLC”, Samsung’s name for TLC. The QLC prefixes do not match PM1743.

## Related alias outlier

`_MODEL_FAMILY_ALIASES` groups `MZWMO` and `MZ3MO` with `PM1743` and `BM1743` in one alias. PM1743 and BM1743 are different NAND generations. A BM1743 model such as `MZWMO15THCLF` can score against a PM1743 HCL row when the row contains `PM1743` and the 15.36 TB token. The QLC flag on `MZWMO` is the correct NAND call. The shared alias is not.

## Coverage gaps, separate from the false positives

- Samsung PM9C3 is still intentionally absent. The comment says `MZWL` is not a safe prefix because `MZWLJ` is PM9A1 TLC, and that PM9C3 waits on a unique confirmed prefix or the literal `QLC` token. No unique PM9C3 ordering prefix turned up in this pass. The comment’s “>4 TB capacity heuristic” is not what `detect_qlc_nvme()` does. A drive over 4 TB with no HCL match gets a separate “Large NVMe (>4TB)” badge, which does not set the QLC flag.
- Micron 6600 ION QLC is only reached today by the over-broad `MTFDL` prefix. A match on `QHF` would keep 6600 without taking 9550, 6550, or 7600 with it.
- Intel D5-P5316 QLC parts use `SSDPF2NV…`. The list has `SSDPE2NV` (P4320 / P4326) and does not have `SSDPF2NV`. Solidigm D5-P5336 `SBFPF2BV` is already covered by `SBFPF`.
- SK hynix PS1101 is the company’s first QLC enterprise SSD. SK hynix showed the PS1101 E3.S at Dell Technologies Forum on 25 August 2026 and described it as QLC. This pass did not find a published ordering code, so there is no prefix to add without guessing. A model string that is only `PS1101` does not contain the literal `QLC`.

## Suggested correction, not applied here

This review does not change vmware/vcf-readiness.

1. Drop `MTFDKCC`, `MTFDKBN`, `KCD8`, `WUS4CB`, `KCF8`, `KFF8`, `CM5`, and `SHGP` from `QLC_NVME_PREFIXES`.
2. Replace `MTFDL` with a 6600 ION marker such as `QHF`. Add regressions that `MTFDLAL15T3THA` (9550 PRO), `MTFDLAL30T7THL` (6550 ION), and `MTFDLBQ3T8THG` (7600 PRO) stay false and do not score as `6600`.
3. Add a regression that `KCD81RUG15T3` stays false and still resolves through the CD8-R entry in `RI_SOURCES`.
4. Split the `PM1743` / `BM1743` alias so an `MZWMO` model cannot score as PM1743. Split the `KCD6|KCD8|KCD9` alias so a CD8 model is not also a CD6 or CD9 candidate.
5. Leave `STJN` out until a vendor part list shows a model that starts with it. Leave `SBFPF`, and extend its comment to include D5-P5336 (`SBFPF2BV`). Extend the `SSDPE2NV` comment to include D5-P4320.
6. Do not add a PS1101 prefix until SK hynix publishes an ordering code.
