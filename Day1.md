## Day 1
  - Setting up the environment
  - Gentle introduduction to Git
  - Workflows using BASH

```
graph TD
  A[Input files] --> B{Command line arguments}
  B -->|index| C(index)
  B -->|reads| D(reads)
  B -->|threads| E(threads)
  C --> F[Reference index]
  D --> G[Input reads]
  E -->|Default: 2| H[Number of threads]
  F -->|Required| I{Map reads with Bowtie2}
  G --> I
  I --> J{Sort with Samtools}
  J --> K{Clean up intermediate files}
  K --> L[Output BAM file]
```