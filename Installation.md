# Requirements

To run `piawka` on a vcf file, any working `awk` distro is sufficient (we recommend `mawk` as the fastest). To use the helper script and run `piawka` in parallel, `tabix`, `parallel` and `piawka` itself should be in the `PATH` environment variable.

On Linux and macOS, get `mawk` using Google or your favorite package manager. On Windows, the easiest is to install [Windows subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install) (Win 10/11) or [Cygwin](https://www.cygwin.com/) and proceed as in Linux.

# Installation

Just clone the repo (or even simply download the `scripts` folder if you don't need 80Mb example VCF file) and you are good to go!

```bash
git clone https://github.com/novikovalab/piawka.git
cd piawka

# Test it!
./scripts/piawka
```

If you are unable to install `mawk` and/or you get errors like `/usr/bin/mawk: No such file or directory`, you need to replace the shebangs: 

```bash
# Check the location of mawk or awk, suppose we have mawk:
which mawk

# Suppose it is at /opt/homebrew/bin/mawk
# Then replace the first line of ./scripts/piawka with appropriate path manually or do
sed -i '1s:/usr/bin/mawk:/opt/homebrew/bin/mawk:' ./scripts/piawka ./scripts/*.awk
```

It might be useful to add `piawka` location to `PATH` environmental variable to run it from anywhere by either executing the following code or adding it to your `.bashrc` file:

```bash
echo 'export PATH="/path/to/piawka/scripts:$PATH"' >> ~/.bashrc
```