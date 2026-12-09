# Blockchain-Based Crowdfunding (Kickstarter Alternative)

## Name
THANGAADHAVAN S

## Reg.no
212225240168

## Aim
To create a decentralized crowdfunding platform where donors contribute funds only if the campaign funding goal is met. The platform uses blockchain technology and smart contracts to ensure transparency and security.

## Algorithm
1. The project owner starts a campaign with a funding goal and deadline.
2. Contributors can send ETH to the campaign.
3. The smart contract records each contributor's contribution.
4. If the funding goal is met before the deadline, the project owner can withdraw the funds.
5. If the funding goal is not met, contributors can withdraw their respective funds as refunds.

## Program

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Crowdfunding {
    struct Campaign {
        address creator;
        uint256 goal;
        uint256 deadline;
        uint256 amountRaised;
        bool goalMet;
        mapping(address => uint256) contributions;
    }

    Campaign public campaign;

    constructor(uint256 _goal, uint256 _duration) {
        campaign.creator = msg.sender;
        campaign.goal = _goal;
        campaign.deadline = block.timestamp + _duration;
    }

    function contribute() public payable {
        require(block.timestamp < campaign.deadline, "Campaign ended");
        campaign.amountRaised += msg.value;
        campaign.contributions[msg.sender] += msg.value;
    }

    function withdrawFunds() public {
        require(msg.sender == campaign.creator, "Only creator can withdraw");
        require(campaign.amountRaised >= campaign.goal, "Goal not met");
        payable(msg.sender).transfer(campaign.amountRaised);
        campaign.goalMet = true;
    }

    function refund() public {
        require(block.timestamp > campaign.deadline, "Campaign still active");
        require(campaign.amountRaised < campaign.goal, "Goal was met");
        uint256 amount = campaign.contributions[msg.sender];
        campaign.contributions[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
}
```

## Expected Output

- Users can contribute ETH to the campaign.
- If the funding goal is achieved, the creator can withdraw the collected funds.
- If the funding goal is not achieved before the deadline, contributors can claim refunds.

### Output Screenshot

![Crowdfunding Output](https://github.com/RajathuraiK/Blockchain_Based_Crowdfunding/raw/main/output-01.png)

## High-Level Overview

- Demonstrates decentralized fundraising using blockchain technology.
- Uses Solidity smart contracts to manage campaign contributions.
- Ensures funds are released to the creator only when the funding goal is achieved.
- Provides a refund mechanism if the campaign fails to reach its goal.
- Promotes transparency and trust through blockchain transactions.

## Result

Hence, the program for Blockchain-Based Crowdfunding was developed and executed successfully. The platform allows users to contribute ETH, enables the creator to withdraw funds when the campaign goal is achieved, and allows contributors to claim refunds when the goal is not met.
