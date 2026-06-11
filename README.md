# drug_analogue_searching

This repository contains Python notebooks for large-scale chemical filtering and analogue discovery using PubChem CID–SMILES data. The workflow processes tens of millions of compounds with RDKit, applying CNS-focused physicochemical filters including molecular weight, lipophilicity, polar surface area, hydrogen bonding, ring counts and molecular flexibility.

Additional SMARTS-based structural alerts remove reactive, toxic or undesirable chemotypes. Compounds passing all criteria are exported as compressed CID–SMILES files for downstream analogue searching and prioritisation.

The notebooks include both exploratory development code and production-scale batch processing workflows capable of screening approximately 116 million compounds in manageable chunks. Outputs are intended to generate a curated bank of CNS-relevant small molecules suitable for further computational drug discovery, similarity searching, target prediction and medicinal chemistry assessment.
