# CubiLoom
64-bit Cubic WarpGrid, DeltaWeft, ChronoShuttle, distributed storage and replication

## Word layout

This repository has no code yet. When it stores or replicates 64-bit words, they use one of the [twelve default kernel layouts](https://github.com/BioChainAI/SHD-CCP/blob/main/SHD-CCP_Kernel_Ontology/00_Ontology_Core/default_layouts.md), which all follow one rule: the Form ID sits at bits 60–63 ([SHD-CCP decision D1](https://github.com/BioChainAI/SHD-CCP/tree/main/decisions/D1-form-id-position)), so shards can be routed on the first hex digit, and each stream declares its [Carrier Kind](https://github.com/BioChainAI/SHD-CCP/blob/main/SHD-CCP_Kernel_Ontology/00_Ontology_Core/carrier_kinds.json) (`EINSTEIN2_TILES` for new tiles).
