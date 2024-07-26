- In previous step, we build the `cliffy` index for the second dataset. Now we want to classify the reads.

- The command below will run `cliffy` and generate output listings that we can analyze to classify each read:
    - First, we will create a folder for the output
    - Second, we will run a `cliffy` to classify the reads provided in the example data. Notice how in this example, we have paired-end reads so we run `cliffy` twice. In the future, we will update the code to take in both.

```
mkdir example2_query
cliffy run --ref cliffy_tutorial/example2_index/output 
           --pattern cliffy_tutorial/example2_data/mate1_reads.fq 
           --output cliffy_tutorial/example2_query/mate1
           --minimizers
           --taxcomp 
           --num-col 7
           --ftab
cliffy run --ref cliffy_tutorial/example2_index/output 
           --pattern cliffy_tutorial/example2_data/mate2_reads.fq 
           --output cliffy_tutorial/example2_query/mate2
           --minimizers
           --taxcomp 
           --num-col 7
           --ftab
```

- This command generates `*.listings` file in the `cliffy_tutorial/example2_query/mate{1,2}` folder that will be later analyzed in next step.