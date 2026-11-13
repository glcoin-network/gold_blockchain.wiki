# Install Python 3.7+
```
$ sudo apt-get install python3 python3-venv
or
$ sudo yum install -y python3
```


# Download gold-blockchain
```
git clone https://github.com/glcoin-network/gold_blockchain.git -b latest --recurse-submodules
```
# Change directory
```
cd gold_blockchain
```
# Install dependencies
```
sh install.sh
```
# Activate virtual environment
```
. ./activate
```
# Initialize
```
gold init
```
# Run gold all services
```
gold start all
```
# Run gold timelord
```
 gold start timelord
```
# Stop running services
```
   gold stop -d all
```
[More command links](https://glcoin.net/faq/75.html)