Before you should install XCode and Homebrew, than

Open your terminal and update Brew using `brew doctor` command.

Install steem dependecies using this command.
```bash
brew install boost cmake git openssl autoconf automake qt5
```

Create a symling for openssl using this command `brew link --force openssl`

Install berkeley-db and google-preftools, libtool, python3
```bash
brew install google-perftools berkeley-db libtool python3 readline
```

Clone the repository git clone https://github.com/steemit/steem.git
Change directory to steem `cd steem`
Build steem
```bash
git submodule update --init --recursive
cmake -DCMAKE_BUILD_TYPE=Release -DLOW_MEMORY_NODE=ON .
make
```
Donwload blockchain
```bash
wget http://www.steemitup.eu/witness_node_data_dir.tar.gz
tar -zxvf witness_node_data_dir.tar.gz
rm witness_node_data_dir.tar.gz
mv witness_node_data_dir/ programs/steemd/
```

Now you can run steem with `./steemd` command. Don't forget add config.ini to witness_node_data_dir