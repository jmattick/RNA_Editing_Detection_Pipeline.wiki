Create a txt file containing a list of ERR accession numbers.
Run get_WGS_data.py to download data
Parameters:

-a or --acc_list: path to file containing list of SRA accession numbers
-o or --output: path to output directory
Example:

nohup python3 get_SRA_data.py -a acc.txt -o output_path &