## Shell Experience

* Setting up `zsh` with `oh-my-zsh` and `.zshrc`
* Setting up `vim` with `.vimrc`
* Setting up `tmux` with `.tmux.conf`

## File storage

* Setting up `$WORK`, `$SCRATCH`, `$HOME`, `$PSEUDO` folder.
* Setting up their links.

## Pseudopotentials

LDA and PBE pseudopotentials could be downloaded at [GBRV pseudopotentials](http://www.physics.rutgers.edu/gbrv/) hosted by Rutgers University.

For Quantum ESPRESSO, we could use
```sh
cd $PSEUDO

wget http://www.physics.rutgers.edu/gbrv/all_pbe_UPF_v1.5.tar.gz
wget http://www.physics.rutgers.edu/gbrv/all_lda_UPF_v1.5.tar.gz
wget http://www.physics.rutgers.edu/gbrv/all_pbesol_UPF_v1.5.tar.gz

tar xzvf $(find *.tar.gz)

rm *.tar.gz

cd -
```