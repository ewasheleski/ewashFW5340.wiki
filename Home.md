Installing FW5340 Class Environment

First install miniconda
    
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



Install Remaining Packages (you may need to type y to confirm)

Run:

    conda install --name FW5340 -c bioconda flexbar bwa-mem2 

    conda install --name FW5340 -c agbiome bbtools 



Activate Enviroment:

Run:
     
    conda activate FW5340




Remember to run conda activate FW5340 each time you log in.

