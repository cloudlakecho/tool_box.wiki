# 1. Class

## 1.1 Friend

```
// keyword_protected.cpp
// compile with: /EHsc
#include <iostream>

using namespace std;
class X {
public:
   void setProtMemb( int i ) { m_protMemb = i; }
   void Display() { cout << m_protMemb << endl; }
protected:
   int  m_protMemb;
   void Protfunc() { cout << "\nAccess allowed\n"; }
} x;

class Y : public X {
public:
   void useProtfunc() { Protfunc(); }
} y;

int main() {
   // x.m_protMemb;         error, m_protMemb is protected
   x.setProtMemb( 0 );   // OK, uses public access function
   x.Display();
   y.setProtMemb( 5 );   // OK, uses public access function
   y.Display();
   // x.Protfunc();         error, Protfunc() is protected
   y.useProtfunc();      // OK, uses public access function
                         // in the derived class
}
```   
  &emsp; From [friend C++ by Microsoft](https://learn.microsoft.com/en-us/cpp/cpp/protected-cpp?view=msvc-170)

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


# 2. Priority Queue

  <ul>

  template <class T, class Container = vector<T>,  class Compare = less<typename Container::value_type> > class priority_queue;  
  Priority queues are a type of container adaptors, specifically designed such that its first element is always the greatest of the elements it contains, according to some strict weak ordering criterion.  
  [ref](https://cplusplus.com/reference/queue/priority_queue/#google_vignette)  

  ```
  struct compare_by_first {
	//constexpr bool operator() (pair<int,int> const &a, pair<int,int> const &b) const noexcpt /* constexpr and noexcpt in C++ 11 */ {
	//	return a.first < b.first;
	//}

	bool operator() (pair<int,int> const &a, pair<int,int> const &b) const {
		return (a.first < b.first);
	}
  };
  
  priority_queue< pair<int,int>, vector<pair<int,int>>, compare_by_first > pq;
  ```

  </ul>


# 11. Time Consuming Code Modification

  <ul>
  
  same file name under different folders   
  `extern` with no "CMakeLists.txt"

  </ul>