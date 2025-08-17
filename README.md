# Charity-donation
Project
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.5;

contract CharityDonation {
    address public charityOwner;        // Address that receives the donations
    uint256 public totalDonations;      // Total ETH donated

    mapping(address => uint256) public donations; // Track donations per donor

    event DonationReceived(address indexed donor, uint256 amount);
    event FundsWithdrawn(address indexed charity, uint256 amount);

    modifier onlyOwner() {
        require(msg.sender == charityOwner, "Not authorized");
        _;
    }

    constructor(address _charityOwner) {
        require(_charityOwner != address(0), "Invalid address");
        charityOwner = _charityOwner;
    }

    // Function to donate ETH
    function donate() external payable {
        require(msg.value > 0, "Donation must be greater than 0");

        donations[msg.sender] += msg.value;
        totalDonations += msg.value;

        emit DonationReceived(msg.sender, msg.value);
    }

    // Allow charity owner to withdraw ETH
    function withdraw() external onlyOwner {
        uint256 balance = address(this).balance;
        require(balance > 0, "No funds to withdraw");

        (bool sent, ) = charityOwner.call{value: balance}("");
        require(sent, "Transfer failed");

        emit FundsWithdrawn(charityOwner, balance);
    }

    // View contract balance
    function getBalance() external view returns (uint256) {
        return address(this).balance;
    }
}
