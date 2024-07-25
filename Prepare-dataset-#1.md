- The first step for the tutorial is the extract the data from the zipped files in the `data/` of the repo.

- In order to do this, run this command using the script in the `analysis/` in the repo:
    - The result of this command is that it will extract the contents for dataset #1 into `cliffy_tutorial/` folder.
    - This command will also create a filelist for you, it should be found at `cliffy_tutorial/example1_docs/input_filelist.txt`

```bash
python3 analyze_doclisting.py extract --input-text ../data/example1_docs.tar.gz 
                                      --input-data ../data/example1_data.tar.gz 
                                      --output-dir cliffy_tutorial/
```

