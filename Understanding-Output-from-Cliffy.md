- The output from `cliffy` is what we call a `listings` file. Essentially, listing the documents that certain substrings of the read occur in.

- Here is an example of an output:
    - These two lines correspond to a read called "read_0"
    - The square brackets signify positions in the read.
        -  `[33,149]` means from position 33 to 149 inclusive, as well as the positions being 0-based.
    - The curly braces represent the document ids for documents that contain that substring.
        - `[33,149] {1}` means that the substring from position 33 to 149 is only present in document 1.

```
>read_0
[33,149] {1} [20,32] {0,2} [0,19] {1}
```