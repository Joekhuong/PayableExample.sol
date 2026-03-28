# PayableExample.sol
Remix - Deploy Contract On Base Network PayableExample.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract PayableExample {
    function deposit() public payable {}

    function balance() public view returns (uint) {
        return address(this).balance;
    }
}
