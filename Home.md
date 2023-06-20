# Welcome to the btchd wiki!

## Summary

BitcoinHD1 is a peer-to-peer digital cryptocurrency using the Proof of Capacity consensus protocol, based on Bitcoin using Burst's proof of space and Chia's proof of space-time mechanism.

### Consensus Protocol Upgrade

BitcoinHD1 will switch the core algorithm of the consensus protocol from Burst to Chia at a set time (860,130 height), at the height the plot files of Chia will be used for mining and the original burst consensus protocol will only be used for verifying old blocks and its plot files will not be used to generate new blocks.

### Technical Details

| Items | Mainnet | Testnet
| --- | --- | --- |
| Height of fork | TBD | Height=200,000 |
| Node Version | 2.x | Same as Mainnet |
| Consensus Protocol | Changed to Chia | Same as Mainnet |
| Change of Pledge | * Increasing in pledge lock-up period. * Term affects the amount locked in. * Related to the total amount of currency issued. | Same as Mainnet |
| Total Currency | Increase to 63,000,000 | Same as Mainnet |
| The Interval of Each Block Output | 3 minutes | Same as Mainnet |

### Pledge

The original mining also required pledge in order to receive the full reward. The new version will add "pledge type", the amount that needs to be pledged is related to the total amount of already distributed BHD1.

#### Type of Pledge

Pledge is a locking of currency to the chain for a period of time and can only be withdrawn at the end of that period. We have categorised pledge by the time they are locked in, and the actual amount pledged varies depending on the time of lock. For example, let's say we pledge 100 BHD1 to the network and select "Type 2", the 100 BHD1 will be locked on the mainnet for two years, which effectively equates to the user pledge 50 BHD1 to the chain. Please refer to the table below for the types of pledge and the relevant amounts:

| Type | Lock-up (Mainnet) | Lock-up (Testnet) | % |
| --- | --- | --- | --- |
| Current | 1 week | 1 day | 8% |
| Type 1 | 1 year | 3 days | 20% |
| Type 2 | 2 years | 6 days | 50% |
| Type 3 | 3 years | 9 days | 100% |

#### Non-full Pledge

When a miner does not have enough amount of BHD1 deposit to the chain, they will only receive 15% of the block reward. The remaining 85% will be accumulated on the chain until the next fully pledged miner receives all the accumulated currency on the chain when the block is released. Please see the next chapters for information on how the pledge amount is calculated and the relevant orders.

### Currency Issuance

The total amount of currency will be changed to 63,000,000 BHD1. After the hard fork, the output of each block will be three times the original issue, and the Foundation will no longer receive rewards from new blocks, but will receive a one-time reward in the first forked block in the amount of total distributed amount multiplied by 2, which will be used for BitcoinHD1's development costs and community operations.

## Mining Guide

### Initialization space (Plot)

The initialisation space, commonly known as plotting files. Please refer to Chia‘s official website for information relating to the plotting. Please note that the Seed associated with the private key, generated using Chia's wallet, will need to be copied to the configuration file later on and used to digitally sign the blocks mined.

### Download Node Programs

#### Windows

If you are using Windows, please visit the official BHD1 website (https://bhd.one) to download the latest version of the BHD1 Node Wallet installation file and install it. Once the installation is complete, run the wallet application to start synchronising the block data. Note that if you are using the testnet, click on the "red" application icon to run the node wallet program with a graphical interface corresponding to the testnet. The program with the "green" icon is the node wallet for the main network, please do not run this program during the test phase.

You can also run the cli version of node wallet program by executing at the command line
`btchdd -testnet -server` to start the console node wallet. The parameter `-testnet` indicates that the node is started and connected to the testnet.

*Note: before you run the program under command-line, add the path for those binaries to Windows system settings.*

#### Linux

If you are using Linux, please download the corresponding installation package from the official website. Use the tar command to extract the files from the download package and copy all the files into the "/usr/local/bin" directory. The Linux compressed package contains both the console version and the GUI version of the node wallet, which runs in the same way as Windows.

#### macOS

The installation package for macOS is a .dmg file, double click on the file in macOS and drag the BitcoinHD1 icon inside to the Application folder to complete the installation. The rest is the same as for Windows/Linux, you need to find the node wallet with the green icon and run it, or use the console version of the node wallet.

### Installation - Windows

Double click to install the wallet program. Once the wallet program has been installed, you will find the BitcoinHD1 related folder and program icon in the start menu. Once you have opened the command line, you can type the relevant command such as btchd-miner to execute the operation.

#### Add A Search Path

Once installed, you will need to add the BitcoinHD1 daemon folder to your system's path search list as followed:

1. Copy the subdirectory "daemon" of the BitcoinHD1 installation directory in Resource Manager, usually `C:\Program Files\BitcoinHD1\daemon`.

2. Open: Start Menu - Settings - System - About - Advanced System Settings - Environment Variables.

3. In the window that opens there are two lists. In the first list at the top, find the item "path" and double click on it to open the path editor window.

4. Click on the "New" button, paste the copied directory into the list and click on OK to save.

5. Re-open your command line window and type "btchd-miner --help" to see that the command has been called correctly.

#### Configure Node RPC Services

By default, if you are using the GUI version of the wallet, it is not possible to connect directly to the mining application. If you need to use the GUI version of the wallet for mining, you will need to change configuration as followed:

1. Open your wallet. Note: If you are using the testnet, double click on the green icon.

2. Open: Settings - Options - Configuration file and click on "OK" in the pop-up box that appears.

3. Type "server=1" in the open text editor and save.

4. Close the wallet and restart, the miner will then be able to connect correctly.

### Installation - Linux

#### Download and Installation

First download the Linux version of the package locally using wget or curl, then unpack all the files in the package using "tar xf package path". Copy these commands to the "/usr/local/bin" directory. Note: If you are not the root user, then you will need to use the "sudo" command to perform the copy as follows:

```bash
sudo cp btchd/* /usr/local/bin/
```

At this point, typing `btchd-miner --help` will show you basic instructions on how to use the mining program. The Linux version of the wallet node program can be configured via command line parameters and no additional configuration file changes are required. However, the configuration procedures for mining are required and subsequent chapters, where not specified, indicate that these configurations and operations are the same for each operating system.

#### Configure chiavdf to Run Proof-of-Time

**What is Proof of Time?**

The BHD1 upgrade uses not only chia's PoC, but also PoT. The network will be better secured with both space/time proofs. Each time a miner generates a new block, it will be required to include one or more results of PoT. This result can be obtained by running the proof-of-time calculator.

**Do I need to run the proof of time calculator?**

Proof of time calculator is an optional component, but if it runs locally, the fastest result the miner will obtain, which is better for the current block out operation. If it is not running, then the required proof result will be requested remotely from timelord that are running time proofs, which may result in delayed or unavailable blocks due to other reasons such as network latency.

Proof of time calculator operating conditions

* The operating system needs to be Linux or macOS, if you use Windows you can only run Timelord in WSL or Docker, there is a performance loss of about 10%.

* A good cpu is required in the machine. If the main frequency performs poorly, the results will be too slow and meaningless.

**Test your computer's vdf calculation speed**

If you compile your own chiavdf, then you can find an executable file named `vdf_bench` in the chiavdf/src directory, run the file to get the current calculation speed of the computer vdf. Use the command "vdf_bench square_asm 250000", and the command will let vdf_bench to perform a specified number of calculations to get the amount of vdf calculations and shows the result. For example, I get around 150k ips per second on a macbookpro A1707, 130k ips per second on a nearly 10 year old PC, and 200k ips per second on a computer with an i5 10600kf installed.

**Download the proof of time calculator**

BHD1 directly extends chia's proof of time operator, you can download the source code and compile it locally on Linux, or download the compiled version for you from the BHD1 website.
The github address for the source code is: [https://github.com/chia-network/chiavdf](https://github.com/chia-network/chiavdf)

The project will be compiled to generate a file called "vdf_client", and the file is the proof-of-time operator, which is an executable program. The full path to the file needs to be specified when the node is subsequently started.

#### Miner Using Timelord

Timelord is a bridge program that executes the vdf_client and obtains the calculation results and returns them to miner, using miner directly to connect with Timelord has the following advantages:

* It is compiled and packaged as a Docker container (Windows), so that it can be run directly under Windows and miners using Windows can obtain vdf calculations through it.

* The BHD1 community will also launch a public timelord service for those who do not run timelord to get vdf proof results.

#### Launch Timelord

Timelord can be compiled and run under Linux. If you are using Windows, please refer to the chapter "Running with Docker Locally".

Please go to https://bhd.one to download the compiled Linux package and extract the files to a runnable directory, usually "/usr/local/bin". There are three executable files, namely: timelord, vdf_client, vdf_bench, where timelord is the main executable file, used to execute timelord service, vdf_client is called by timelord to get vdf answers, vdf_bench is used to test the speed of the current computer to get vdf answers.

The workflow of timelord is as follows: first, timelord connects to the RPC service of the node wallet via a socket, and queries the node wallet for the challenge of the latest block in the network. At the same time, the miner can connect to the timelord and request a calculation from the timelord. Timelord will check the challenge in the miner's request and start the computation if it is consistent with the current challenge in the network and the associated computation has not started. Multiple miners request different values of iters, so when the answer to an iter is calculated, it is returned directly to the corresponding miner via the socket. If the latest block in the node's wallet has changed, the current calculation needs to be stopped and the next calculated service needs to be started.

Use "--help" to get help information for the timelord command, which is divided into: node wallet connection parameters, miner service parameters and vdf_client related parameters.

```bash
Timelord, run vdf and returns proofs
Usage:
    Timelord [OPTION...]
    --help    Show help document
    --logfile arg    Store logs into file (default: ./timelord.log)
    -v, --verbose    Show more logs
    --addr arg    Listening to address (default: 127.0.0.1)
    --port arg    Listening on this port (default: 19191)
    --vdf_client-path arg  The full path to `vdf_client` (default: $HOME/chiavdf/src/vdf_client)
    --vdf_client-addr arg vdf_client will listen to this address (default: 127.0.0.1)
    --vdf_client-port arg vdf_client will listen to this port (default:29292)
    --rpc arg    The endpoint of btchd core (default: http://127.0.0.1:18732)
    --use-cookie Use file `.cookie` to login RPC service
    --cookie arg    Full path to the `.cookie` file generated by btchd core  default:$HOME/.btchd/testnet3/.cookie)
    --rpc-user arg    The username to identify RPC connection
    --rpc-password arg    The password to verify RPC connection
```

The first parameter to care about is the parameter "--vdf_client-path", which specifies the full path where your vdf_client is located. Secondly, you need to specify the address of the RPC connection to the node wallet, by specifying the destination of the connection with the parameter "--rpc". Note that if your node program does not have a username and password, then you need to specify where the ".cookie" is located, otherwise please specify the username and password via "--rpc-user" and "--rpc-password".

How Miner connects to Timelord

The Miner has three parameters to specify the timelord service to which it needs to connect, namely: "--timelord", "--timelord-host", "--timelord-port"
The first parameter means that you need to connect with timelord to get the vdf answer, the next two parameters specify the timelord connection address and port respectively.

#### Run locally with Docker

First download and install Docker, relevant information can be found at [https://docker.io](https://docker.io). Once you have installed Docker, you can type docker in the command line to execute the relevant commands. At this point, you can execute the command: `docker pull bhdone/timelord` to download the compiled docker package locally. For convenience, the image package contains timelord, vdf_client and vdf_bench.
First, the node wallet needs to be configured so that its RPC service requires a username and password to log in. Add the parameters: "-rpcuser=hello", and "-rpcpassword=world", which will set the login username and password for the RPC service.

Then, start the timelord in the Docker image by typing the following command in a command line, noting that the parameters relating to the username and password should be changed to the values you set earlier. The following command opens port 19191 locally for the local miner program to connect to. If you need to listen to 0.0.0.0, please change the corresponding parameter. Instructions for using the Docker parameters can be found at (https://docker.io)[https://docker.io]

```bash
$ docker run --add-host host.docker.internal:host-gateway -p 127.0.0.1:19191:19191 -it bhdone/timelord /timelord --rpc=http://host.docker.internal:18732 --rpc-user=hello --rpc-password=world --vdf_client-path=/vdf_client --bind=0.0.0.0 --port=19191
```

Note: The timelord started in the above command will listen to 127.0.0.1:19191. If your miner program needs to connect to this timelord on another machine, you need to change the "127.0.0.1" in the first line of the above command to "0.0.0.0".

**Connect to the Docker version of Timelord**

As per the above command, Timelord is already listening on port 19191. Then you can connect to Timelord using Miner with the command:
```bash
$ miner --timelord --timelord-host=127.0.0.1 --timeload-port=19191
```

**Connect to the public Timelord**

To connect to a public timelord, add the endpoint of the public timelord directly to the miner's parameters. The default timelord server with hostname: timelord.bhd.one and port: 19191, you can use the following command to connect to it:
```bash
$ btchd-miner mining --timelord --timelord-host=timelord.bhd.one --timelord-port=19191
```

**Test speed**

Running vdf_bench via the Docker command also allows you to test speed.

```bash
$ docker run -it timelord /vdf_bench square_asm 250000
```

The speed test command will also show the number of vdf calculations per second that are currently running on the computer when it is completed.
However, it is worth noting that there is a speed loss (around 10%) for the same computer using Docker to run vdf calculations. Running vdf_client on Linux or macOS is a better option.

#### An Example of A Complete Node Launch
```bash
$ btchdd -server -timelord -timelord-vdf_client=/home/matthew/chiavdf/src/vdf_client’
```

#### Writing Mining Configuration Files

Before you can start mining, you need to write a simple configuration file that specifies some basic information about the mining operation.

#### Initializing the Configuration File

We use btchd-miner for mining-related tasks, and initialising an empty configuration file is one of its functions. You can also initialise the file without using it, by copying the written configuration file directly into the directory where you normally start mining. We will need to specify the location of this file when we start the mining program later. Use the following command to initialise an empty configuration file:

```bash
$ btchd-miner generate-config
```

This file can be edited using any editor, and for information on how to modify this file, please see the next section.

#### Fill In the Configuration

The format of the configuration file is Json text, named "config.json" by default, below is an example, your configuration file will look similar to the one below.
```json
{
    "testnet": false,
    "noproxy": true,
    "reward": "38CLnjuj31ifZMXZV8UhbyCo3fNP46Lszy",
    "seed": "bird convince trend skin lumber escape crater describe ...",
    "plotPath": [
        "/home/matthew/data/plotfiles1",
        "/home/matthew/data/plotfiles2"
    ],
    "rpc": {
        "host": "http://127.0.0.1:8732",
    },
    "timelords": [
        "timelord.bhd.one:19191"
    ]
}
```

"testnet"

When the value is true, the test network is used, otherwise the official network is used.

"noproxy"

When the value is true, no web proxy will be used to connect to the wallet. If no special proxy is required, please leave this option at true.

"reward"

This is your address for receiving mining rewards in the BHD1 network. Note that before you can use this address, you need to ensure that you have bound it to the Farmer public key associated with your Chia's plotting file. To find out how to do this, please refer to the section "Binding FarmerId".

"seed"

When you initialise your hard disk space, Chia will ask you for a private key, which consists of a string called "Seed", which is a combination of words. This private key is used to sign the block when we generate the BHD1 block and to verify your identity. The private key is only used for signing and is only stored locally and will not be uploaded to the BHD1 chain or network.

"plotPath"

You need to specify your plot file directory, this registration is an array and you can register multiple plot file directories at the same time.

"rpc"

For the RPC connection to the local wallet, if you are using a login user name and password, you can add the "user" and "password" options here. By default the ".cookie" file is used to authenticate the connection to the wallet, so here you only need to register the "host". The "user" and "password" options do not need to be specified if you are using the cookie login method.

### Introduction of Basic Parameters

#### Node Wallet "btchdd"

Parameters

* The "-testnet" parameter starts the node program of the testnet, without it the node program of the official network is started.

* The "-server" parameter starts the RPC server that will receive connections and commands from other clients, including miners.

* The "-rpcport" parameter specifies the port number on which the RPC will run. The default port numbers are 18732 (testnet3), 8732 (mainnet). You can specify that number here if you need to.

* The "-rpcuser" parameter, which specifies the name to log in to the RPC service.

* The "-rpcpassword" parameter specifies the password to log in to the RPC service.

* "The "-rpcbind" parameter specifies the address and port number of the RPC service to listen on, and the default value is "127.0.0.1:18732" (testnet3). If you need to connect to this RPC service remotely, you need to use this parameter to set the binding address to "0.0.0.0:18732". If not, you don't need to set this parameter.

* The "-rpcallowip" parameter is used to specify the address segment to which access is allowed. For example, "172.16.0.0/24" means that all host addresses satisfying "172.16.0.*" are allowed to connect to this RPC service. Note that this parameter can be used repeatedly to specify different address segments.

**What is ".cookie"?**

BitcoinHD1 continues to use Bitcoin's RPC service code, so the parameters associated with the RPC service are largely the same as those of Bitcoin. If you are only using one computer for mining, then you can use all the default parameters and simply add "server=1" to btchd.conf. BitcoinHD1's node wallets automatically generate a pair of user names and passwords at startup and store them in a ".cookie" file for local programs (e.g. btchd-cli or btchd-miner) to read when logging in and connect using their assigned username and password. So, when you ask the node wallet to use a non-default directory to store your data, you need to use "--cookie" to specify the path to the file when using "btchd-miner". When using "btchd-cli" you need to use "--rpccookiefile" to specify the path to the file, otherwise both clients will not know what to use for authentication when connecting to the RPC service, and the RPC service will reject the client's connection.

**Customised networks**

When you need more elaborate network settings to cope with the more complex network conditions, you may need to bind listening addresses and set user names and passwords for other client applications that may connect to the RPC service via remote connections. Refer to the parameter descriptions above for details. It is worth noting that after you have used "-rpcbind" to bind the listening address in an attempt to get the node wallet to accept remote connections, be sure to use the "-rpcallowip" parameter to specify the range of IP addresses allowed to log in, otherwise the RPC service will reject all connections. Also, you will need to specify the login user name and password when the node wallet is started, otherwise the remote host will not be able to connect.

**Timelord-related**

Note: The parameters associated with timelord can only be run under Linux, and you need to compile the chiavdf project. The "timelord" related parameter is used to calculate and obtain the proof of time locally. For information on PoT, see the VDF-related section of the new version of BHD1 white paper. In addition, as there is no Windows version of the VDF calculation yet, a Linux system is required to run VDF. Because each time a block is released a proof of time is required in relation to the current PoS, running the VDF locally ensures that you receive the correct proof answer the first time. If the proof of time is not run locally, then the proof request needs to be sent over the network to a node that can calculate the proof and will send it back locally after the node has obtained the answer. We encourage nodes to run proofs of time locally, which is beneficial to the miners themselves and to the network as a whole.

#### Mining Program  "btchd-miner"

The parameters of the mining program consist of two parts: the "main command" and the "command parameters". The "main command" specifies the type of work to be done and the "command parameters" completes the parameters for the current operation.

List of commands

The parameter "--help" will display the help file when executing the mining program. Below are some important commands:

* "mining": start mining

* "bind": binding FarmerId;

* "deposit": pledge amounts

* "withdraw": Withdrawal of previously pledged amount

* "retarget": redirect the binding to another account

#### Wallet password

If your wallet has a password, you will need to unlock it before you can use the miner tool, otherwise the miner tool will make an error when signing the transaction records using the wallet. This can be done using the "btchd-cli" command, see the example below:

```bash
$ btchd-cli walletpassphrase ＂wallet password＂ 100000000
```

Please change the "wallet password" to your wallet password. The number at the end is the number of seconds the unlocked status remains, setting a longer value will keep your wallet available for a period of time.

### Binding Farmerld

Binding the FarmerId to the miner's address will allow the miner to use that address for mining, and the signature associated with that FarmerId will need to be verified in each block to maintain network security and prevent the block from being forged. Each binding requires an additional 0.1 BHD1 in addition to the processing fee, and this amount is pledged to the chain and returned to the bound account in the same way when it is unbound.

#### Binding Commands

your BHD1 receiving reward address to FarmerId, as you will need to do a signature, so you will need to write the correct configuration file and fill it with your correct "Seed" and BHD1 reward address, then use the command below to do the binding.

```bash
$ btchd-miner bind
```

* "bind"  is the main command

#### Query Binding

When the bind is complete, you can query the bind record with "bind --check".

```bash
$ btchd-miner bind --check

--> txid: b6037724221c1a21b183596f25cfcf46da90ce87c67f4fb93d74dce5dd977463 height: 200003
address:  38CLnjuj31ifZMXZV8UhbyCo3fNP46Lszy
farmer: a7ecb9581e69e4ce968e5465764f29f519901d9bc892da89e3048b87ba820c8b04e17d726bfbb236e3f0e33f8a83851e valid: yes
active: yes
```

The information retrieved about the bound transaction includes: the transaction hash "txid", the height "height", the address of the bound block "address" and the chia "farmer" public key. "It also includes the validity flag "valid" and whether it is active.

#### Unbind

Unbinding allows you to unbind the records bound to the chain and retrieve the 0.1 BHD1 needed to bind to the original account. To unbind, use the command "btchd-cli unbindplotter transaction hash". To use the address and FarmerId for mining, you will need to perform the binding operation again.

### Pledge BHD1

pledge BHD1 to the network for the full reward of the block, you can choose not to pledge. However, when you have none or insufficient pledge, you will not receive the full amount of the block reward. As defined in the white paper, if no or insufficient pledge is made, miners will only receive 15% of the block reward and the remaining 85% will be accumulated on the chain until the next miner who pledges the full amount of the block receives the accumulated amount as a sum.

#### Pledge Amount

What amount of cryptocurrency does a miner need to pledge in order to receive the full block reward? From the calculations in the white paper, it can be seen that the number of pledge is related to their arithmetic power by the following formula:

Pledge_amount = Miner(netspace) / Total(netspace) * Total_distributed_amount

A simple explanation is that the amount of currency the miner needs to pledge BHD1 is the percentage of arithmetic power multiplied by the amount of currency issued up to the current height TotalBHD. In the official BitcoinHD1 code, a simple way is used to obtain the miner's arithmetic share, that is: of the most recent 2016 blocks, the number of blocks generated by the miner, then the miner's share of power is reduced to the number of blocks divided by 2016. For example, out of the last 2016 blocks, 100 blocks were generated by Alice, so Alice’s share of power is 100. After calculating the share of arithmetic power, this value is multiplied by the total amount of currency issued to give the total amount of currency pledged by Alice.

#### Check the Pledge Amount

BitcoinHD1 has provided a pledge amount lookup command in the mining program. Make sure your mining program is configured first, then use the following command to look up the pledge amount.

```bash
$ btchd-miner mining-req
2023-03-13 16:43:13.455 INFO [19327] [main@570] network: testnet
2023-03-13 16:43:13.455 INFO [19327] [tools::CreateRPCClient@50] Creating RPC client by using cookie file: mined:    10/2016 BLK
supplied:    15,229,485 BHD1
burned:    670 BHD1
accumulate:    275,476 BHD1
require:    75,534 BHD1
```

As the above example, the current miner has generated a total 10 of the last 2016 blocks, so the % of blocks is 10/2016. The current total amount of currency issued is 15, 229, 485 BHD1, 670 BHD1 have been destroyed, and the actual total amount in circulation is 15, 228, 815 BHD1, so the total amount of currency to be pledged is 75, 534 BHD1 based on the current percentage of computing power. In addition, "accumulate" refers to the amount accumulated on the chain as a result of previous miners not pledging the full amount, totalling 275,476 BHD1. These will be claimed in a sum by the next fully pledged miner who generated the block.

#### Pledge Commands

The following command pledges a specified amount of BHD1 to the chain.

```bash
$ btchd-miner deposit --amount  --term noterm
```

* "deposit" is the main commander;
* The "--amount" parameter, which specifies the total amount of currency to be pledged;
* The "--term" parameter, which specifies the duration of the lock, where "noterm" is a term, "term1", "term2", "term3 " are different types of locking periods.

After a successful pledge, "btchd-miner" will display the hash which is the "transaction hash" and should be saved for future use if you need to withdraw the pledge or rebind the pledge address.

#### Transfer of Pledge

The BHD1 pledged on the chain will not be withdrawn in full within the agreed period, but can be transferred to another miner's address.

```bash
$ btchd-miner retarget --txid  --address
```

* "retarget" is the main commander;
* The "--txid" parameter, which specifies the hash of the pledge transaction to be rebinded
* The "--address" parameter, used to specify the new address to be bound

In order to prevent frequent re-binding of a pledge within a short period of time, there is a time interval between binding operations. The number of blocks between that binding and the pledge or last binding must not be less than a set value. On the testnet3, this value is 10, and on the mainnet it is around 7 weeks. A pledge that has already been rebinded can be rebinded again, with the same command format as described above, and needs to be specified the hash of the last rebinding. Furthermore, only the owner of the pledge can do the transfer.

#### Querying Pledge

You can check the pledges associated with the current account by using the command "deposit --check". With this command you can find out the relevant txid and use it for the pledge command. The content displayed on the command line is the text of a json. As shown in the example below, you can see the transaction hash, amount, block height and type of pledge.

```bash
$ btchd-miner deposit --check --valid

200381 [ point ] 0b2292e644a34b0793dd5ad1ef34ea2f7fc9fa3e19823b5d810bc8c8d46e7373 --> 38CLnjuj31ifZMXZV8UhbyCo3fNP46Lszy    12,345 BHD1 [ term1 ] 2,469 BHD1 (actual)    111 BHD1 (withdraw)
--     [ point ] e2e2aa173b5502b63d1c886468b5dd2d96c4018a21b7db7ea26f7169f635320e --> 38CLnjuj31ifZMXZV8UhbyCo3fNP46Lszy    32,323 BHD1 [ term3 ] 2,585 BHD1 (actual)    32,323 BHD1 (withdraw)
```

These are the results of a search on a test machine regarding pledges, with two pledge records in total. The first record is packed onto the chain with a block height of 200381 and is already active. The second record is no longer valid because it has been removed. Below are descriptions of each section:

* Block height, in which block is the pledge transaction packaged. If the block height is shown as --- then the transaction is not packed into the block, or it has expired. Note: Pledge transactions need to be packaged into blocks in order to be valid.

* The type of pledge, point indicates a pledge that has not been transferred; retarget indicates that the pledge has been transferred one or more times.

* The transaction hash, the hash value of this transaction, and is unique across the network. The hash can be copied for pledge transfers.

* The miner's address, which is entitled to the generated block address of the pledge. Note that this address may be a different address from that of the pledgee and may be specified at the time of the pledge.

* The amount and type of pledge, the total amount of this pledge and the type of lock of the pledge are: noterm - none,term1 - lock type 1,term2 - lock type 2,term3 - lock type 3. The duration of the specific type of lock can be found in the white paper or in the relevant documentation. The duration of the official network and the testnet are different.

* actual - Depending on the type of lock, the actual amount of the pledge on the current network.

* withdraw - If the pledge is withdrawn now, the actual amount of BHD1 obtained, the rest will be destroyed on the chain.

#### Withdrawl

Once the pledged amount has reached its lock-up period, the miner can withdraw using the command below.

```bash
$ btchd-miner withdraw --txid
```

* "withdraw" is the main command

* "The "--txid" parameter specifies the "transaction hash", which will be displayed after the previous successful use of the "deposit" command.

#### Early Withdrawl

Early withdrawal of the pledge is permitted, but a certain amount of BHD1 will be destroyed in accordance with the insufficient pledge. Destroyed BHDs will be taken out of circulation, reducing the total amount of BHDs issued and affecting the amount of pledged currency required by miners. For example: suppose you pledge a sum of 1000 BHD1 for a period of 3 years, but at the end of the pledge period of just one year, then only 333 BHD1 will be taken out and the remaining 667 BHD1 will be destroyed directly on the chain.

### Mining

#### Node Wallet

The node wallet program is the core of the entire BitcoinHD1, and is named "btchdd". When started, it automatically accesses the P2P network and then downloads the block data from the P2P network according to the consensus protocol and checks the downloaded block data to make sure the block meets the terms agreed in the consensus protocol. At the same time, the node wallet manages the private key of the BitcoinHD1 account and can use it to sign the resulting transactions. The node wallet needs to be active for mining to work, so to start the node wallet, use the following command:

```bash
$ btchdd -testnet -server
```

* The "-testnet" parameter is used to start the node program for the testnetwork, or to start the node program for the mainnet if this parameter is not present.

* The "-server" parameter, which opens an RPC server for later communication with the miner.

#### Restore Wallet

If you start the program for the first time, it will automatically create a new wallet account in the data directory and save it to the wallet file "wallet.dat". You can find this wallet file in the relevant directory and make a backup of it. If you need to import a previous wallet, overwrite your original "wallet.dat" with the same name in the data directory while the wallet node is out. Launch the wallet again and you will find that the node wallet shows your original wallet information.

#### Query the Main Address

To perform a bind operation using the current wallet's primary address, you can use the following command. When the command is successfully executed, a string will be displayed on the command line, which is the current wallet's primary address.

```bash
$ btchd-cli -testnet getprimaryaddress
```

#### Start Mining

When everything is ready, including the nodes having synchronised all blocks, the mining process can be started, using the command below.

```bash
$ btchd-miner mining
```

* "mining" is the main command.

## Chapter 3

Feedbacks

### Logs

The node logs are stored in the data directory or, if you are using Windows 10, a file called "debug.log" can be found in "C:\Users\Matthew\AppData\Roaming\btchd". The content stored in this file is the complete log of the node program.

If you are using Linux, you will find a file called "debug.log" in the data directory of btchd, which keeps a complete log of the node program.

Note: If you are using a test network, then "debug.log" can be found in the subdirectory "testnet3" under the above directory. If you change the location of the data storage during installation, the log files will be stored in the directory you specify.

#### Mining Logs

Mining-related logs are stored in a file named "miner.log", which can be found in the directory where you run the mining program. For example, if you open a command prompt and enter the command "btchd-miner" under the "c:\Users\Hello" path, the log files will be found in this directory. If you are using Linux, the log file can be found in the directory where your mining program is running.

### Contact Us

If you have any problem, please send us the above two log files and a description of the problem, our technical team will solve as soon as possible.

#### Website

[https://bhd.one](https://bhd.one)

#### Email
