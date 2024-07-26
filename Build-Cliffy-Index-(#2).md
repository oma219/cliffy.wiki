- In the previous step, we prepared our data by unzipping it and building a filelist.
    - Based on the previous step: it should be at this location `cliffy_tutorial/example2_data/input_filelist.txt`

- Next, we want to use this filelist and build a `cliffy` index:
    - Remember, since we want to do taxonomic classification with many documents, we will build a cliff-compressed DAP.
    - First, create a folder for the index.
    - Second, run `cliffy` to build an index in that folder.

```
mkdir cliffy_tutorial/example1_index
cliffy build --filelist cliffy_tutorial/example2_data/input_filelist.txt 
             --output   cliffy_tutorial/example2_index/output 
             --revcomp 
             --minimizers
             --taxcomp 
             --num-col 7
             --two-pass cliffy_tutorial/example2_index/temp 
             --tmp-size 4GB
```