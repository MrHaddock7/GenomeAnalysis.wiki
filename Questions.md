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

For paired runs, you will get two separate files with one for R1 and one for R2. Most programs will take both of these files and know that they are paired reads.

* **What is read preprocessing?**

Read preprocessing is when we prepare our reads for assembly. This mainly includes trimming of the adapters used during sequencing, for example trimming the Illumina adapters. 