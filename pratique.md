Catégorie 1 : Concepts JavaScript de Base

var: Has function scope, is hoisted and automatically initialized with undefined, allows both re-declaration and re-assignment in the same scope, and when declared in the global scope, it creates a property on the global window object. These behaviors made var a famous source of bugs, especially in loops when combined with closures.

let*: Has block scope (limited to the nearest { }), is also hoisted but remains in the Temporal Dead Zone (TDZ) — meaning accessing it before declaration throws a ReferenceError. Re-declaration in the same scope is not allowed, but re-assignment is permitted, and it does not create a property on the window object.

const*: Behaves exactly like let in terms of block scope, hoisting, Temporal Dead Zone, preventing re-declaration, and not being added to the window object. The key additional restriction is that it prevents re-assignment after initial initialization. Important note: this restriction applies only to the variable reference itself, not to the contents of objects or arrays — you can still mutate properties of an object or elements of an array declared with const, but you cannot assign a completely new object or array to that variable.

For example, we use let if we're going to use it inside a {} loop, like scop. We use var if we want to make it a global variable and use it in several places in the code. As for const, if it's a value that will remain constant, for example, the constant pi or anything else in the code, it won't change again.

examples  in scoping
// Source - https://stackoverflow.com/a/11444416
// Posted by ThinkingStiff, modified by community. See post 'Timeline' for change history
// Retrieved 2025-11-21, License - CC BY-SA 4.0

function run() {
  var foo = "Foo";
  let bar = "Bar";

  console.log(foo, bar); // Foo Bar

  {
    var moo = "Mooo"
    let baz = "Bazz";
    console.log(moo, baz); // Mooo Bazz
  }

  console.log(moo); // Mooo
  console.log(baz); // ReferenceError

  examples in hoisting 

  var ;
  // Source - https://stackoverflow.com/a/11444416
// Posted by ThinkingStiff, modified by community. See post 'Timeline' for change history
// Retrieved 2025-11-21, License - CC BY-SA 4.0

function checkHoisting() {
  console.log(foo); // undefined
  var foo = "Foo";
  console.log(foo); // Foo
}

checkHoisting();

let :
// Source - https://stackoverflow.com/a/11444416
// Posted by ThinkingStiff, modified by community. See post 'Timeline' for change history
// Retrieved 2025-11-21, License - CC BY-SA 4.0

function checkHoisting() {
  console.log(foo); // ReferenceError
  let foo = "Foo";
  console.log(foo); // Foo
}

checkHoisting();

redeclaration 

// Source - https://stackoverflow.com/a/11444416
// Posted by ThinkingStiff, modified by community. See post 'Timeline' for change history
// Retrieved 2025-11-21, License - CC BY-SA 4.0

'use strict';
var foo = "foo1";
var foo = "foo2"; // No problem, 'foo1' is replaced with 'foo2'.

let bar = "bar1"; 
let bar = "bar2"; // SyntaxError: Identifier 'bar' has already been declared

}

run();
