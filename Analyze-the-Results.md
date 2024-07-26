- Now, that we have run `cliffy`. Let's analyze the `*.listings` file output by `cliffy` to give concrete classifications for each read.

- In order to analyze the output, use the `analyze_doclisting.py` script in the `analysis/` folder.
    - `--mate-1`: path to *.listings file generated from cliffy
    - `--mate-2`: for paired-end reads, you can use this as well.
    - `--doc-labels`: a text file mapping each document id to a string name. See the file for structure, just 1 name per line.
    - `--output-file`: path for output file, where each read will be classified.
```
python3 analyze_doclisting.py analyze --mate-1 cliffy_tutorial/example1_query/output.listings 
                                      --doc-labels cliffy_tutorial/example1_data/doc_labels.txt 
                                      --output-file cliffy_tutorial/example1_query/read_classifications.cliffy
```

---
### Format for output file: