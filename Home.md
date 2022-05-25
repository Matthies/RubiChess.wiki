### How to build RubiChess on a fresh install of Ubuntu 20.04 Desktop:
```
sudo apt install git make g++ clang lld llvm
git clone https://github.com/Matthies/RubiChess.git
cd RubiChess/src
make profile-build COMP=clang
```

### Nodes test (Rubi Master 20220525 + gonodes branch)
4 threads from start position
```
Hash 64
Score of 1m vs 10m: 0 - 28 - 22  [0.220] 50
White Wins   :     17 (34.0 %)
Black Wins   :     11 (22.0 %)
Draws        :     22 (44.0 %)

Hash 128
Score of 5m vs 50m: 0 - 19 - 31  [0.310] 50
White Wins   :     15 (30.0 %)
Black Wins   :      4 ( 8.0 %)
Draws        :     31 (62.0 %)
```
