# Masar Mini-Lakehouse · Days 1–4

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

[Course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering)

Repeated deliveries and late trips can inflate trip and fare totals. The project preserves ingestion provenance in Bronze and uses a typed, validated business view in Silver. Spark performs the transformations, Delta retains table history and supports updates, and dbt models and tests the Silver result.

- Source revision: `e5d3d6977e9ae159b2df23e6d41625fd1029131f`.
- Day 1: 144 trip receipts, 72 unique trips, 6 drivers, 216 GPS events.
- Day 2: 150 trip receipts, 75 Silver trips, SAR 1,875.60 in fares, and dbt phase counts of 72, 72, 75, 75.
- The notebooks ran on local Linux with Python 3.12, Java 17, Spark 3.5.8 and Delta 3.3.3. The continuation ZIP contains the project state and Delta logs. To resume in Colab, restore the latest handoff in the next day's starter notebook with the previous day selected.
- The dataset is the synthetic `MASAR_SMALL_V1` fixture. The scope of this deliverable ends at Day 4. The [Day 1](day01/REFLECTION.md) and [Day 2](day02/REFLECTION.md) reflections explain the trip counts after each delivery.

Day 3 corrected one fare to SAR 23.00 and preserved 75 trips. [Lab 04](day03/LAB04_NOTES.md) · [Reflection](day03/REFLECTION.md)

Day 4 retained 217 distinct events and approved 75 trips after quarantining seven invalid rows. [Streaming](day04/LAB05_NOTES.md) · [Quality](day04/LAB06_NOTES.md) · [Governance](GOVERNANCE.md)
