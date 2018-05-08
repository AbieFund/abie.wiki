## Test Abie

```
truffle migrate
truffle test
```

## Scenario Alpha

* There are 2 members, 2 donors and 1 beneficiary.
* The 2 donors donate 130 ETH in total
* beneficiary submits a 10 ETH proposal
* 2 members vote for this proposal
* beneficiary takes his 10 ETH

## Test Abie with Remix

Watch the 3 minutes video [here](https://youtu.be/NCzbua9R_eE). 

#### Deploy your contract

* Copy the code of the contract from https://github.com/AbieFund/abie.
* On Chrome, use https://remix.ethereum.org.
* Paste the contract and click on ‘Start to compile’. You should get a bunch of warnings: just ignore them and click on the ‘run’ tag.
* Select the JavaScript VM as environment.
* Copy the address of the first of the five accounts you have at your disposal.
* In the ‘Create’ field, paste the addresses of the first members follwing this syntax: ["addr", "addr"] and click on ‘Create’: you’re contract is deployed.

#### Make a generous donation 

* Click on contractBalance 
* Select the account number 3, 
* Write 10 in the ‘Value’ field, make sure you’ve selected « ether » in the rollbar and click on the fallback function. 
* Now click on contractBalance: it has increased. The contract now holds 10 ETH.

#### Submit a proposal

* Select the account 5
* In the addProposal field, write "hello", 10000000000000000000, "https://myproofs.yes": the proposal is supposed to fit the statement of intent of the DAO. 
* Add 0.1 ETH as a fee for triggering this function and click on ‘addProposal’. You can now click on ‘nbProposalsFund’ which should display "1", ‘timeLeft’ indicates the number of seconds before the end of the vote. * In this version, this value is set to 60 seconds. 

#### Vote as a member

* Select the account 1
* In the field ‘vote’, write "0,1" and click on ‘vote’.
* Then select the account 2 and click on ‘vote’ again. The two members have voted.
* In the countAllVotes field, put "0,5" and click on countAllVotes. The proposal 0 is now executable.

#### Withdraw the funds

* Select the account 5 again
* In the field ‘claim’, just write "0" then click on ‘claim’. The account 5, the beneficiary, is allowed to withdraw the money. The contract balance also decreased. 

#### Other available features

* Select a delegate 
* Add a member

## The approach

#### The problem

The original problem solved by Abie is the lack of funding for activists’ initiatives on the ground: could we imagine a contract that would allow activists to withdraw the money they need and use it to take relevant actions on the ground? Also, how could we possibly leverage the inclusiveness of the blockchain and concentrate the value to one single and potentially global objective?

#### The logic

This main goal is hardcoded in each contract. Each DAO has its own official Ethereum address that is verifiable. Anyone can advertise this address and call for donations. If previous initiatives are convincing enough, people are willing to give a bit of value. On the other side, anyone can submit a proposal that fits the main goal. The requested amount is transferred only if the community finds it relevant and votes for it. 

## To do

Check the project board, we’ll be soon on GitCoin for bounties so stay tuned! ;)
The team is reachable via [Abie IRC chan](https://riot.im/app/#/room/#abie:matrix.org).

This is the current to-do list: 

* [Add the `statementOfIntent` input at deployment](https://github.com/AbieFund/abie/projects/1#card-9604673)
* [Add the `name` input at deployment](https://github.com/AbieFund/abie/projects/1#card-9604684)
* [Test setDelegate() in abie.js ](https://github.com/AbieFund/abie/projects/1#card-9604692)
* [Test askForMembership() in abie.js ](https://github.com/AbieFund/abie/projects/1#card-9604696)
* [Deploy a DAO to main net, donate 10 ETH and call for attacks](https://github.com/AbieFund/abie/projects/1#card-9604705)
* [Measure the participation and relevancy rates](https://github.com/AbieFund/abie/projects/1#card-9604708)
* [Create an explorer](https://github.com/AbieFund/abie/projects/1#card-9604722)
* [Improve the interface](https://github.com/AbieFund/abie/projects/1#card-9604731)