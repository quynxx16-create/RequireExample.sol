# RequireExample.sol
RequireExample.sol
pragma solidity ^0.8.20;

contract RequireExample {
    uint public number;

    function setNumber(uint _num) public {
        require(_num > 10, "Must be > 10");
        number = _num;
    }
}
