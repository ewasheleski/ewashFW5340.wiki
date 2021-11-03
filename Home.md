Welcome to the ewashFW5340 wiki! Installing Class Environment!

Fist install miniconda
    
    cd ~ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh bash Miniconda3-latest-Linux-x86_64.sh
Run:
    
    source ~/.bashrc

Add channels
Run:

    conda config --add channels defaults
    conda config --add channels bioconda
    conda config --add channels conda-forge

Create the enviroment and install some packages (too many to install at once)

Run:
    
    conda create -n FW5340 -c bioconda -c conda-forge gdown fastqc freebayes java-jdk samtools bcftools --yes

Activate Enviroment:

Run:
     
    conda activate FW5340

Install Remaining Packages

Run:

    conda install -c bioconda flexbar bwa-mem2 

    conda install -c agbiome bbtools 

Remember to run conda activate FW5340 each time you log in.

