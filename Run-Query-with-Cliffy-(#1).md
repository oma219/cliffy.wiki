- In previous step, we build the `cliffy` index for the first dataset. Now we want to classify the reads.

- The command below will run `cliffy` and generate output listings that we can analyze to classify each read:
    - First, we will create a folder for the output
    - Second, we will run a `cliffy` to classify the reads provided in the example data.

```
mkdir example1_query
cliffy run --ref cliffy_tutorial/example1_index/output 
           --pattern cliffy_tutorial/example1_data/reads.fa 
           --output cliffy_tutorial/example1_query/output
           --minimizers
           --ftab
```

- This command generates `*.listings` file in the `cliffy_tutorial/example1_query/output` folder that will be later analyzed in next step.