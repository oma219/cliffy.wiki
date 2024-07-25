- Similarly to when building a `cliffy` index, the command to run for queries will change slightly depending on how you build the index.

---
### Running query for multi-class classification:

- If you built the full DAP for multi-class classification, this command below is what you should use:
    - `--ref`: output prefix used during index build time
    - `--pattern`: the path to the sequencing reads FASTA/Q that you want to classify
    - `--output`: the output prefix for the classification output from Cliffy
    - `--minimizers`: tells `cliffy` to digest reads into minimizers (assuming you did this at index build time as well)
    - `--ftab`: tells `cliffy` to use ftab index to speed up queries

```bash
cliffy run --ref /index/output 
           --pattern /query/reads.fa 
           --output /query/output
           --minimizers
           --ftab
```

---
### Running query for taxonomic classification:

- If you built the cliff-compressed DAP for taxonomic classification, this command below is what you want:
    - Most of the options are the same as above so look there, otherwise:
        - `--taxcomp`: tells `cliffy` that we want to classify using the cliff-compressed DAP
        - `--num-col`: tells `cliffy` the number of columns in the cliff-compressed DAP

```bash
cliffy run --ref /index/output 
           --pattern /query/reads.fa 
           --output /query/output
           --minimizers
           --ftab
           --taxcomp
           --num-col 7
```