# 1. History

December 4, 1995    
Designed by: Brendan Eich of Netscape initially; others have also contributed to the ECMAScript standard ECMA: the European Computer Manufacturers Association   


# 2. Setting


Best editor: Atom, NetBeans, NotePad++ and NotePad++ is my choice in Windows. Geany and Text Editor also do syntax highlight in Linux. 

node.js npm, Node Package Management, is in there  
starting with $ node  
Read-Eval-Print-Loop (REPL)  

Package installed by npm is located in /node_modules/ which cannot be used by front end directly. To use those modules, you need to use ES6 syntax and import them by using the following code:  
```
// Just an example, you need to read the doc to see how to import  
import html2cavas from "html2cavas
```
npm install and you can reference through the node_modules folder. Open it up, find the package you're interested in, and run the target file it in a script tag. Something like thing: 
```
<script type="text/javascript" src="node_modules/html2canvas/dist/html2canvas.js"></script>
```

This is may be for single board computer  
Installing a package globally allows you to use the code in the package as a set of tools on your local computer.   
To download and install packages globally, on the command line, run the following command:   
`npm install -g <package_name>`   


# 3. Data Structure  

  
String   
Number  
Boolean (the values true and false)  
null (the value null)  
undefined (the value undefined)  
Symbol  
Object  
Object: An object type is simply a collection of properties in the form of name and value pairs.  
For JavaScript Object, in order to get keys, values, and entries we use Object.keys, Object.values, and Object.entries.    
•	Object.keys(obj) – returns all the keys of object as array   
•	Object.values(obj) – returns all the values of the object as array  
•	Object.entries(obj) – returns an array of [key, value]   


    
At the top level of programs and functions, let, unlike var, does not create a property on the global object. For example:  
```
var x = 'global';  
let y = 'global';  
console.log(this.x); // "global"  
console.log(this.y); // undefined  
```

Variables declared by let have their scope in the block for which they are declared, as well as in any contained sub-blocks. In this way, let works very much like var. The main difference is that the scope of a var variable is the entire enclosing function.   
A variable declaration without initialization (let x;) implicitly initializes the variable to undefined. 
 
JavaScript Callbacks  
A callback is a function passed as an argument to another function.   
Using a callback, you could call the calculator function (myCalculator) with a callback (myCallback), and let the calculator function run the callback after the calculation is finished:   
Example  
```
function myDisplayer(some) {
  document.getElementById("demo").innerHTML = some;
}

function myCalculator(num1, num2, myCallback) {
  let sum = num1 + num2;
  myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```

In the example above, myDisplayer is a called a callback function.  
It is passed to myCalculator() as an argument.  


# 9. Debugging  

    
```
    console.log(<variable>) to print out in the source code
    $ node inspect <node.js file> 
```
&emsp; To move around in debug mode, n, l and .exit    
&emsp; To see the value type `repl` (read, evaluate, print, loop) and type the variable    
&emsp; Example    
```
debug> c                                                                                                                
break in  
scoring.js:30  
28  
29     if (DEBUGGING) {   
>30         debugger;  
31     }  
32  
debug> repl  
Press Ctrl+C to leave debug repl   
> data  
{ category: 'Specimen Category (five required metadata fields)',                                                           
condition: Array(5) }  
> data.condition   
[ Object,  
  Object,  
  Object,  
  Object,  
  Object ]  
> data.condition[0]  
    { Field Name : 'Species ',      
      Definition : 'Common organism classification name for the donor organism (e.g.,mouse, human). ',            
      Allowable Values: 'Free text ',                                                                       
      Supports Digital Object Identifier (DOI)?: 'No' }              
>                                                   
```


# 10. Acronym

  
Cumulative Layout Shift (CLS): Measures visual stability.  
CSP: Contents Security Policy  
DOM: Document Object Model   
First Contentful Paint (FCP): Time until the first piece of content is rendered.  

Largest Contentful Paint (LCP): Time until the largest content element is rendered.  
SEO: Search Engine Optimization  
SSR: Server Side Rendering  
Total Blocking Time (TBT): Total time during which the main thread is blocked.  
Time to Interactive (TTI): Time until the page is fully interactive.  
XXS: Cross Site Scripting  