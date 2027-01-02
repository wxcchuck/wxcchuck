---
layout: post
title: "Carbon Notes #2: [A1–A3] Product Stage"
date: 2027-01-02
categories: carbon-notes
permalink: /carbonnotes/2-product-stage/
---

[A1–A3] is the product stage, often called "cradle to gate". It covers the extraction, transport and manufacturing needed to produce every construction product, component and MEP item required for the asset.

<p align="center">
<img alt="Carbon Notes #2: product stage [A1–A3] emissions are material quantity multiplied by carbon factor, with data and contingency by RIBA stage" src="/assets/CarbonNotes2.jpg" width="1080px" />
</p>

#### 📏 Scope & Extent

- **[A1] Raw material supply**: extracting virgin materials (mining, harvesting and so on) and preparing them for transport to processing. Recycled, reclaimed or repurposed materials are not part of [A1].
- **[A2] Transport**: every movement of raw materials, part-processed materials and components up to the final point of manufacture, whether by road, rail, water or air. This includes collecting recycled, reclaimed or repurposed materials.
- **[A3] Manufacturing**: turning those materials into finished products, including assembly. It ends at the gate of the last factory.

Worth remembering:

- 📌 **Transport from the last factory to site** is [A4], even if the product goes via a storage facility.
- 📌 **Retained elements** (left in place in a retrofit or refurbishment) carry no [A1–A3] impact from their original manufacture. New materials used to repair or strengthen them do count.
- 📌 **Reclaimed products are not automatically zero carbon.** They arrive with no impact from their previous use, but any transport to a processor [A2], further processing [A3] and delivery to site [A4] still count. Preparation for reuse up to the "end-of-waste" point, such as cleaning mortar off bricks, belongs to the previous building's [C3].
- 📌 **Biogenic carbon**: carbon sequestered in timber and other bio-based products is excluded from upfront carbon and reported separately.

#### 📊 Data sources
The right source depends on how far the design has progressed.

| Stage of knowledge | Preferred data |
|---|---|
| Early design | Generic data, starting with the Built Environment Carbon Database (BECD). The ICE database, internal records and previous projects also help. |
| Material chosen, manufacturer not | A collective (industry-average) EPD for the region. Failing that, generic data and, as a last resort, a product-specific EPD as a proxy, which lowers data confidence. |
| Product specified and construction | Product-specific EPDs. |

For **MEP** without EPDs, create a generic datapoint using CIBSE TM65.

Whatever the source, state it in the report. For generic data, also state its geographical scope and whether it is consumption- or production-based.

#### 🔍 Reading an EPD
EPDs should be independently verified to ISO 14025, ideally by a third party, and preferably follow EN 15804 or ISO 21930 (EN 50693 may suit electrical equipment). Before using one, check:

- **Materials [A1]**: where are they sourced, and is there recycled or reclaimed content?
- **Transport [A2]**: which modes, over what distances, and with how many legs?
- **Manufacturing [A3]**: are the steps clearly defined, and does the product match what will be used?
- **Unit and date**: is the declared unit per kg, m², m³ or item, and is the EPD still valid?
- **Version**: EN 15804+A1 and +A2 report global warming potential differently. For timber especially, check whether the headline figure includes biogenic carbon.

If key information is missing, say in the report that there are concerns about the data. The assessor's role is to flag errors in an EPD, not to correct it.

#### 📝 Assessment methods
The calculation is **material quantity × carbon factor**. An illustrative example for 100 m³ of concrete:

- Mass: 100 m³ × 2,400 kg/m³ = 240,000 kg
- Carbon: 240,000 kg × 0.10 kgCO₂e/kg = **24,000 kgCO₂e (24 tCO₂e)**

*The density and carbon factor are round numbers for illustration only. No contingency or uncertainty factors are applied.*

At concept design (around RIBA Stage 2) there are two common routes:

1. Apply a benchmark rate per m² to the whole GIA.
2. Break the building into elements, estimate quantities and apply a rate to each.

The second takes longer but shows where the carbon is likely to sit: foundations, frame, floors, external walls and roof.

**Prefabricated and MMC products**: at concept design, a modular unit can be assessed as a whole. Later, it helps to break it into components, as they affect maintenance, replacement and end of life. Where a reliable EPD covers the whole unit, it may well be more accurate than disaggregating without good source data.

#### ⚖️ Allowing for uncertainty
The RICS standard adds an uncertainty factor made up of three parts. Which ones apply depends on the project phase:

| Project phase (RIBA stage) | Default contingency | Data and quantities uncertainty |
|---|---|---|
| Early design (0–2) | 15% | Not applied |
| Technical design and construction (3–5) | 6% | Added |
| Post-completion (6) | 0% | Added |

- **Contingency** covers design unknowns. It is required, and can be set element by element instead of using the default.
- **Carbon data uncertainty** reflects how representative the data is in geography, technology and age, among other things.
- **Quantities uncertainty** reflects how reliable the quantities are, from benchmark estimates to measured quantities.

The last two are based on the ten most impactful products and materials. The percentages are added together and applied to every module except [B6–B8].

#### ⚠️ Points to watch

- **Cost risk is not carbon contingency.** Don't carry a cost report's risk percentage into the carbon assessment.
- **Don't count allowances twice.** Generic data may already include contingency or uncertainty factors.
- **Check the age of the data.** Old assumptions, about transport for instance, may no longer hold.

#### 🏁 Conclusion
The ability to influence carbon is greatest when the data is at its weakest. So start early with generic data, improve it as products are specified, and record what every figure is based on. An assessor can't control the final number, only report it clearly.
