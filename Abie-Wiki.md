_Abie is a DAO that includes a voting system and a Sybil-resistant membership system. Only the vote of the members can trigger a transaction to the beneficiary. The 'liquid democracy' allows members that don't have any device or Internet access to express their opinion on each incoming proposal._

## Run

```
npm i
npm start
```

## Test

```
truffle migrate
truffle test
```

## Ropsten

On [May-10-2018 01:58:02 PM +UTC](https://ropsten.etherscan.io/tx/0x76220369843ec5e7d612ccf3c2f07452e135ca606bf7a89e30b8b3e577a5774c), Abie has run as expected on Ropsten network.

### Live known instances

| Date of deployment | Address | Balance |
| --- | --- | --- |
| [May-10-2018 01:58:02 PM +UTC](https://ropsten.etherscan.io/tx/0x76220369843ec5e7d612ccf3c2f07452e135ca606bf7a89e30b8b3e577a5774c) | [0xf03003f0f1ca38b8d26b8be44469aba51f31d9f3](https://ropsten.etherscan.io/address/0xf03003f0f1ca38b8d26b8be44469aba51f31d9f3) | 2 ETH |
| [May-23-2018 10:54:13 PM +UTC](https://ropsten.etherscan.io/tx/0xcf4ad25bc122c42986e71d6d96ce659280465ea71620289073cc0c9994731032) | [0xc42e30da7cb0087e6ad9200f876b084e8f72c040](https://ropsten.etherscan.io/address/0xc42e30da7cb0087e6ad9200f876b084e8f72c040) | 0.7 ETH |

## Actual costs of essential functions

* Vote : 0.000206674 Ether ($0.03)
* Deploy: 0.002352561 Ether ($1.34)
* Submit proposal: 0.000206674 Ether ($0.18)

(based on Etherscan « Actual Tx Cost/Fee » @ 1 ETH = $570)

## Scenario Alpha

* There are 2 members, 2 donors and 1 beneficiary.
* The 2 donors donate 130 ETH in total
* The beneficiary submits a 10 ETH proposal
* The 2 members vote for this proposal
* The beneficiary takes his 10 ETH

## Test with Remix

You can watch the 3 minutes video [here](https://youtu.be/NCzbua9R_eE).

## Deployment

// You deploy and use this contract at your own risks. At deployment you should know the name and statement of intent of the fund you're deploying, as well as the list of the first members. 

* Copy the code of the contract from [https://github.com/AbieFund/abie/blob/master/contracts/Abie.sol](https://github.com/AbieFund/abie/blob/master/contracts/Abie.sol).
* On your browser, use [https://remix.ethereum.org](https://remix.ethereum.org).
* Paste the contract and click on `Start to compile`. You should get a bunch of warnings: just ignore them and click on the `run` tag.
* Select the network you want to deploy.
* Fill the `Deploy` field with: 

```
"0x48656c6c6f31","0x48656c6c6f31",["0xca35b7d915458ef540ade6068dfe2f44e8fa733c","0x14723a09acff6d2a60dcdf7aa4aff308fddc160c","0x4b0897b0513fdc7c541b6d9d7e929c4e5364d2db"]
```

Congrats! Your contract is deployed, you can interact with it.

## Contrib

Check the project [board](https://github.com/AbieFund/abie/projects/1) and [issues](https://github.com/AbieFund/abie/issues) (see the attached [Gitcoin issues](https://gitcoin.co/issue/AbieFund/abie/7/534)) or the [Trello board](https://trello.com/b/rsZKEFIm/abie).
Come say hi on [Riot](https://riot.im/app/#/room/#abie:matrix.org)!

Here's the current to-do list:

* Release the v0.2-mvp (check out the [features board](https://docs.google.com/spreadsheets/d/10MxQ_ptFI5Fpj6eNO2iS_5bISSuOUAxudCINUfAKNPc/edit#gid=2015519652))
* Deploy to mainnet, donate 10 ETH and call for attacks ([announcement draft](https://docs.google.com/document/d/1FNEwrUI-j81jd1CcCtNI4ucnWxHeu77rywquUT6pRfk/edit?usp=sharing) under edit)
* [Improve the interface](https://github.com/AbieFund/abie/projects/1#card-9604731)
* Improve the detailed presentation of the vote ([see draft](https://docs.google.com/document/d/1nRYZDFvJ3BosTDjYJJxd_lJjdKV2WcFfUatPfrycaCk/edit))

#### _In vivo_ test methodology

1. Contact as many orgs focusing on the same topic
2. Find 15 persons ready to install Metamask and assume a right to vote
3. Deploy on mainnet
4. Fund 5 simple proposals
5. Call for donations on the basis of previous successes