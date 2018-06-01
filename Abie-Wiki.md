## Test

```
truffle migrate
truffle test
```

## Run

```
npm i
npm start
```

There's a issue that needs to be fixed in [Proposal.js](https://github.com/AbieFund/abie/blob/master/src/app/Proposal.js).

## Ropsten

On [May-10-2018 01:58:02 PM +UTC](https://ropsten.etherscan.io/tx/0x76220369843ec5e7d612ccf3c2f07452e135ca606bf7a89e30b8b3e577a5774c), Abie has run as expected on Ropsten network.

It is deployed at [0xf03003f0f1ca38b8d26b8be44469aba51f31d9f3](https://ropsten.etherscan.io/address/0xf03003f0f1ca38b8d26b8be44469aba51f31d9f3). It has 2 members and holds 1 ETH.

## Main net 

On June 13th 2018 12:00:00 PM UTC, the team will deploy Abie Tiger on Ethereum main net. To show that the system is resistant to Sybil attacks, we will make a 10 ETH donation to this contract, vote a few proposals, add 10 more ETH. Six months later, 9 ETH will be transferred back to the donors, leaving 1 ETH to the tigers. 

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

#### Deploy your contract

* Copy the code of the contract from https://github.com/AbieFund/abie.
* On Chrome, use https://remix.ethereum.org.
* Paste the contract and click on `Start to compile`. You should get a bunch of warnings: just ignore them and click on the `run` tag.
* Select the JavaScript VM as environment.
* Copy the address of the first of the five accounts you have at your disposal.
* In the `Create` field, paste the addresses of the first members following this syntax: ["addr", "addr"] and click on `Create`: you’re contract is deployed.

#### Make a donation 

* Click on `contractBalance` 
* Select the account number 3, 
* Write 10 in the `Value` field, make sure you’ve selected "ether" in the rollbar and call the `fallback()` function. 
* Now click on `contractBalance`: it has increased. The contract now holds 10 ETH.

#### Submit a proposal

* Select the account 5
* In the `addProposal` field, write "hello", 10000000000000000000, "https://myproofs.mylink": the proposal must fit the statement of intent of the DAO. 
* Add 0.1 ETH as a fee for triggering this function and click on `addProposal`. You can now click on `nbProposalsFund` which should display "1", `timeLeft` indicates the number of seconds before the end of the vote. * In this version, this value is set to 60 seconds. 

#### Vote as a member

* Select the account 1
* In the field `vote`, write "0,1" and click on `vote`.
* Then select the account 2 and click on `vote` again. The two members have voted.
* In the `countVotes` field, put "0,5" and click on `countVotes`. The proposal 0 is now executable.

#### Withdraw the funds

* Select the account 5 again
* In the field `claim`, just write "0" then click on `claim`. The account 5, the beneficiary, is allowed to withdraw the money. The contract balance also decreased. 

#### Other available features

* Select a delegate 
* Add a member

## To do

Check the project board, we’ll be soon on GitCoin for bounties so stay tuned! ;)
The team is reachable via [Abie IRC chan](https://riot.im/app/#/room/#abie:matrix.org).

This is the current to-do list: 

* [Deploy a DAO to main net, donate 10 ETH and call for attacks](https://github.com/AbieFund/abie/projects/1#card-9604705)
* [Measure the participation and relevancy rates](https://github.com/AbieFund/abie/projects/1#card-9604708)
* [Create an explorer](https://github.com/AbieFund/abie/projects/1#card-9604722)
* [Improve the interface](https://github.com/AbieFund/abie/projects/1#card-9604731)