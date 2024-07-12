Computer Programming

Written from January 8, 2021
Contents
Emacs	2
Vim	3
Geany	5
Visual Studio	5
Javascript	6
C	9
C++	10
C#	11
CUDA	11
MatLab	12
Groovy	14
Python	15
Kafka	21
Java	22
MongoDB	24
SQL	25
Markup Language	26
Package Management Tool	26
Docker	27
PySpark	28
Pillow	28
MatplotLib	29
Documenting	29
Computer software	29
Code Testing	29
Design Pattern	29
Easy to read code	31
Hard to read code	31
Batch File	31
Bash File	32


### 1. Emacs

To see whitespace: M-x whitespace-mode 
Change color theme: Alt + x, which will display M-x on, type load-theme and then type one of choice, wombat is favorite.  
Find the initialization file
%HOMEPATH%\AppData\Roaming\.emacs.d\init.el
%HOMEPATH%\AppData\Roaming\.emacs
Add this line, (load-theme '<color theme>)
Find file…open file C-x C-f
Save as: Ctrl + x, followed by Ctrl + w
Shell Command: Alt + M + Shift + 1 will display M-! 
This is used make a new document such as making a new file echo.>c:\code\make_rff_dataset.sh

Copy and paste will be in the memory not like Vim

To paste, Ctrl + y
    You could paste anything (not like Vim)

To copy or kill text in Emacs, you must first select the text. This is done by using the selection command Ctrl + Space and move the cursor.

If you would only like to copy the selected region, this can be done by hitting Alt + w.

To cut, or kill, the text, you can use the keys Ctrl + k to kill a particular line (not need to be selected), or the Ctrl + w command to kill the entire selected region.

To paste, or yank, the text, press the keys Ctrl + y. This pastes the last killed item from the kill ring. Emacs also allows you to cycle through the kill-ring list using the command Alt + y.

To undo Ctrl + x and u (release Ctrl when push the u)
To reload the file: Ctrl + x Ctrl + v 
To close a file: Ctrl + x and k and then choose buffer

Window
    To close the current window, type C-x 0 (zero this time, not O). 
          To close all windows except the current one, type C-x 1.
To go to a specific line: Type M-x goto-line <Enter>, then type the line number followed by <Enter>.

C-v Go forward one screen
M-v Go backward one screen

Display line number:  M-x display-line-numbers-mode RET or M-x linum-mode RET
Search 
Emacs also offers a simple, or non-incremental, search. To use a more straightforward search, type C-s RETURN or select Search from the Search menu. Type the search string, press RETURN, and Emacs begins the search. Simply press C-s again to repeat the search
Unconditional search and replace
To perform an unconditional search and replace, press M-x. Then enter:
  replace-string RET your_search_string RET your_replace_string

Visualizing all white space characters in the current buffer.
     It can be activated with M-x whitespace-mode
Unindent: M-x python-indent-shift-right 
Indent: M-x python-indent-shift-left
Tab to white space: M-x untabify

Auto indent: M-x electric-indent-mode RET
Indent a block: Select multiply lines, then type C-u 8 C-x Tab, 
    it will indent the region by 8 spaces.
Menu bar
    press F10 or type M-x menu-bar-open

    
### 2. Vim

    
1.	Place the cursor to the beginning of the line
2.	Press the ESC key.
3.	Next, press dd  i.e quick press letter ' d '  twice in quick succession.

Undo and redo :undo and :redo

Move cursor fast
You can use the w (word) command to jump to the beginning of the next word like so:
 
Likewise, you can:
•	Use b (back) to jump to the beginning of a word backwards
•	Use e (end) to jump to the end of a word
•	Use ge to jump to the end of a word backwards
You can use $, 0, and ^ to move to line endpoints and then use w and b. Also, adding a numeric argument to w and b can accelerate the process, so using 6w instead of just w can put you about to where you need to be.

Find and replace `:%s/\<foo\>/bar/gc`  
&emsp; Change only whole words exactly matching 'foo' to 'bar'; ask for confirmation.  
&emsp; Example)  
&emsp; `: s/foo/bar/g` - Current line only   
&emsp; `: 5,10s/foo/bar/g` - To replace from line 5 to 10 of the search pattern in the current line, add the g flag:  
&emsp; The range is inclusive, which means that the first and last lines are included in the range. The dot '.' character indicates the current line and '$', the dollar sign the last line. To substitute ‘foo’ in all lines starting from the current line to the last one:  
&emsp; `:.,$s/foo/bar/`  

Go to the line `:<line no>`  
Go to the end of the file "Esc" and "Shift + g"

Indent (undo set is like `:set spell!` or `:set invspell` using ! or inv)     
&emsp; `:set expandtab`  
&emsp; `:set shiftwidth=4`  
&emsp; `:set softtabstop=4`  
&emsp; V and then >    
    
See white space and tab `:set list`  
See number `:set number`  
Color scheme "colorscheme \<scheme name\>" in "~/.vimrc"  
&emsp; Torte is my favorite ("colorscheme torte")    
Coloring `syntax on`  

To copy and paste a chunk of code in Vim follow these instructions;
1.	Place the cursor on the line you want to begin cutting.
2.	Press V to select the entire line, or v to select from where your cursor is.
3.	Move the cursor to the end of what you want to cut, using h, j, k, or l
4.	Press y to copy (yank) it, or d to cut it.
5.	Place the cursor where you would like to paste your copied stuff.
6.	Press P to paste it before your cursor, or p to paste it after the cursor.
You can copy and paste between buffers.

Save to file :w <file name>
    File name is optional if you want to save in different name.

How to copy text into Vim 
1.	copy the content of the text from the text file (Ctrl-C or right-click & copy)
2.	open the file you want to edit with the vim editor
3.	type ‘i’ to enter the insert mode (check at the bottom for — INSERT –)
4.	hit this key combination: Shift + Ins

How to copy text in Vim to outside: select and Ctrl + Ins

Truncate   
&emsp; ":15d" means delete line 15. You can make it an inclusive range with a comma, so ":15,18d" means delete lines 15, 16, 17, and 18  
&emsp; ":\<line number\>,$d" - from the line to the end
    
Show information  
&emsp; Opened file name ":set title" or "set laststatus=2"  
&emsp; White space ":set listchars+=space:␣" not show ":set nolist"

Special character ":digraphs"

Out from frozen terminal: Ctrl + s and Ctrl + q  
Close file without exiting VIM :bd (buffer delete)

Command line history  
  &emsp; entering command mode and pressing Ctrl + F.  
  &emsp; entering command mode and "q:"  
    
### 3. Geany  

Control-E to toggle commenting.

    
### 4. Visual Studio

Including tool like Boost

H (header file) 
On a Visual Studio solution → Select the project you want to add the library into → Right Click → “Properties”
 

LIB file
 
Compile F7

Comment Code Block Ctrl + k + c / Ctrl + k + u – the order is important 
    (Ctrl on press, and press k release and press c)
    If you select a block of code and use the key sequence Ctrl + k + c, you'll comment out the section of code. Ctrl + k + u will uncomment the code.

    
### 5. Javascript

December 4, 1995
Designed by: Brendan Eich of Netscape initially; others have also contributed to the ECMAScript standard ECMA: the European Computer Manufacturers Association

Best editor: Atom, NetBeans, NotePad++ and NotePad++ is my choice

node.js npm, Node Package Management, is in there
starting with $ node
Read-Eval-Print-Loop (REPL)

Package installed by npm is located in /node_modules/ which cannot be used by front end directly. To use those modules, you need to use ES6 syntax and import them by using the following code:
// Just an example, you need to read the doc to see how to import
import html2cavas from "html2cavas

npm install and you can reference through the node_modules folder. Open it up, find the package you're interested in, and run the target file it in a script tag. Something like thing: <script type="text/javascript" src="node_modules/html2canvas/dist/html2canvas.js"></script>


This is may be for single board computer
Installing a package globally allows you to use the code in the package as a set of tools on your local computer.
To download and install packages globally, on the command line, run the following command:
npm install -g <package_name>

Data Structure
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


Debugging
    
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
    { Field Name : 'Species ',                                                                                                Definition : 'Common organism classification name for the donor organism (e.g.,mouse, human). ',                        Allowable Values: 'Free text ',                                                                                         Supports Digital Object Identifier (DOI)?: 'No' }           
>                                                   
```
    
At the top level of programs and functions, let, unlike var, does not create a property on the global object. For example:
var x = 'global';
let y = 'global';
console.log(this.x); // "global"
console.log(this.y); // undefined

Variables declared by let have their scope in the block for which they are declared, as well as in any contained sub-blocks. In this way, let works very much like var. The main difference is that the scope of a var variable is the entire enclosing function.
A variable declaration without initialization (let x;) implicitly initializes the variable to undefined.
JavaScript Callbacks
A callback is a function passed as an argument to another function.
Using a callback, you could call the calculator function (myCalculator) with a callback (myCallback), and let the calculator function run the callback after the calculation is finished:
Example
function myDisplayer(some) {
  document.getElementById("demo").innerHTML = some;
}

function myCalculator(num1, num2, myCallback) {
  let sum = num1 + num2;
  myCallback(sum);
}

myCalculator(5, 5, myDisplayer);

In the example above, myDisplayer is a called a callback function.
It is passed to myCalculator() as an argument.



### 6. C
    
Helpful online source: [C Programming](https://www.cprogramming.com)  
    
Function: [pointer](https://www.cs.yale.edu/homes/aspnes/pinewiki/C%282f%29Pointers.html)  
  &emsp; [pass by reference is only for C++](https://www.cs.fsu.edu/~myers/c++/notes/references.html) 
    
How to compile code   
    
    gcc -c myclass.cpp  
    gcc -c main.cpp  
    gcc myclass.o main.o -o a.out 
    ./a.out

  &emsp; with Shared Library ([ref](https://www.cprogramming.com/tutorial/shared-libraries-linux-gcc.html))  
  &emsp;&emsp; Not need to compile all function again    
  &emsp;&emsp; "rectagnle.cpp" and "rectangle.hpp" needed first ([ref](https://stackoverflow.com/a/9579974/5595995))
  &emsp;&emsp; and called "rectangle.hpp" in the code   
  &emsp;&emsp; This is C++ example but working with C as well     
    
    g++ -Wall -std=c++11 -fpic -c ../Rectangle.cpp
    g++ -Wall -std=c++11 -shared Rectangle.o -o libRectangle.so  // Please add "lib" so it could be called in "-l" parameter
    g++ -Wall -std=c++11 -L /home/isi/test/build -l Rectangle -Wl,-rpath=/home/isi/test/build ../test_compile.cpp -o test_compile.out

[GCC Individual compiler option descriptions](https://www.ibm.com/docs/en/xl-c-and-cpp-linux/16.1.1?topic=reference-individual-compiler-option-descriptions)

Custom or user made header file  
  &emsp; It looks like header file being installed in "/usr/local/include" or "/usr/include" ([ref](https://stackoverflow.com/questions/33891740/adding-a-custom-library-to-c-programs))

Custom or user made static and shared library   
  &emsp; It looks like shared library being located in "/usr/local/lib" or "/usr/lib"
    
    
#### CMake  

&emsp; CMake is a generator of buildsystems. It can produce Makefiles, it can produce [Ninja](https://ninja-build.org/) build files, it can produce KDEvelop or Xcode projects, it can produce Visual Studio solutions. From the same starting point, the same CMakeLists.txt file. So if you have a platform-independent project, CMake is a way to make it buildsystem-independent as well.
    
[CMakeLists.txt](http://derekmolloy.ie/hello-world-introductions-to-cmake/) 

Please, try use lower case for your varible because upper case are built in variable.        
```    
    # CMakeList.txt
    # Modify by Cloud Cho, February 16, 2022
    #
    # Reference:
    #     http://derekmolloy.ie/hello-world-introductions-to-cmake/


    # ----- 1. Runtime environment
    cmake_minimum_required(VERSION 2.8.9)
    project( OpenCV_when_make )


    # ----- 2. Debugging
    # For debugging with gdb in Terminal
    set(CMAKE_BUILD_TYPE DEBUG)
    set(CMAKE_C_FLAGS "-O0 -ggdb")
    set(CMAKE_C_FLAGS_DEBUG "-O0 -ggdb")
    set(CMAKE_C_FLAGS_RELEASE "-O0 -ggdb")


    # ---- 3. Global variable
    # However, the file(GLOB...) allows for wildcard additions:
    # file(GLOB sources "/home/ccho/project/DARTS/mapping_one_to_another.cpp")
    # file(GLOB sources "../data_loading.cpp")
    # file(GLOB objs "/home/ccho/project/Test/rectangle.o")

    message(STATUS "OBJS: ${objs}")

    # add_executable( mapping_on_to_another ${sources} )
    # add_executable( opencv_when_make ${sources} )
    # target_link_libraries( test_compile ${project_link_libs} )


    # ----- 4. Software Tool
    set ( includes "/home/ccho/project/test/" )

    # Bring the headers, such as Student.h into the project
    include_directories( ${includes} )

    # For the compiled file (O file): - Seems like not working October 6, 2023
    
    #    To use later, either SO or A file type
    #    From CMake version 3.9 it looks like O file are usable
    #        ref: https://stackoverflow.com/questions/38609303/how-to-add-prebuilt-object-files-to-executable-in-cmake
    # set ( project_link_libs_object "rectangle.o" )
    # link_directories( /home/ccho/test/cpp/library )

    # For the shared library (SO file):
    set ( project_link_libs_shared "libRectangle.so" "libConversion_unit.so" )
    link_directories( /home/ccho/test/cpp/library )

    # For the static library:
    set ( project_link_libs_static libtestStudent.a )
    link_directories( ~/exploringBB/extras/cmake/studentlib_static/build )


    # ----- 5. Code to compile
    # Can manually add the sources using the set command as follows:
    set(sources /home/ccho/project/test/test_opencv.cpp)
    # Can manually add the sources using the set command as follows:
    # set( sources src/mainapp.cpp src/Student.cpp )

    # However, the file(GLOB...) allows for wildcard additions:
    # file(GLOB SOURCES "src/*.cpp")

    # add_executable(mapping_on_to_another ${sources})
    # add_executable(opencv_when_make ${sources})
    # target_link_libraries( test_compile ${project_link_libs} )
    
    add_executable( just_lib_test ${sources} )
    # set( sources /home/ccho/project/test/main.cpp ${includes}/rectangle.hpp )
    # Need to match with output file name in "add_executable"
    target_link_libraries( just_lib_test ${project_link_libs_static} ${project_link_libs_shared} )

```


    > cmake -G “Visual Studio 16 2019” -T host=x64

for large code base:
  &emsp; consider using "include" and "src" folders with own "CMakeLists.txt" file and using "add_subdirctory" function ([ref](https://stackoverflow.com/a/47163326/5595995))

Convert Makefile back to CMakeLists.txt  
  &emsp; It looks like no automatic method ([ref](https://stackoverflow.com/a/9988443/5595995))  
  &emsp; It is doable manually ([ref](https://stackoverflow.com/a/46646419/5595995))  
    

[GNU Make](https://www.gnu.org/software/make/manual/make.html) 
    
How to debug code  
&emsp; In Linux `$ gdb a.out`   

&emsp; First need to compile with debug option, for example adding these lines in "CMakeLists.txt"  
    
    set(CMAKE_BUILD_TYPE DEBUG)
    set(CMAKE_C_FLAGS "-O0 -ggdb")
    set(CMAKE_C_FLAGS_DEBUG "-O0 -ggdb")
    set(CMAKE_C_FLAGS_RELEASE "-O0 -ggdb")
    set(CMAKE_CXX_FLAGS "-O0 -ggdb")
    set(CMAKE_CXX_FLAGS_DEBUG "-O0 -ggdb")
    set(CMAKE_CXX_FLAGS_RELEASE "-O0 -ggdb") 
    
&emsp; Second run the output file with gdb like    
&emsp; `gdb --args ./send_ARP_test lo 10.1.11.79`

&emsp; And then you could see the variable using   
&emsp;&emsp; `print <variable name>` 
&emsp; To see which code line debugging  
&emsp;&emsp; `where`  
&emsp; To execute next code line  
&emsp;&emsp; `next`  
&emsp; In the beginning execute the program up to break point  
&emsp;&emsp; `Run`  
&emsp; Put a break in the code  
&emsp;&emsp; `break <where>` like `break 10` 10 is code line  

&emsp; Text User Interface: `tui enable` – this will show source code with highlight  
     

### 7. C++

Function: [pointer](https://www.cs.yale.edu/homes/aspnes/pinewiki/C%282f%29Pointers.html)  
  &emsp; [pass by reference is only for C++](https://www.cs.fsu.edu/~myers/c++/notes/references.html)
        
Object Oriented

    class TrafficWatch {
        public:
        // Packet that implements information about network
        // packets
        void addPacket (const Packet& network_packet); 
        int getAveragePacketSize (); 
        int getMaxPacket (); 
        virtual bool isOverloaded ();
    };  


Compile  
  &emsp; Windows   
  &emsp; MinCW   
  &emsp; The gcc or g++     
    
    $ gcc -lstdc++ -std=c++11 -Wall hello.cpp -o hello.out  
    $ g++ -Wall hello.cpp -o Hello  

  &emsp; Visual Studio Build Tool   
  &emsp; Developer Command Prompt VS 2019  
```
cl.exe
C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools>cl /EHsc /std:c++latest c:\code\hello_world.cpp  
    If you use Developer Command Prompt for …and then
    > cl /EHsc /std:c++latest c:\code\hello_world.cpp
```
EHsc: [/EH](https://docs.microsoft.com/en-us/cpp/build/reference/eh-exception-handling-model?view=msvc-160) Specifies the model of exception handling.   
[Compiler Option](https://docs.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-alphabetically?view=msvc-160)

With other output files
```    
    g++ -c myclass.cpp  
    g++ -c main.cpp  
    g++ myclass.o main.o ./a.out  
```   
[List of Standard Library Headers](https://en.cppreference.com/w/cpp/header)
    
Style guide  
  &emsp; For C++ files, prefer naming the file the same as the (main) class it contains. Currently all file names are all-lowercase, even though class names contain capital letters. It is OK to use commonly known abbreviations, and/or omit the name of the containing directory if that would cause unnecessary repetition (e.g., as a common prefix to every file name in the directory) and the remaining part of the name is unique enough.

  &emsp; Instead of `using namespace boost::numeric::ublas;`  
  &emsp; `namespace ublas = boost::numeric::ublas;`  



  &emsp; Usage example of template
```
    template<class T>

    bool InvertMatrix (const ublas::matrix<T>& input, ublas::matrix<T>& inverse)
```
Machine learning tools:   
  &emsp; https://github.com/mlpack  
  &emsp; https://github.com/shogun-toolbox/shogun   
Other Tool     
  &emsp; 2D plot: [KoolPlot](http://koolplot.codecutter.org/)  

Data Structure  
  &emsp; Array  
```    
const int SIZE = 3;
int train[SIZE]; 
```
Tool  
  &emsp; [JSON](https://github.com/nlohmann/json)  

Profiling: `valgrind --tool=callgrind --dump-instr=yes -v --instr-atstart=no ./<binary> > tmp`
  
    
### 8. C#
    
Required only one public static void Main() in any public static class
To compile in Visual Studio, CSPROJ and SLN file needed

C# naming conventions  
	Notation
Class	PascalCase
Methods	PascalCase
Method Arguments	camelCase
Local Variables	camelCase
Use camel casing ("camelCasing") when naming private or internal fields, and prefix them with _.

    
### 9. CUDA

To install specific version `sudo apt-get install cuda-tookit-<version>`     
&emsp; Ex) `sudo apt-get install cuda-tookit-11-8`  
[CUDA C/C++ Basic](https://www.nvidia.com/docs/io/116711/sc11-cuda-c-basics.pdf)  
To compile `$ nvcc <code> -o <output>`     
&emsp; `$ nvcc test.cu -o test`  
TensorRT  
&emsp; [Installation](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html#installing-debian)   
&emsp;&emsp; ONNX conversion  
&emsp;&emsp;&emsp; [example](https://docs.nvidia.com/deeplearning/tensorrt/quick-start-guide/index.html#onnx-export)  

    
### 10. MatLab
    
Matrix dimension by size(<matrix>)
Going through matrix
[total_row, total_col] = size(Data_Time);
% Declare and define 2D matrix
filtered = zeros(total_row, total_col);  

for row = 1:total_row
    cur_filtered = bandpass(Data_Time(1, :), [low_cut_off high_cut_off], fs);
    filtered(row, :) = cur_filtered;  % Replace row
end

Indent possible for better readable and indent is three (not four nor two)
Semicolon prevent automatic printout in Terminal
Nested functions

 

Function definition on bottom! All functions I couldn’t believe…
Function in different file
n a separate file (ex, functionsContainer.m)  

classdef functionsContainer
   methods
      function res = func1(obj,a)
         res = a * 5; 
      end
      function res = func2(obj,x)
         res = x .^ 2;
      end
   end
end

Then, in your script create an object:

myObj = functionsContainer;

Finally, call whatever function you like:

res1 = myObj.func1(a);
res2 = myObj.func2(x);

Or 

function [fh1, fh2] = example328959
    fh1 = @func1;
    fh2 = @func2;
end

function y = func1(a)
    y = 5*a;
end

function z = func2(b)
    z = b.^2;
end

Use as:

[f1, f2] = example328959;
f1(2) % also 10
 

### 11. Groovy
    
FIle containing source code written in Groovy format, a programming language similar to Java; object-oriented programming language, which is helpful for designing applications and programs; easily integrates into the Java platform.
Groovy tests can be easily added to a Java system. In integrated development environments, Groovy’s syntax also provides support for running tests.
Also, there is Geb. Geb is a Groovy browser automation tool that creates E2E test scenarios. Even developers with little experience can create their own browser automation tests using this solution.
There are numbers of additional technical advantages that allow Groovy developers to be more productive:
•	When working with the Java code, developers have to define getters and setters methods for fields. As for Apache Groovy, getters and setters are generated automatically for class members.
•	Java doesn’t support variable substitution which is allowed by Groovy when quoted.
•	Groovy is a dynamic typing language, while Java is a statically typed language. Thus, with Groovy programming, developers can spend less time writing code.
•	When writing code in Java, developers must finish every statement with a semicolon. In Groovy, semicolons are optional.
•	Apache Groovy developers can be more productive because they don’t have to create large amounts of code, even for complex tasks.

    
### 12. Python
    
Installing specific Python version in Linux  
&emsp; [Using TAR file](https://tecadmin.net/install-python-3-8-ubuntu/)    
&emsp;&emsp; – it will replace representative one for example Python 3.8.0 will be in /usr/bin/python3.8  

Windows OS \\ in the file location like “C://media/storage”  
Linux / in file location like “\media\storage”  
Current folder of Python file: `os.path.dirname(os.path.realpath(__file__))`   
Directory and file  
    
    path, filename = os.path.split(full_path)  

    # directory only  
    print(os.path.dirname(full_path))  

File Extension
    
    import pathlib # Python 3.4 and above  

    print(pathlib.Path('yourPath.example').suffix) # '.example'  
    print(pathlib.Path("hello/foo.bar.tar.gz").suffixes) # ['.bar', '.tar', '.gz']  
    
File? 

    import os.path
    os.path.isfile(fname) 

Parent directory or last directory

    os.path.basename(os.path.normpath('/folderB/folderC/folderD/'))

or

    os.path.basename(os.path.normpath('/folderB/folderC/folderD'))
    'folderD'

Output  
    
    txt = "For only {price:.2f} dollars!"
    print(txt.format(price = 49))

Data Structure

  &emsp; Array

    xy = [[6.0, 0.5], [6.1, 1.0], [6.2, 1.5], [6.3, 2.0], [6.4, 2.5], [6.5, 3.0], [6.6, 3.5], [6.7, 4.0], [6.8, 4.5]]
    x,y = zip(*xy)
    x = (6.0, 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8)
    y = (0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5)

    flag = dict.fromkeys(<keys>, []) 

  &emsp;&emsp; list[\<start\>:\<stop\>:\<step\>], a[::-1], it starts from the end towards the first taking each element.   
  &emsp;&emsp; So it reverses a. This is applicable for lists/tuples as well.
    
    a = '1234'
    a[::-1]
    '4321'
    
    img = img[:, :, ::-1].transpose(2, 0, 1)  # BGR to RGB, to 3x416x416


  &emsp; Dictionary
    
    country = ["Malaysia", "Tokyo", "Russia"] 
    my_dic = { i: {} for i in country}
    
&emsp; * operator in Python for lists:  
&emsp;&emsp; Python \'\*\' operator for List Concatenation. Python's \'\*\' operator can be used to easily concatenate two lists in Python. The \'\*\' operator in Python basically unpacks the collection of items at the index arguments.   
    
&emsp; Pointer?     
&emsp;&emsp; `label, shaep self.sgment = zip (*cache.values())` at "cache" is Dictionary
    
Memory
    
&emsp; The Tensorflow sum() built-in only takes iteration and therefor would seem to gain the advantage of using generators in regards to memory profile.

&emsp; the Tensorflow add_n() function for tensor takes a list of tensors and seem to retain that data structure throughout handling based on it's requirement for shape comparison.

    In [29]: y = [1,2,3,4,5,6,7,8,9,10]  

    In [30]: y.__sizeof__()
    Out[30]: 120

    In [31]: x = iter(y)

    In [32]: x.__sizeof__()
    Out[32]: 32

Global Scope  
&emsp; A variable created in the main body of the Python code is a global variable and belongs to the global scope.
Global variables are available from within any scope, global and local.
Also, use the global keyword if you want to make a change to a global variable inside a function.
Naming Variables
If you operate with the same variable name inside and outside of a function, Python will treat them as two separate variables, one available in the global scope (outside the function) and one available in the local scope (inside the function):
x = 300
def myfunc():
  x = 200
  print(x)  
myfunc()  # 200
print(x)  # 300

snake case: build_docker_image
camel case: FileNotFoundException 

Variable defined? 

    try:
        variable
    except NameError:
        print ("well, it WASN'T defined after all!")
    else:
        print ("sure, it was defined.")

#### Class    

Setter, mutator, and getter, accessor, for private class variable  
```
class Label:
    def __init__(self, text, font):
        self._text = text
        self._font = font

    def get_text(self):
        return self._text

    def set_text(self, value):
        self._text = value

    def get_font(self):
        return self._font

    def set_font(self, value):
        self._font = value
```
    
Can we skip “self” variable?    
  &emsp; What if the instance method doesn’t need to access instance variables, can we skip the self variable in this case?  
  &emsp; Let’s find out with a simple example.  
```
class Dog: 
    def bark():
        print('Barking')
 
d = Dog()
print("Done")
```
  &emsp; If you will run the above code, there won’t be any error. But, we are not calling the bark() method. Let’s see what happens when we try to call the bark() method.  

```
d = Dog()
d.bark()
Python Class Method Without Self Error
Python instance method without self Error  
```

    &emsp; We are getting error as the bark() method accepts 0 argument but we provided 1. It’s because when we are calling d.bark(), the “d” instance is automatically passed as the first argument to the bark() instance method.  
  &emsp; But, if we access the bark() instance method (not object) through class reference then it will work fine. So, calling Dog.bark() will not cause any errors.  

How to call an instance method in the same class in Python   
  &emsp; Instance methods are functions built in to the class definition of an object and require an instance of that class to be called.       
  &emsp; Instance methods may call other methods in their definitions. For example, in a class that contains functions `f()` and `g()`, `g()` can call `f()`.       
  &emsp; Call the first function as a member function   
  &emsp; Functions defined by a class can be called within class definitions as instance methods using the self. prefix.  


    class c:
        def f(self):
            print("abc")

        def g(self):
            self.f()
            print("def")

    
Encapsulation  
  &emsp; Encapsulation example  
  &emsp; Python does not have the private keyword, unlike some other object oriented languages, but encapsulation can be done.  
  &emsp; Instead, it relies on the convention: a class variable that should not directly be accessed should be prefixed with an underscore. 

    class Robot(object):
       def __init__(self):
          self.a = 123
          self._b = 123
          self.__c = 123

    obj = Robot()
    print(obj.a)
    print(obj._b)
    print(obj.__c)


  &emsp; If you run the program you see:
```
123
123
Traceback (most recent call last):
  File "test.py", line 10, in &lt;module&gt;
    print(obj.__c)
AttributeError: 'Robot' object has no attribute '__c' 
```
  &emsp; So what’s with the underscores and error?  
  &emsp; A single underscore: Private variable, it should not be accessed directly. But nothing stops you from doing that (except convention).  
  &emsp; A double underscore: Private variable, harder to access but still possible.  

Inheritance    
  &emsp; Add the `__init__()` function to the Student class:  
```
class Student(Person):
  def __init__(self, fname, lname):
    #add properties etc. 
```
  &emsp; &emsp; When you add the `__init__()` function, the child class will no longer inherit the parent's `__init__()` function.  
  &emsp; &emsp; Note: The child's `__init__()` function overrides the inheritance of the parent's `__init__()` function. (like Virtual in C++)  

  &emsp; To keep the inheritance of the parent's `__init__()` function, add a call to the parent's `__init__()` function:  
```
class Student(Person):
  def __init__(self, fname, lname):
    Person.__init__(self, fname, lname) 
```
  &emsp; Now we have successfully added the `__init__()` function, and kept the inheritance of the parent class, and we are ready to add functionality in the `__init__()` function.  

  &emsp; Use the `super()` Function  
  &emsp; Python also has a `super()` function that will make the child class inherit all the methods and properties from its parent:  


    class Student(Person):
      def __init__(self, fname, lname):
        super().__init__(fname, lname) 

    
  &emsp; By using the `super()` function, you do not have to use the name of the parent element, it will automatically inherit the methods and properties from its parent.  
    
Threading   
    
&emsp; http://pymotw.com/2/threading/
    
#### Test Driven Development    
&emsp; Unit Test  
&emsp; unittest (built-in tool)     
  ```
  # in "basicTests.py" code
  import unittest

  # Basically use alot of "asswerEqual" function
  self.assertEqual(self.container.delete(3), True)
  self.assertRaises(Exception, self.container.get_median)

  # in "container.py" code
  class Container:
      # Way to "raise" (a runtime exception)
      def get_median(self) -> int:
          if len(self.group) == 0:
              raised = True
              self.assertFalse(raised, 'Exception raised')
  ```   
&emsp; Pytest tool: session > package > module > class > function [ref](https://docs.pytest.org/en/latest/how-to/fixtures.html#scope-sharing-fixtures-across-classes-modules-packages-or-session)   
Multiprocessing
&emsp; https://stackoverflow.com/a/18865028/5595995  
&emsp; Python can't pickle the closure, but all you really need is something that you can call that retains state. The __call__ method makes a class instance callable 

Debugging
        
    (Pdb) pdb.set_trace = lambda: None  # This replaces the set_trace() function!
    (Pdb) continue
    # No more breaks!


#### Decorator    

&emsp; Function calls function - not in C++


    def my_decorator(func):
        def wrapper():
            print("Something is happening before the function is called.")
            func()
            print("Something is happening after the function is called.")
        return wrapper

    def say_whee():
        print("Whee!")

    say_whee = my_decorator(say_whee)

Could be like

    def my_decorator(func):
        def wrapper():
            print("Something is happening before the function is called.")
            func()
            print("Something is happening after the function is called.")
        return wrapper

    @my_decorator
    def say_whee():
        print("Whee!")
    
Decorator with nested function

    def add_messages(func):
        def _add_messages():
            print("This is my first decorator")
            func()
            print("Bye!")
        return _add_messages


    @add_messages
    def greet():
        print("Hello, World!")


    >>> greet()
    This is my first decorator
    Hello, World!
    Bye!
    
Usage: Solution for 

Python 3.7 and above: use contextlib.nullcontext, specifically designed for this reason.
Before Python 3.7, the standard library does not offer a context manager specifically designed for these use cases, but there are some workarounds.
Since Python 3.4, contextlib.suppress can be used for that purpose in the first case, i.e. when there is no as clause:

A simple solution for Python 3.6 and below, including 2.7:
from contextlib import contextmanager

@contextmanager
def nullcontext(enter_result=None):
    yield enter_result

Usage in Class 
  &emsp; [dataclasses](https://docs.python.org/3.8/library/dataclasses.html#module-dataclasses)  
  &emsp; [Lib/dataclasses.py](https://github.com/python/cpython/tree/3.8/Lib/dataclasses.py)   

    @classmethod
    @staticmethod
    dataclasses — Data Classes  # Source code: Lib/dataclasses.py

This module provides a decorator and functions for automatically adding generated [special methods](https://docs.python.org/3.8/glossary.html#term-special-method) such as [`__init__()`](https://docs.python.org/3.8/reference/datamodel.html#object.__init__) and [`__repr__()`](https://docs.python.org/3.8/reference/datamodel.html#object.__repr__) to user-defined classes. It was originally described in [PEP 557](https://www.python.org/dev/peps/pep-0557).   
The member variables to use in these generated methods are defined using [PEP 526](https://www.python.org/dev/peps/pep-0526) type annotations. For example this code:
    
    from dataclasses import dataclass

    @dataclass
    class InventoryItem:
        """Class for keeping track of an item in inventory."""
        name: str
        unit_price: float
        quantity_on_hand: int = 0

        def total_cost(self) -> float:
            return self.unit_price * self.quantity_on_hand
    
Will add, among other things, a `__init__()` that looks like:

    def __init__(self, name: str, unit_price: float, quantity_on_hand: int = 0):
        self.name = name
        self.unit_price = unit_price
        self.quantity_on_hand = quantity_on_hand

Note that this method is automatically added to the class: it is not directly specified in the InventoryItem definition shown above.
New in version 3.7.

Are errors and warnings logged?  
    
    import logging
    LOG = logging.getLogger('VSR.Framework.TF')
    LOG.info("Model exported to {}/{}.".format(export_path, self.name))

&emsp; How to save log in file?   
    
    logname = "../Results/simple.log"
    logging.basicConfig(filename=logname,
        filemode='w',
        format='%(asctime)s,%(msecs)d %(name)s %(levelname)s %(message)s',
        datefmt='%H:%M:%S',
        level=logging.DEBUG)
    logging.info("Running Super Resolution")
    # Matched with VSR/Backend/TF/SuperResolution.py
    logger = logging.getLogger('VSR.Framework.TF')  

lambda arguments : expression `x = lambda a, b : a * b` and then `print(x(5, 6))`

Web framework using Python: [Flask](https://pythonbasics.org/what-is-flask-python/), [Django](https://djangocentral.com/create-a-hello-world-django-application/)  
 
    
### 14. Kafka

 
    
Step 1. Kafka with ZooKeeper
&emsp; Run the following commands in order to start all services in the correct order:

&emsp; # Start the ZooKeeper service
&emsp; `$ bin/zookeeper-server-start.sh config/zookeeper.properties`
&emsp; Open another terminal session and run:

&emsp; # Start the Kafka broker service
&emsp; `$ bin/kafka-server-start.sh config/server.properties
&emsp; Once all services have successfully launched, you will have a basic Kafka environment running and ready to use.

STEP 2: CREATE A TOPIC TO STORE YOUR EVENTS
Before you can write your first events, you must create a topic. Open another terminal session and run:

`$ bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092` 

we assume that Zookeeper is running default on localhost:2181 and Kafka on localhost:9092
	kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic numtest in Windows OS

STEP 4: WRITE SOME EVENTS INTO THE TOPIC
A Kafka client communicates with the Kafka brokers via the network for writing (or reading) events. Once received, the brokers will store the events in a durable and fault-tolerant manner for as long as you need—even forever.

Run the console producer client to write a few events into your topic. By default, each line you enter will result in a separate event being written to the topic.

$ bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092


This is my first event
This is my second event

You can stop the producer client with Ctrl-C at any time.

"ps aux | grep kafka" see if kafka properties are shown in the results


### 15. Java
    
Best editor: NetBeans

Class
    Types

How to call other file main function
    Calling main method outside of its class (Beginning Java forum at Coderanch)

How to run the code
1) Compile in Command Line Terminal (will generate CLASS file)
  > javac FirstJavaProgram.java
2) Execute  (you need CLASS file like FirstJavaProgram.class)
  > java FirstJavaProgram
    File name should be matched with class name   
 
 If you have JAR file
 > java -jar FirstJavaProgram.jar

File name should be matched with class name

When the class is declared in a package such as com.acme.example, then you must use the full classname including the package name in the java command; e.g. to execute ListUser.class file > java com.acme.example.ListUser

Project folder
   <project name>\src\main\java
   <project name>\src\test\java

Maven (Dependency Management System)
    Supported tool version  please using the groupId in pom.xml file.
Standard Directory Layout
Project Object Model: pom.xml
     Maven-jar-plugin and maven-dependency-plugin required 
Hello World
> mvn –version  // Checked Maven installation
> mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven/maven-archetype-quickstart -DinteractiveMode=false  // Build a project, pom.xml and App.java     will be generated the Java script will be src\main\java\com\mycompany\app folder
If there is an error of not Internet source of “quickstart” (The desired archetype does not exist (org.apache.maven.archetypes:maven/maven-archetype-quickstart:1.0), please try this:
> mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DinteractiveMode=false  

> cd my-app 
> mvn clean compile // Just compile - optional
> mvn package // Validate and compile
> java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App  // Execute App.class in target/classes/com/mycompay/app folder

Pom.xml file example
```       
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.test_mongodb.app</groupId>
  <artifactId>mongodb-app</artifactId>
  <packaging>jar</packaging>
  <version>1.0-SNAPSHOT</version>
  <name>mongodb-app</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <properties>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>

</project>
```
       
Compile individual file

Let’s use example of  simple app with 3 classes.

    com/company/Obj1.java
    com/company/Obj2.java
    com/company/inner/Obj3.java and if you want to compile only Obj3.java file  

    build in pom.xml

```       
      <build>
         <plugins>
            <plugin>
               <groupId>org.apache.maven.plugins</groupId>
               <artifactId>maven-compiler-plugin</artifactId>
               <version>2.0.2</version>
               <configuration>
                  <source>1.6</source>
                  <target>1.6</target>
                  <includes>
                     <include>com/company/inner/*.java</include>
                  </includes>
               </configuration>
            </plugin>
          </plugins>
        </build>  
```
       
Code line wrapping: break before the symbol for non-assignment operators or after the symbol for = and for ,.
Netbeans 
    Plug in Does anyone know how to fix this error to install Findbugs into Netbeans 8.2? - Stack Overflow

JAR to Java code such as CLASS, PROPERTIES, PNG, please consider JD-GUI 
MongoDB
Installation
In the Terminal $ mongod to check $ mongosh to enter
To printout Table
show dbs
use <db name> ex) use test
show collections
choose your collection and type the following to see all contents of that collection:
db.collectionName.find() ex) db.test.find()


Find : collectionName.find({ condition })

numtest> db.numtest.find()
[
  { _id: ObjectId("63f94ef5b0400b07cfcbfea5"), number: 0 },
.
.
.
  { _id: ObjectId("63f94ef5b0400b07cfcbfeb8"), number: 19 }
]
Type "it" for more
numtest> db.numtest.find({number: {$eq:10}})
[
  { _id: ObjectId("63f94ef5b0400b07cfcbfeaf"), number: 10 },
  { _id: ObjectId("63f94ef5b0400b07cfcc0297"), number: 10 },
  { _id: ObjectId("63fd58a6db278b9372f36256"), number: 10 }

       
### 16. SQL

  &emsp; Limited in one server, so NoSQL will be   
  &emsp; SQL will stay for while  
  &emsp; Good database index will speed processing time  
       
MySQL (mysql)  

Error  
   Acces denined [6]   
       You need to log into mysql and add new user with password  
       after this you need to log in with the user ID like  
       `$ mysql -u <user ID>`  
       or  
       `$ sudo mysql -u root -p`  


Import database       
    `$ mysql -u <user ID>`      
    ```
    mysql> SHOW DATABASES;      
        if your database not existed      
    mysql> CREATE DATABASE <database name>;     
    mysql> exit;      
    $ mysql -u <user ID> -p <database name> < <SQL file> [7]     
    ```

Create table using Shell:   
    
  <ul> 
  CREATE DATABASE movies;    
  USE movies;    
  CREATE TABLE movies(title VARCHAR(50) NOT NULL,genre VARCHAR(30) NOT NULL,director VARCHAR(60) NOT NULL,release_year INT NOT NULL,PRIMARY KEY(title));    
  INSERT INTO movie (title, releae_year, genre, director) VALUES ('The Fisher King', '1991', 'drama', 'Terry Gilliam');    
  SELECT * FROM movie;    
  </ul> 

See column:  
   
  <ul>  
  SELECT \<database>;  
  DESCRIBE \<table name>;   
  </ul> 

Conditional search  
  &emsp; SELECT * FROM Posts WHERE AnswerCount >= 3 AND PostTypeId = 1

Sort

  <ul> 
  SELECT statement... [WHERE condition | GROUP BY `field_name(s)` HAVING condition] ORDER BY `field_name(s)` [ASC | DESC]  
  Ex) SELECT * From Users WHERE DisplayName = ‘Cloud’ OREDER BY Reputation DESC   
      from Data Explorer in StackExchange   
  </ul>   

Inside    
Information is in mysql database, so don’t remove it

  <ul> 
  SELECT User, Host, Password FROM mysql.user;
  </ul> 
       
### 17. PostgreSQL
       
`sudo bash logged in root user`  
`su -c “psql” – postgres` enter postgres  
`\l` see all database and to exit press q key  
`SELECT datname FROM pg_database;` see all database  
`\c [database_name]` enter to see specific database  
`\dt` see table in database  
`exit` to exit the PostgreSQL   

       
### 18. Markdown Language
       
  &emsp; [syntax](https://www.markdownguide.org)
       
       
### 19. Markup Language
       
Extensible Markup Language, XML
    Comment: <!--comment--> but not recommended
JSON no comment allowed
GEOJSON no comment allowed

Package Management Tool
Bazel
Like CMake, it has built-in rules to build e.g. C, C++ or Java libraries and/or executables. As with CMake, you have to define your target name and declare your sources and dependencies. The biggest difference is that Bazel is way more explicit. You have to define every dependency, including the header files 
npm
Bazel can be classified as a tool in the "Java Build Tools" category, while npm is grouped under "Front End Package Manager". 

       
### 20. Docker
       
So please, learn Docker (tutorial will take you less than one hour) and run the commands from within the docker container. 
  &emsp; To see existing Docker Image: $ docker images  
  &emsp; [ref](https://stackoverflow.com/questions/30172605/how-do-i-get-into-a-docker-containers-shell)  
  &emsp; [ref](https://hub.docker.com/r/stereolabs/kalibr)  

  &emsp; Build Docker Image  
  &emsp; `$ docker build --tag <Image name> --file <Dockerfile> .`
  &emsp; `$ docker build --tag kalibr-lrf-second --file Dockerfile_Sam .`

  &emsp; List container (like stopped one)  
  &emsp; `$ docker ps -a`

  &emsp; Remove Image `$ docker image rm <ID>`
  &emsp; Image is being used by stopped container
  &emsp; `$ docker rm $(docker ps -q -a)`   
  &emsp; And then  
  &emsp; `$ docker image rm <ID>`
  &emsp; Check status including building `$ docker image inspect <ID>`


Avoid sudo  
  &emsp; (1)	Check if there is Docker group: `grep /etc/group -e "docker"`  
  &emsp; `grep /etc/group -e "sudo"`  
  &emsp; (2)	`sudo gpasswd -a $USER docker`  
  &emsp; (3)	Either do a newgrp docker or log out/in to activate the changes to groups.  
  &emsp; (4)	You can use `docker run hello-world`  

How to enter Docker container
$ docker exec -it <container ID> bash
    In the above command <container ID> is the name or ID of the target container 
    How to see Docker container ID: run a docker container and $ docker ps and use either the ID (a hexadecimal string displayed in the first column) or the name (displayed in the final column).

How to enter Docker Image
It's also worth noting that if the container is not running, but you'd like to run it to poke around you can run:
docker run -i -t --entrypoint /bin/bash <image ID>
    image ID is from docker image ls

Mount a host directory in a Docker container
```  
# Run a container using the `alpine` image, mount the `/tmp`
# directory from your host into the `/container/directory`
# directory in your container, and run the `ls` command to
# show the contents of that directory.
docker run \
    -v /tmp:/container/directory \
    alpine \
    ls /container/directory
```
How to copy Docker Image
You will need to save the Docker image as a tar file:

`$ docker save -o <path for generated tar file> <image name>`
Or 
`$ docker save -o <path for generated tar file> <repository:tag>`
For example
`$ docker save -o stereolabs_kalibr_kinetic.tar stereolabs/kalibr:kinetic`

Then copy your image to a new system with regular file transfer tools such as cp, scp or rsync (preferred for big files). After that you will have to load the image into Docker:

`$ docker load -i <path to image tar file>`
       
       
### PySpark
Schema (you could think as namespace) 
 
       
### Pillow
Rotation
       
    with Image.open("hopper.jpg") as im:
        im.rotate(45).show()

       
### MatplotLib  
3D plot  
  &emsp; [Example](https://matplotlib.org/2.0.2/mpl_toolkits/mplot3d/tutorial.html)  

       
### Documenting
File and Function Header Design Patterns   
(https://www.cs.utah.edu/~germain/PPS/Topics/commenting.html)  
Special character   
(https://www.alt-codes.net/)

YAML comment by #  
XML comment by <!--- --->  
JSON no special charater for comment (so "_comment" key is suggested)  
  &emsp; "_comment": "comment text goes here...",      
  &emsp;&emsp; [JSON file example](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)      
  &emsp;&emsp; To read local JSON file in Javascript code, local server needed (http-server)    
  &emsp;&emsp; with file location related to server running folder    
  &emsp;&emsp; Editor for JSON would be Vim since she highlights the syntax error.     
       

### Computer software   
Software integration   
•	Vertical integration, which integrates software based on the specific required functionality  
•	Star system integration, which interconnects one sub-system with the rest of a sub-system   
•	Enterprise Service Bus (ESB), where a custom-made sub-system is created which allows a variety of different systems to communicate with each other simultaneously   
•	Common data format integration is independent of applications so that all data is in one format and so doesn’t have to be converted into others depending on the application using it   
Code Testing   
Unit test: no dependency verified  
Mock objects are useful when you want to test interactions between a class under test and a particular interface.  
Design Pattern   
 

Creational pattern  
  &emsp; Singleton – Static Variable in C++ Class  
  &emsp; Factory Method – Virtual Class in C++  

Structural pattern   
  &emsp; Decorator  
 
Behavioral pattern
     State
     Template method
    Interator

Coding language choice
C can be used directly in-system programming, it is best to choose a language with garbage collection. – Linus Torvalds
Rust – 
Support the object-oriented programming paradigm - Bjarne Stroustrup about C++
Simula, which as the name implies is a language primarily designed for simulations
JavaScript can be used to build anything from mobile apps, web applications to even desktop applications.
Since Java was just too complicated and big for handling server-side tasks LiveScript was seen as a natural extension to Java for handling the client-side tasks. This was supposed to be a companion to Java which would take care of the heavy server-side tasks and LiveScript would make client-side validations easy. - Brendan Eich (then a developer at Netscape Navigator)

Coding tendency from my observation

&emsp; John Chauvin: inline function  
&emsp; Roman Sandler: own tool box  
&emsp; Peter: Object oriented  
&emsp; Sam Freidman:   
&emsp; Yue Chao:    
&emsp; Paul Aldana:   
&emsp; Trishana: flat code architecture  

&emsp; Andrew I have been programming since the early 80's. I have forgot tons of languages. Author has 1.3K answers and 3.1M answer views [5y](https://www.quora.com/How-many-lines-of-code-do-software-engineers-write-per-day-How-many-lines-of-good-code-would-be-reasonable/answer/Andrew-11538)   
&emsp;&emsp; He helps organizations update antiquated ETL patterns to more modern event-based data movement and enrichment patterns. (it looks like he is mentioning SQL script) 
&emsp;&emsp; Originally Answered: How many lines of code do Software Engineers write per day?
&emsp;&emsp; On a great day, I might write -15,000 lines. On an unusually terrible day, I might only write +1,500 lines.
&emsp;&emsp; I love refactoring and deleting bad code. So very rewarding. Mean person
&emsp;&emsp; If I added an unusually large quantity of code, it's probably because I was writing something terrible or something very simple and boring.
&emsp; I suspect on average I am somewhere between -15,000 and 1,500 lines of code.

       
### Easy to read code
       
Class naming: context + verb + how  
Nested loop depth max should be one.
&embp; Loop and conditional clause may fit on the screen
Function should be less than 10 lines or fit on screen?   
One function does one thing.   
Code total line max is 600. JavaScript would be longer from Trishana  

Spaghetti Code: How to Avoid It To avoid a tangle of inefficient spaghetti code, 
&emsp; programmers must:   
&emsp; Be diligent: First and foremost, diligence and attention to detail are key. A developer must be keenly focused on creating the best architecture for their project and must not rush the architecture. 
&emsp; Unit test often: By performing regular unit tests, you can reduce the likelihood that spaghetti code will occur. 
Double-check your programmers: An extra set of eyes can help, if you come across spaghetti code, address it immediately and ask that it be changed.   
&emsp; Use lightweight frameworks: In 2020, there are a number of lean, lightweight frameworks you can implement. By keeping the framework streamlined, you are setting yourself up for more simplified solutions. 
&emsp; Implement layers: In practice, layers help you correct spaghetti code more easily by addressing a single layer instead of an entire program.   

&emsp; Related Code Types There are a few related types of code you can review for additional learning: 
&emsp;&emsp; Ravioli code: This is the term for errors in object-oriented code that occur when code is easy to understand in a class but not in the context of the entire project. 
&emsp;&emsp; Lasagna code: This is a problem that can occur when you use layers to avoid spaghetti code and the layers are so interdependent on one another that a single break in a layer affects the whole project. 
&emsp;&emsp; Pizza code: If a code architecture is too flat, it’s called a pizza code

       
### Hard to read code

&emsp; Boolean value changed by random percentage  
&emsp; Parent class depend on child class  
&emsp; Similar class function with similar function name and variable  
&emsp;&emsp; Python nested function, [closure factory function](https://realpython.com/inner-functions-what-are-they-good-for/#retaining-state-with-inner-functions-closures)    
    
&emsp; Variable name with no clue  
&emsp; Numeric constant value like FM is 1   
&emsp; Need to read table (how to read table in the code)    
&emsp; Own random number generation  
&emsp; Silent crash  


### Batch File
Batch file is for Windows OS, and for the Linux, it is Bash file. 

Comment
@echo off
REM <comment> 

Parallel processing 
START “” <process 1>
START “” <process 2>
Bash File
Run a bash file $ ./<file name> 


