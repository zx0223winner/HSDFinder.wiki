Welcome to the HSDFinder wiki!

[Readme document](https://github.com/zx0223winner/HSDFinder)

1. HSDFinder (http://hsdfinder.com)
HSDFinder - an integrated tool to predict highly similar duplicates (HSDs) in eukaryotic genomes.
HSDFinder aims to become a useful platform for the identification and analysis of HSDs in the eukaryotic genomes, which deepen our insights into the gene duplication mechanisms driving the genome adaptation.

2. INSTALLATION
Download the package and run
tar -xzvf HSDFinder_v1.0.tar.gz 

3. USAGE
HSDFinder.py -i <inputfile> -p <percentage identity> -l <length> -f <pfam file> -t <type> -o <output file>

See argument details by python/python3 HSDFinder.py -h
Options:
-i or --input_file	your fasta file
-p or --percentage_identity	identity percent e.g. For 90%, input 90.0
-l or --length	length e.g. 10
-f or --file	the file contain pfam
-t or --type	type e.g. Pfam
-o or --output_file	output file name

4. Run examples:

python3 HSDFinder.py -i '/.../.../##.BLAST.tabular' -p 90.0 -l 10 -f '/.../.../##.INTERPROSCAN.tsv' -t Pfam -o ##.species.

![HSDFinder workflow](https://github.com/zx0223winner/HSDFinder/blob/master/HSDFinder_workflow.png)
