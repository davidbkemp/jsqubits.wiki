var deutsch = function(f) {
   return jsqubits('|01>').hadamard(jsqubits.ALL).applyFunction(1, 0, f).hadamard(jsqubits.ALL).measure(1).result;
};

//var f = function(x) {return 1;};
//var f = function(x) {return 0;};
//var f = function(x) {return x;};
var f = function(x) {return (x + 1) % 2;};

deutsch(f)
