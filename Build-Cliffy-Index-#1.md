- In the previous step, we prepared our data by unzipping it and building a filelist.
    - Based on the previous step: it should be at this location `cliffy_tutorial/example1_docs/input_filelist.txt`

- Next, we want to use this filelist and build a `cliffy` index:
    - Remember, since we want to do multi-class classification, we will build a full DAP.
    - First, create a folder for the index.
    - Second, run `cliffy` to build an index in that folder.

```
mkdir cliffy_tutorial/example1_index
cliffy build --filelist cliffy_tutorial/example1_docs/input_filelist.txt 
             --output   cliffy_tutorial/example1_index/output 
             --revcomp 
             --minimizers
             --two-pass cliffy_tutorial/example1_index/temp 
             --tmp-size 4GB
```