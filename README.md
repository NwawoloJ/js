# js
Javascript Assignment

Level 1: Bitwise Operations
function bitwiseAND(a, b) {
    return a & b;
}

function bitwiseOR(a, b) {
    return a | b;
}

function bitwiseXOR(a, b) {
    return a ^ b;
}


console.log(bitwiseAND(7, 12)); 
console.log(bitwiseOR(7, 12));  
console.log(bitwiseXOR(7, 12)); 

Level 2: Redundant Operations
function redundant(str) {
    return function() {
        return str;
    };
}


const f1 = redundant("apple");
console.log(f1()); 

const f2 = redundant("pear");
console.log(f2()); 

Level 3: Get Notes Distribution
function getNotesDistribution(students) {
    return students
        .flatMap(student => student.notes) // get all notes
        .filter(note => note >= 1 && note <= 5) // keep valid notes
        .reduce((acc, note) => {
            acc[note] = (acc[note] || 0) + 1;
            return acc;
        }, {});
}

const result = getNotesDistribution([
  {
    name: "Steve",
    notes: [5, 5, 3, -1, 6]
  },
  {
    name: "John",
    notes: [3, 2, 5, 0, -3]
  }
]);

console.log(result);
