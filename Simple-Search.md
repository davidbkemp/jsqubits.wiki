Find the value that lies between zero and three (inclusive) for which a supplied oracle returns 1
(assuming that it returns 0 for all other values).
Do this using only one invocation of the oracle!

    // The implementation of the simple search algorithm.
    // Finds the value (between 0 and 3) for which f(x) returns 1.
    var simpleSearch = function(f) {
        var inputBits = {from: 1, to: 2};
        return jsqubits('|001>')
                .hadamard(jsqubits.ALL)
                .applyFunction(inputBits, 0, f)
                .hadamard(inputBits)
                .z(inputBits)
                .controlledZ(2, 1)
                .hadamard(inputBits)
                .measure(inputBits)
                .result;
    };

    // Use this function to create an oracle that returns 1 for the specified number (and zero for everything else).
    var createOracle = function(match) { return function(x) {return x == match ? 1 : 0} };

    //var oracle = createOracle(0);
    //var oracle = createOracle(1);
    //var oracle = createOracle(2);
    var oracle = createOracle(3);

    simpleSearch(oracle)
