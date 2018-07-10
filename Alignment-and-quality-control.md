## 1. Reference file

### GRCh37 reference sequence
`$ less /data/ref/human.g1k.v37.fa`

## 2. Reference index (faidx) file
`$ samtools faidx /data/ref/human.g1k.v37.fa`

`$ less /data/ref/human.g1k.v37.fa.fai`

> **Content:**
> * contig name
> * length of the contig
> * byte offset of first base
> * length of sequences in each line
> * number of bytes in each line

## 3. Raw sequence read (FASTQ) file
`/data/fastq/NA12878.fragment.1.fastq`

`/data/fastq/NA12878.fragment.2.fastq`

**Practice:**
1. Find 100-th read in 1st FASTQ file
2. Find 100-th read in 2nd FASTQ file
3. Compare their read IDs

## 4. Mapping with BWA-MEM
* Map paired end FASTQ files to a SAM file

`$ bwa mem [reference file] [FASTQ 1] [FASTQ 2] > [sam_filename]`

* Convert your SAM to binary/compressed BAM

`$ samtools view –S –h –b [sam_filename] > [bam_filename] `

* Sort SAM/BAM to coordinate-sorted format

`$ samtools sort [bam_filename] [sorted_prefix (without .bam)]`

## 5. BAM File 
* Index BAM file

`$ samtools index [sorted_bamfile]`

`samtools flagstat`

`samtools idxstats`

`samtools stats`


* Visualize your BAM file in text mode

`$ samtools tview [sorted_bam] [reference]`

* Download your BAM file to your local machine

> (Mac/Cygwin/linux) Use ‘scp’ to download the file

> If you’re using Windows/PuTTY, use WinSCP to download file from the server

* Open downloaded BAM file with IGV

