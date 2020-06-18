### login server
In your terminal, do
```bash
ssh your_username@staton.newton.utk.edu
# Next put your password and hit enter (you won't see anything while you type, but be confident it is recording)
```

### Initiate conda
You only need to do it once. 
```bash
/staton/software/miniconda3/bin/conda init bash
```
After running the above command, you will see messages:
```txt
no change     /staton/software/miniconda3/condabin/conda
no change     /staton/software/miniconda3/bin/conda
no change     /staton/software/miniconda3/bin/conda-env
no change     /staton/software/miniconda3/bin/activate
no change     /staton/software/miniconda3/bin/deactivate
no change     /staton/software/miniconda3/etc/profile.d/conda.sh
no change     /staton/software/miniconda3/etc/fish/conf.d/conda.fish
no change     /staton/software/miniconda3/shell/condabin/Conda.psm1
no change     /staton/software/miniconda3/shell/condabin/conda-hook.ps1
no change     /staton/software/miniconda3/lib/python3.7/site-packages/xontrib/conda.xsh
no change     /staton/software/miniconda3/etc/profile.d/conda.csh
modified      /home/your_username/.bashrc

==> For changes to take effect, close and re-open your current shell. <==
```
It means you successfully add some scripts into your `.bashrc`. Now if you do
```bash
cat .bashrc
```
You will see this in your file:
```txt
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/staton/software/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/staton/software/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/staton/software/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/staton/software/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```
So from now on, everytime you log into the server, you will be in a conda environment.      

Next, you need to logout by typing `logout` in the terminal, and then login again to the server. Now you will see:
```txt
(base) [username@staton ~]$
```
It means you are now in a conda environment called 'base'. 

### Load qiime2 environment
The qiime2 has already been installed so you don't need to install it again. Go ahead activate the qiime2 conda environment by typing:
```bash
conda activate qiime2-2020.2
```
Now, you will see the `(base)` turn into `(qiime2-2020.2)`. It means the qiime2 environment is successfully activated! 

### Test your qiime2 is working
```bash
qiime --help
```
You will see qiime descriptions and helping page print out on the screen. If there is no error messages, your qiime2 is ready to use!

To exit from the qiime2 environment, do:
```bash
conda deactivate
```
Now you are back to `(base)`.        

**Notice!**      
Everytime you login to the server, you will be in the `(base)` environment, so you need to repeat the [Load qiime2 environment](https://github.com/statonlab/BiGG2020_CrackNAg/wiki/Access-conda-and-qiime2-on-server#load-qiime2-environment) after login.       

### Set tmp directory
When running qiime2, you get this error:
```txt
There was not enough space
  left on '/tmp' to extract the artifact 'bacteria_paired-end-demux.qza'. (Try
  setting $TMPDIR to a directory with more space, or increasing the size of
  '/tmp')
```
To fix it, we can set the `$TMPDIR` to another directory with more spaces, instead of using the default '/tmp'. Run this command: 
```bash
export TMPDIR="/staton/tmp"
echo $TMPDIR
```
Now, we get `/staton/tmp`, means qiime will use `/staton/tmp` as the tmp directory. We want to do this everytime after logging into the server. 