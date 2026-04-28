# Timelock-Controller
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract SimpleTimelock {
    address public admin;
    uint256 public delay;

    mapping(bytes32 => uint256) public timestamps;

    error NotAdmin();
    error TooEarly();
    error AlreadyQueued();

    event OperationQueued(bytes32 indexed id, uint256 executeTime);
    event OperationExecuted(bytes32 indexed id);

    constructor(uint256 _delay) {
        admin = msg.sender;
        delay = _delay;
    }

    function queue(bytes32 id) public {
        if (msg.sender != admin) revert NotAdmin();
        if (timestamps[id] != 0) revert AlreadyQueued();

        timestamps[id] = block.timestamp + delay;
        emit OperationQueued(id, timestamps[id]);
    }

    function execute(bytes32 id) public {
        if (msg.sender != admin) revert NotAdmin();
        if (block.timestamp < timestamps[id]) revert TooEarly();

        delete timestamps[id];
        emit OperationExecuted(id);
        // Execute target call here in production
    }
}
