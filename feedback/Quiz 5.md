# Quiz Question(s)

﻿### Before You Start

If Notepad++ is not open, [click here to go to MyApps](https://myapps.senecapolytechnic.ca/) and open **Notepad++**. Create a new file, type `// Quiz5.4` on the first line, and save it on your **Desktop** as `quiz5.cpp`.

**DO NOT copy and paste your answer into the quiz answer box.**

Write and save your answer in `quiz5.cpp`. When you are finished, attach the file to your answer using either of these methods.

- Drag `quiz5.cpp` from your Desktop and drop it into the answer area.
- Click the attachment icon and select `quiz5.cpp`.

**Attach only one file.**

### OOP244 Programming Quiz 5.4

The quiz has **50 points** and is worth **10 marks**. Complete all three sections in `quiz5.cpp`. Begin each answer with its section number as a C++ comment: `// Section 1`, `// Section 2`, or `// Section 3`.

Assume all necessary header files are already included. You do not need to write a `main()` function.

**Suggested timing:** Allow 25 minutes for Section 1, 10 minutes for Section 2, 5 minutes for Section 3, and 5 minutes to review and submit your work.

### Section 1 — A derived class with a resource (30 points)

A community theatre uses a `Performance` class to store information common to all performances. The following public members are already implemented, and the base class manages its own resources. **Do not write or copy the `Performance` class into your answer.**

```cpp
class Performance {
   // Private members are omitted.
public:
   Performance(unsigned short duration);
   Performance(const Performance& other);
   Performance& operator=(const Performance& other);
   virtual ~Performance();
};
```

Write a class named `StagePlay` that publicly inherits from `Performance`. A `StagePlay` owns a dynamically allocated C-string containing the playwright’s name. Store the address of this C-string in a private `char*` named `m_playwright`.

Implement the following public members.

1. **Constructor.** Receive the duration in minutes as an `unsigned short` and the playwright’s name, in that order. Initialize the base class with the duration and store a dynamically allocated copy of the name. Assume the supplied name is a valid, null-terminated C-string.
2. **Copy constructor.** Use the base class copy constructor to copy the `Performance` portion of the source object. Give the new object its own copy of the playwright’s name.
3. **Copy assignment operator.** Assign both the `Performance` portion and the playwright’s name. After assignment between two distinct objects, each object must own a separate copy of the name. Handle self-assignment, avoid memory leaks, and return the current object by reference so assignment can be cascaded.
4. **Destructor.** Release the memory owned by `StagePlay`.

### Section 2 — Read and display a rehearsal entry (12 points)

Write a stand-alone function named `showRehearsal` that receives an input stream and an output stream, in that order, and returns `void`.

**Read the entry (6 points).** The supplied input stream contains a rehearsal room number of type `unsigned short` followed immediately by a slash (`/`), the play title, and a newline. The title may contain spaces and is at most 60 characters long. Read the room number and store the complete title in a C-string. Assume the input is valid.

**Display the entry (6 points).** Write the room number to the supplied output stream, right-aligned in a field **five characters wide**, with hyphens (`-`) as the padding character. Follow the number with one space, the complete play title, and a newline. Use output stream member functions for formatting. Assume the stream starts with its default settings. You do not need to restore them afterward.

**Example input**

```text
24/The Last Train
```

**Expected output**

```text
---24 The Last Train
```

### Section 3 — Function template (8 points)

Write a stand-alone function template named `countDifferent`. Its first parameter is a read-only array whose element type is specified by the template parameter. Its second parameter is the number of elements as a `size_t`, and its third parameter is a target value of the same type as the array elements.

Return, as a `size_t`, the number of elements **different from** the target value. Count each qualifying array element, even if the same value appears more than once. If the number of elements is zero, return zero.

**Example use**

```cpp
int sceneLengths[] = { 10, 15, 10, 20, 15 };
size_t result = countDifferent(sceneLengths, 5, 10);  // result is 3
```

# Original Student Answer

File: Quiz 5_lrayan_attempt_2026-12-04-09-14-05_quiz5.cpp

````cpp
#include <iosteam>
#include <cstring>

class StagePlay : public Performance {
	char *m_playwright;
	
	StagePlay(unsigned short duration, const char *playwright) {
		this = Performance(duration);
		m_playwright = new char[strlen(playwright)];
	
		strcpy(m_playwright, playwright);
	}
	
	
	StagePlay(const StagePlay& other) {
		this = Performance(other);
		m_playwright = new char[strlen(other.m_playwright)];
		
		strcpy(m_playwright, other.m_playwright);
	}
	
	
	StagePlay& operator=(const StagePlay& other) {
		if (this != &other) {
			this = Performance(other);
			m_playwright = new char[strlen(other.m_playwright)];
			
			strcpy(m_playwright, other.m_playwright);
		}
			
		return *this;
	}
	
	
	~StagePlay() override {
		if (m_playwright) {
			delete [] m_playwright;
			
			m_playwright = nullptr;
		}
	}
}


void showRehearsal(const std::istream& istr, const ostream& ostr) {
	unsigned short duration = 0;
	char in[60 + 1] = {0};
	
	istr >> duration
	istr >> in;
	ostr << duration;
	ostr.right(5);
	ostr.fill("-");
	ostr << " " << in << std::endl;
}


template<typename T> {
	std::size_t countDifferent(const T *src, std::size_t n_elems, T target) {
		std::size_t diff = 0;
		
		for (std::size_t i = 0; i < n_elems; i++) {
			if (src[i] != target) diff++;
		}
		
		return diff;
	}
}

````

# Feedback

# Quiz 5

Student: Labeeb Rayan
Seneca User ID: lrayan
Assessment Version: Version 4
Points: **35**/50
Final Mark: **7.00**/10

## Marking

### Section 1 — A derived class with a resource (30 points) — Derived class and resource

* 3/3 Class named StagePlay: 1, public inheritance from Performance: 1, private char* named m_playwright: 1

### Section 1 — A derived class with a resource (30 points) — Constructor

* 1/2 Public constructor receives the duration as an unsigned short: 1, receives the playwright's name as a read-only C-string in the second position: 1
  - The parameter types are correct, but the constructor is private because public: is missing. The access error is deducted here once for the class.
* 0/2 Invokes the base constructor in the initializer list: 1, passes the supplied duration: 1
  - Use : Performance(duration) in the initializer list. Assigning to this does not initialize the base.
* 2/3 Allocates owned character storage: 1, provides room for the entire name and null terminator: 1, copies the supplied playwright's name: 1
  - Allocate strlen(playwright) + 1 characters so the terminator fits.

### Section 1 — A derived class with a resource (30 points) — Copy constructor

* 2/2 Declares a public copy constructor taking a StagePlay reference: 1, makes the source const: 1
* 0/2 Invokes the base copy constructor in the initializer list: 1, passes the source object: 1
  - Use : Performance(other) in the copy-constructor initializer list.
* 2/3 Allocates storage independent of the source: 1, provides room for the entire name and null terminator: 1, copies the playwright's name from the source: 1
  - The copy needs strlen(other.m_playwright) + 1 characters, including the terminator.

### Section 1 — A derived class with a resource (30 points) — Copy assignment operator

* 3/3 Declares a public member operator=: 1, returns StagePlay&: 1, receives the source by const StagePlay reference: 1
* 2/2 Handles self-assignment safely: 1, preserves the object's contents on self-assignment: 1
* 0/2 Invokes the base assignment operator on the current object: 1, passes the source object: 1
  - Use Performance::operator=(other). Assigning a temporary Performance to this does not assign the base portion.
* 1/3 Releases the destination's previous storage: 1, provides sufficient independent storage for the replacement: 1, leaves the destination holding a copy of the source playwright's name: 1
  - The string-copy operation earns 1 point. The old allocation is leaked, and the replacement lacks room for the null terminator.
* 1/1 Returns the current object on every path to support cascaded assignment: 1

### Section 1 — A derived class with a resource (30 points) — Destructor

* 2/2 Defines the derived class destructor: 1, releases m_playwright using array deletion: 1

### Section 2 — Read and display a rehearsal entry (12 points) — Read the entry (6 points)

* 1.5/2 Defines a stand-alone void function named showRehearsal: 1, receives the input stream by reference as its first parameter: 1
  - The stand-alone void function and input reference are present, but the input stream must be non-const so extraction can change it.
* 2/2 Reads the room number as an unsigned short from the supplied stream: 1, provides a C-string buffer for 60 characters plus the null terminator: 1
* 0/2 Consumes the slash: 1, reads the complete play title through the end of the line while preserving spaces: 1
  - Consume the slash and use getline; >> stops at spaces.

### Section 2 — Read and display a rehearsal entry (12 points) — Display the entry (6 points)

* 2.5/4 Receives the output stream by reference as the second parameter: 1, sets hyphen padding with a stream member function: 1, sets width 5 for the number with a stream member function: 1, writes the number right-aligned to the supplied stream: 1
  - The fill and number output are recognizable. The output stream must be non-const (0.5 reference credit), and right(5) does not set field width before the number.
* 2/2 Writes one space followed by the complete play title: 1, ends the rehearsal entry with a newline: 1

### Section 3 — Function template (8 points) — Function template and parameters

* 5/5 Declares a function template with a type parameter: 1, names the function countDifferent and returns size_t: 1, receives a read-only array of the template type: 1, receives the element count as size_t: 1, receives a target of the same template type: 1
* 1/1 Visits each supplied element exactly once and accesses none when size is zero: 1
* 1/1 Counts each occurrence of an element different from the target, including repeated qualifying values: 1
* 1/1 Initializes the count to zero and returns the accumulated result, including zero for an empty array: 1

Points: **35**/50
Final Mark: **7.00**/10

## Feedback

Labeeb, your template counting logic and self-assignment check are sound. Put the class members under public:, initialize the base in constructor initializer lists, and call the base assignment operator during assignment. Always reserve space for the string terminator and release old storage. Practise non-const stream references, getline, and setting width before output.

# Rubric

````cpp
//# 10
// OOP244 Quiz 5.4 — quiz5.cpp
// Section 1: 30 points | Section 2: 12 points | Section 3: 8 points
// Total: 50 rubric points. Each point is worth 0.20 marks.
// Accept equivalent implementations. If a student uses a helper for a deep copy,
// assess the helper and its call together wherever the operation is required.
// Assume the Performance class and all necessary headers are provided.

using namespace std;

// Section 1 — A derived class with a resource (30 points)

//+ Derived class and resource
class StagePlay : public Performance {
   char* m_playwright;
   //- 3 Class named StagePlay: 1, public inheritance from Performance: 1, private char* named m_playwright: 1

public:
   //+ Constructor
   StagePlay(unsigned short duration, const char* playwright)
      //- 2 Public constructor receives the duration as an unsigned short: 1, receives the playwright's name as a read-only C-string in the second position: 1
         //+
      : Performance(duration) {
      //- 2 Invokes the base constructor in the initializer list: 1, passes the supplied duration: 1
      //+
      m_playwright = new char[strlen(playwright) + 1];
      strcpy(m_playwright, playwright);
      //- 3 Allocates owned character storage: 1, provides room for the entire name and null terminator: 1, copies the supplied playwright's name: 1
   }

   //+ Copy constructor
   StagePlay(const StagePlay& other)
      //- 2 Declares a public copy constructor taking a StagePlay reference: 1, makes the source const: 1
         //+
      : Performance(other) {
      //- 2 Invokes the base copy constructor in the initializer list: 1, passes the source object: 1
      //+
      m_playwright = new char[strlen(other.m_playwright) + 1];
      strcpy(m_playwright, other.m_playwright);
      //- 3 Allocates storage independent of the source: 1, provides room for the entire name and null terminator: 1, copies the playwright's name from the source: 1
   }

   //+ Copy assignment operator
   StagePlay& operator=(const StagePlay& other) {
      //- 3 Declares a public member operator=: 1, returns StagePlay&: 1, receives the source by const StagePlay reference: 1
      //+
      if (this != &other) {
         //- 2 Handles self-assignment safely: 1, preserves the object's contents on self-assignment: 1
         //+
         Performance::operator=(other);
         //- 2 Invokes the base assignment operator on the current object: 1, passes the source object: 1
         //+
         char* replacement = new char[strlen(other.m_playwright) + 1];
         strcpy(replacement, other.m_playwright);
         delete[] m_playwright;
         m_playwright = replacement;
         //- 3 Releases the destination's previous storage: 1, provides sufficient independent storage for the replacement: 1, leaves the destination holding a copy of the source playwright's name: 1
      }
      //+
      return *this;
      //- 1 Returns the current object on every path to support cascaded assignment: 1
   }

   //+ Destructor
   ~StagePlay() {
      delete[] m_playwright;
      //- 2 Defines the derived class destructor: 1, releases m_playwright using array deletion: 1
   }
};

// Section 2 — Read and display a rehearsal entry (12 points)

//+ Read the entry (6 points)
void showRehearsal(istream& in, ostream& out) {
   //- 2 Defines a stand-alone void function named showRehearsal: 1, receives the input stream by reference as its first parameter: 1
   //+
   unsigned short roomNumber;
   char title[61];
   in >> roomNumber;
   //- 2 Reads the room number as an unsigned short from the supplied stream: 1, provides a C-string buffer for 60 characters plus the null terminator: 1
   //+
   in.ignore();
   in.getline(title, 61);
   //- 2 Consumes the slash: 1, reads the complete play title through the end of the line while preserving spaces: 1

   //+ Display the entry (6 points)
   out.fill('-');
   out.width(5);
   out << roomNumber;
   //- 4 Receives the output stream by reference as the second parameter: 1, sets hyphen padding with a stream member function: 1, sets width 5 for the number with a stream member function: 1, writes the number right-aligned to the supplied stream: 1
   // The default alignment satisfies the question. An explicit right-alignment setting is also valid.
   //+
   out << ' ' << title << '\n';
   //- 2 Writes one space followed by the complete play title: 1, ends the rehearsal entry with a newline: 1
}

// Section 3 — Function template (8 points)

//+ Function template and parameters
template <typename T>
size_t countDifferent(const T elements[], size_t size, T target) {
   //- 5 Declares a function template with a type parameter: 1, names the function countDifferent and returns size_t: 1, receives a read-only array of the template type: 1, receives the element count as size_t: 1, receives a target of the same template type: 1
   // Accept a target passed by value or by const reference.
   //+
   size_t count = 0;
   for (size_t i = 0; i < size; ++i) {
      //- 1 Visits each supplied element exactly once and accesses none when size is zero: 1
      //+
      if (elements[i] != target) {
         ++count;
      }
      //- 1 Counts each occurrence of an element different from the target, including repeated qualifying values: 1
   }
   //+
   return count;
   //- 1 Initializes the count to zero and returns the accumulated result, including zero for an empty array: 1
}

````
