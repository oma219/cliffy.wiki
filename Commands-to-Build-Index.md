- As mentioned in a previous page, when building an index. You need to know where you want a `full DAP` or a `cliff-compressed DAP`. 
    - Essentially, if you want to do multi-class classification and you have a small number of classes, use a `full DAP`
    - For taxonomic classification, use a `cliff-compressed DAP`

---
### How to build a `cliffy` index for multi-class classication (Full DAP)?

- The first step to build a `cliffy` index is create a filelist which is just a text file including paths to all the sequences you want to index along with a label for what document/group that sequence is a part of.

    - The example below shows a scenario where we have 3 documents (`d=3`) where we have some E. coli, Salmonella, and Listeria genomes that we want to index. 
    - Each line starts with a file path to a sequence separated by white-space with a number that describes what group it is included in. 
    - Importantly, these numbers must increase monotonically starting at 1.

```
/path/to/ecoli_genome_1.fa   1
/path/to/ecoli_genome_2.fa   1
/path/to/salmonella_genome_1.fa   2
/path/to/listeria_genome_1.fa   2
/path/to/listeria_genome_2.fa   3
/path/to/listeria_genome_3.fa   3
```

- Now that we have a filelist. Let's go over the command to build a `cliffy` index for multi-class classification:
    - `--filelist`: tells `cliffy` where to find the filelist it needs to parse.
    - `--output`: the output path prefix for the index files that `cliffy` creates.
    - `--revcomp`: includes the reverse-complement for each sequence 
    - `--minimizers`: tells `cliffy` to use minimizer digestion for improved computational efficiency
    - `--two-pass`: gives `cliffy` an output prefix for two temporary files to be used in construction of the DAP
    - `--tmp-size`: the max allowed size for each temporary file

```bash
cliffy build --filelist input_filelist.txt 
             --output index/output 
             --revcomp 
             --minimizers
             --two-pass /index/temp 
             --tmp-size 4GB
```

- The result of this command will be a series of index files with the `index/output*` prefix.
    - This output prefix will be used in the `run` sub-command in order to find the index files.

---
### How to build a `cliffy` index for taxonomic classification (cliff-compressed DAP)?

- Again, we need to build a filelist text file with all the sequences we want to index. For taxonomic classification, the order of the genomes is important. For example, for the SILVA database, we provide the order we use in order to classify correctly.
    - See the section above for understanding the format of the filelist.

- Here is the command that is recommended for building a `cliffy` index for taxonomic classification:
    - Most of these options are the same as above, so look there for explanation but there are some additions:
        - `--taxcomp`: tells `cliffy` to build the cliff-compressed DAP instead of the full DAP
        - `--num-col`: tells `cliffy` how many columns there should be in the cliff-compressed DAP, this will be automated in the future but using 7-10 will work for most large datasets.
```bash
cliffy build --filelist input_filelist.txt 
             --output index/output 
             --revcomp 
             --minimizers
             --taxcomp 
             --num-col 7
             --two-pass /index/temp 
             --tmp-size 4GB
```
