# Week 2 Day 1: Shell Basics (Lab)

```bash
# Variables and export
server_name=alma1
export server_name
bash          # child shell inherits the value
exit

# PATH
chmod +x ~/tools/hello
export PATH="$PATH:$HOME/tools"
which hello

# Alias and persistence
cp ~/.bashrc ~/.bashrc.bak
echo "alias ll='ls -lah'" >> ~/.bashrc
echo 'export PATH="$PATH:$HOME/tools"' >> ~/.bashrc
source ~/.bashrc

# History and wildcards
history | grep hello
ls *.log
ls app?.log
ls app[12].log

# Quoting
echo "Hi $name"
echo 'Hi $name'

# Exit status
ls nofile; echo $?          # 2
mkdir test && echo OK
mkdir test || echo FAIL
```
