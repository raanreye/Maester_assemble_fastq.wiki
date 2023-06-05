# This script:
1) Finds the R1 fastq files in the specified folder.
2) Filters for cell barcodes in the cell_barcodes. The cell_barcodes is a file that contains a list of cell barcodes that should be kept.
3) Fastq files are read in. For each read, the code matches the cell barcode to the cell_barcodes. If the cell barcode is in the cell_barcodes, the code increments a counter for the corresponding R2 file.
7) A final file.fastq.gz is created with sequences that matched and sequence name is updated to include CellID and UMI.
6) A report containg the number of reads that were filtered by cell_barcodes for each file is outputed.

### Input:

  folder = Folder containing fastq files

  sample_name= The names of the files (Ex. file1.fastq.gz file2.fastq.gz), use 'all' if you want to run all the fastqs in your folder.

  cell_barcodes = File (.tsv or .txt) containing cell barcodes

### Output:

 file.fastq.gz -> fastq with only sequences from R2 that matched the cell_barcodes. ...
  This final file.fastq.gz will have the barcode (Cell ID or Bead Barcode) ...
  and UMI from R1 and added to the the description (name) of the sequence. 

  file.stats.txt -> summarry of sequences removed based on cell_barcodes.



# MORE DETAILS:

The user can also change the following within the code if their sequences are different than the expected 10x or CURIO seq length.


### Length for CURIO
  BB1    linker   BB2   UMI  polyA

_______ ________ ______ ___ _______ final sequence

BB1_length = 8

linker_length = 18

BB2_length = 6

curio_umi_length = 9

polyA = 10

### Length for 10x genomics

   CB       UMI   

 _______ ________  final sequence

 CB_length = 16

 _10x_umi_length = 12


### Load file in 1E7 read increments

The script also separates the data into batches in order to handle larger fastq files.

  batch_size = 1e7
