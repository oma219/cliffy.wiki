- In the previous step, we ran the analysis script that summarizes the `*.listings` file from Cliffy. Now, we want to understand the format of the output files.

---
### Per-read classifications:

- Here is an example of a row of the file:
    - Each row corresponds to a single read, the fields are separated by `\t`:
        - `genus_1_read_1_mate1` is the read name
        - `Halorubrum;` is the top hit with weight of 149
        - `Candidatus Nitrosopumilus;` and `Methanobrevibacter;` are the second and third top hits

```
genus_1_read_1_mate1	Halorubrum;	149	Candidatus Nitrosopumilus;	82	Methanobrevibacter;	66
```

---
### Abundance profiles:

- Here is an example of a row of the output file:
    - Each row corresponds to a genus:
        - The first column corresponds to a genus that was found by `cliffy`
        - The second column corresponds to the number of reads found in that genus.

```
Archaea;Halobacterota;Halobacteria;Halobacterales;Haloferacaceae;Halorubrum;	456
```