// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
import "@openzeppelin/contracts/security/Pausable.sol";

contract BaseSecureVault is Ownable, ReentrancyGuard, Pausable {

    mapping(address => uint256) public balances;
    mapping(address => bool) public whitelist;

    uint256 public maxDeposit = 5 ether;

    event Deposited(address indexed user, uint256 amount);
    event Withdrawn(address indexed user, uint256 amount);
    event Whitelisted(address indexed user, bool status);

    constructor() {}

    // ✅ Whitelist yönetimi
    function setWhitelist(address user, bool status) external onlyOwner {
        whitelist[user] = status;
        emit Whitelisted(user, status);
    }

    // ✅ Deposit (limitli ve whitelistli)
    function deposit() external payable whenNotPaused nonReentrant {
        require(whitelist[msg.sender], "Not whitelisted");
        require(msg.value > 0, "Zero deposit");
        require(msg.value <= maxDeposit, "Exceeds max deposit");

        balances[msg.sender] += msg.value;

        emit Deposited(msg.sender, msg.value);
    }

    // ✅ Withdraw (güvenli)
    function withdraw(uint256 amount) external nonReentrant {
        require(amount > 0, "Zero amount");
        require(balances[msg.sender] >= amount, "Insufficient balance");

        balances[msg.sender] -= amount;

        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");

        emit Withdrawn(msg.sender, amount);
    }

    // ✅ Emergency pause
    function pause() external onlyOwner {
        _pause();
    }

    function unpause() external onlyOwner {
        _unpause();
    }

    // ✅ Limit değiştirme
    function setMaxDeposit(uint256 _max) external onlyOwner {
        maxDeposit = _max;
    }

    // ✅ Contract'a direkt ETH gönderimi engelle
    receive() external payable {
        revert("Use deposit()");
    }
}
