# Quickly: `conda`

```bash
conda install -c bioconda piawka
```

# Quickly but slower

Make the following programs available in the command line (install and add to `PATH`):

 - `gawk` v5.0.0 and above 
 - `tabix`

Then, get `piawka` by cloning the repo and add the scripts to `PATH`:

```bash
git clone https://github.com/novikovalab/piawka.git
export PATH="$( realpath ./piawka/scripts ):${PATH}"
```