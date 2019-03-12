Welcome to the qiime2-venture wiki!
#!/bin/bash
#SBATCH --ntasks=16             # 1 core(CPU)
#SBATCH --nodes=1                # Use 1 node
#SBATCH --job-name=qiime2_dada2pairedDenoise # sensible name for the job
#SBATCH --mem=8G                 # Default memory per CPU is 3GB.
#SBATCH --partition=smallmem # Use the verysmallmem-partition for jobs requiring                                       < 10 GB RAM.
#SBATCH --mail-user=stia@nmbu.no # Email me when job is done.
#SBATCH --mail-type=ALL

# If you would like to use more please adjust this.

export SCR_DIR=/mnt/SCRATCH/stia/
scp /net/fs-1/home01/stia/qiime2/fastq_temp/demux/manifest.qza $SCR_DIR

# If you want to load module
module purge
set -o errexit
module load R/3.5.0
module load qiime2/2018.11

cd $SCR_DIR
#scp -r $SCR_DIR/* $WORK_DIR      #remove the flag CR_DIR

## Below you can put your scripts
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs manifest_single_f.qza\
  --p-trim-left-f 21 \
  --p-trim-left-r 19 \
  --p-trunc-len-f 300 \
  --p-trunc-len-r 300 \
  --o-representative-sequences rep-seqs-paired-dada2.qza \
  --o-table table-paired-dada2.qza \
  --o-denoising-stats stats-dada2.qza > $SLURM_JOBID.out
# Copy results over + clean up
cd $SCR_DIR
scp -r $SCR_DIR/*dada2*.qza  /net/fs-1/home01/stia/qiime2/fastq_temp/feature_tables/ 
echo "End of program at `date`"
