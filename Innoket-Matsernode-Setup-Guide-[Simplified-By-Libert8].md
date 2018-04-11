# Windows Wallet Side
* Go Receive tab and create receive addres with label "MN1"
* Send exactly 10000 IKT to this address. (This is important. It should be exactly 10000 IKT it shouldn't be
* more or less even)
* Wait for 15 confirmations.
* Go Tools> Debug console
* Write "masternode genkey", this is your masternode privkey so save it somewhere
* Go Tools> Debug console
* Write "masternode outputs", you will get something like this :
* {
*  "792b1c0375ef0be3c88bb9df1de39bfafca472dcdaff79010c85416bccd4d876b" : "1"
* }
* save this somewhere as well
* now go Tools > Open Masternode Configuration File
* Delete everything in it and write this
* MN1 vpsaddress:37658 yourmasternodeprivkey tx id
* as an example it should look like this :
* MN1 45.45.45.11:37658 jfdjgfdhgagdasshdshadasdsadsadsadsasadsahghgjhsdadfas
* 792b1c0375ef0be3c88bb9df1de39bfafca472dcaff79010c85416bccd4d876b 1
* save the file and restart your wallet

# VPS Side
### You need a vps with Ubuntu 16.04 x64 os, at least 1 GB ram and 25 gb hdd. You can use digital ocean
### which is my favorite.
### If you register using this referal link https://m.do.co/c/7c4b6d50a7f3 you will earn free 10 usd credit.
### You can use putty to connect your vps. https://www.putty.org/
### Just write your vps ip and click connect.

**STEP 1 : Create a Swap**
dd if=/dev/zero of=/mnt/myswap.swap bs=1M count=4000
mkswap /mnt/myswap.swap
chmod 0600 /mnt/myswap.swap
swapon /mnt/myswap.swap
**STEP 2: Install Dependencies**
sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get install \
build-essential libssl-dev libboost-all-dev \
libqrencode-dev pkg-config libminiupnpc-dev \
qt5-default qttools5-dev-tools libgmp3-dev \
git software-properties-common nano -y
sudo add-apt-repository ppa:bitcoin/bitcoin -y
sudo apt-get update -y
sudo apt-get install libdb4.8-dev libdb4.8++-dev autoconf -y
sudo apt-get install \
build-essential libtool autotools-dev \
pkg-config libssl-dev libboost-all-dev automake autogen \
libboost1.58-all-dev automake libtool -y
sudo apt-get install \
libzmq3-dev libminiupnpc-dev openssl \
libssl-dev libevent-dev libgmp-dev \
aptitude libdb4.8++-dev -y
**STEP 3: Install Daemon**
git clone https://github.com/innoket-dev/innoket-master/
cd innoket-master/
chmod +x autogen.sh
chmod +x share/genbuild.sh
chmod +x src/leveldb/build_detect_platform
./autogen.sh
./configure
make (This step will take around 15-30 minutes to complete)
**STEP 4: First run of the Daemon**
cd
./innoket-master/src/innoketd -daemon
You will see some errors
**STEP 5: Editing the innoket.conf file**
cd /root/.innoket
nano innoket.conf
Paste your RPC details now:
1. rpcuser=UserName
1. rpcpassword=Password
1. rpcallowip=127.0.0.1
1. listen=1
1. daemon=1
1. masternode=1
1. externalip=yourip:37658
1. masternodeaddr=yourip:37658
1. masternodeprivkey=yourkey
1. addnode=45.76.219.78:37658
1. addnode=45.76.204.117:37658
1. addnode=45.76.204.117:37658
1. addnode=47.97.209.242:37658
1. addnode=45.77.120.179:37658
1. addnode=47.74.176.218:37658

**STEP 6: Re-Run the Daemon**
cd ./innoket-master/src/innoketd -daemon

You should see "Server is starting"
Afterwards go to your windows wallet
Go Tools>Debug Console
Write "masternode start-alias MN1"

You should see:
{
 "alias" : "MN1",
 "result" : "successful"
}
It should be up and running now
You can check the status of your mn using from your vps:

./innoket-master/src/innoket-cli masternode status

You should see something like this
"vin" : "CTxIn(COutPoint(792b1c0375ef0be3c88bb9df1de39bfafca472dcaff79010c85416bccd4d876b,
1), scriptSig=)",
 "service" : "45.32.149.116:37658",
 "pubkey" : "iEBUhAh45dmuWAXrfCM1bX324ZXT15Cgkb",
 "status" : "Masternode successfully started"

**Done!!**

## Thanks Libert8