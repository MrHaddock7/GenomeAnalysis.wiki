## Reads quality control

### Grade 4

* **What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?**

The FASTQ file is structured into four separate fields for each of the sequences. The first field starts with the '@' symbol followed by the name/identifier of the sequence. The second field is the raw sequence e.g 'ATAGC...'. The third field starts with the '+' symbol which is there as a seperator. The fourth and last field contains the quality values for each base in the sequence. The quality score is stored in ASCII format. Here is it represented from lowest to highest (lowest: !, highest: ~)

```
!"#$%&'()*+,-./0123456789:;<=>?
@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^
_`abcdefghijklmnopqrstuvwxyz{|}~
```

For paired runs, you will get two separate files with one for R1 and one for R2. Most programs will take both of these files and know that they are paired reads. Alternatively, we can have different naming conventions where we have the same header, but only change the number. For example:

@SEQ_ID 1:N:0:INDEX
and
@SEQ_ID 2:N:0:INDEX

* **What is read preprocessing?**

Read preprocessing is when we prepare our reads for assembly. This includes trimming of the adapters used during sequencing, for example trimming the Illumina adapters for the Illumina reads.

* **What parameters are of interest when looking into read quality?**

We run our quality checks with FastQC. The first thing we usually look at is the quality scores for the reads. They are represented with a barplot which shows the scores for the different positions. For a OK read, we want our scores above Q20. 

We also look at the Per base sequence content. If the plot is way to jumpy, we know something probably is wrong. 

Lastly, we want to look at the adapter content of the reads, especially after trimming to see if we got rid of the adapters.

### Grade 5

* ****