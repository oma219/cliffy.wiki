- In the previous step, we ran the analysis script that summarizes the `*.listings` file from Cliffy. Now, we want to understand the format of the output file.

- Here is an example of a row of the file:
    - Each row corresponds to a single read:
        - `read_0` is the read name
        - `Bacillus_anthracis` is the top hit with weight of 137.0
        - `Bacillus_cereus` and `Bacillus_thuringiensis` are the second and third top hits

```
read_0	Bacillus_anthracis	137.0	Bacillus_cereus	13.0	Bacillus_thuringiensis	13.0
```