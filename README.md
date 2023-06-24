# Homework – Closed Hashing (Hash Tables with Arrays) 
Also known as “The Monster Hash”   
Brad Peterson – Weber State University 
 
Introduction:  
For this assignment, we want to implement an array-based hash table.  In this assignment, the key data type and 
the value data type will be a template.  Your responsibility is to support: 
 
• Arrays utilizing unique pointer arrays. No linked lists allowed.   
• The normal create/retrieve/exists/remove methods.   
 
## Class Overview:  

The HashTable class is as follows: 

//****************** 
//The HashTable class 
//****************** 
 
template <typename K, typename V> 

class HashTable { 

public: 

  HashTable(); 
  
  HashTable(const unsigned int customSlots); 
  
 
  void create(const K& key, const V& value); 
  
  V retrieve(const K& key) const; 
  
  V& operator[](const K& key); 
  
  bool exists(const K& key) const; 
  
  void remove(const K& key);
  
 
  void printTable() const; 
  
  unsigned int getNumSlots() { return numSlots; } 
  
  unsigned int getTotalCount() const; 
  
  unsigned int getWorstCluster() const; 
  
 
private: 

 
  unsigned int hash(const K& key) const; 
  
 
  unique_ptr<pair<K, V>[]> keyValueArr; 
  
  unique_ptr<int[]> statusArr; 
  
  unsigned int numSlots{ 20 }; 
  
  unsigned int numSlotsUsed{ 0 };
  
}; 
 
 
Most of the public constructors, copy semantics, move semantics, and other methods are described later in this 
document.  The last four public methods (getTable, getNumSlots, getTotalCount, getWorstCluster) are provided. 
 
The private members are as follows: 
 
• The hash function:   

The hashing algorithm is below.  The logic is such that a call to hash(key) returns the bucket slot/index: 

template <typename K, typename V> 

unsigned int HashTable<K, V>::hash(const K& key) const { 

  return std::hash<K>{}(key) % numSlots; 

  }

 The keyValueArr: 
 
This looks complicated at first. It’s an array of pairs. Each pair contains 1 key and 1 value.  This assignment 
is organized so that the keys and values are together, as it will help greatly later during the resizing process. 
 
The key and value array holds keys (type K), and values (type V).  Using this array is straightforward. A pair 
object has two data members, a first and a second.  For example, to access the key at index 5, the code 
would be: 

 cout << keyValueArr[5].first; 
 
To access the value at index 5, the code would be: 

 cout << keyValueArr[5].second; 
 
Similarly, to add a new key and value to an item at index 5, use: 

 this->keyValueArr[5].first = key; 
 
this->keyValueArr[5].second = value; 
 
If copying a key and moving a value at index 5, use: 

 this->keyValueArr[5].first = key; 
 
this->keyValueArr[5].second = std::move(value); 
 
• The statusArr: 
 
The status array holds a 0 if the slot is empty and has never been used, a 1 if the slot is currently in use, and 
a -1 if the slot was in use but removed.  Note that it is not initialized to all 0s when the array is made, that 
must be done via a loop. 
 
 
• numSlots: Holds the capacity of the array. Initialized to 20.  
 
• numSlotsUsed: Holds the number of slots with a status of 1.  
 
 
The public members are as follows:  
 
• Default constructor:  Allocate the two arrays.  Note that these are unique pointers.  Us make_unique. An 
example with the statusArr:  

 this->keyValueArr = make_unique<pair<K, V>[]>(numSlots); 
 
Repeat similarly for the status array. 
 
Set all the status array elements to zero using a simple for loop.   
 
• The overloaded constructor:  Similar to the default constructor, except the arrays are sized to the 
customSlots size. Also set the numSlots variable. 
 
• The create() method:  Hash the key using the hash function. Starting at the index indicated by the hash 
value, look for the first open slot (a slot that is 0 or -1).  Use linear probing to find the slot. 
 
When an open slot is found (a slot that is 0 or -1), insert the key and value into the keyValueArr at that 
index.  Note that the key is in the pair’s first, and the value is in the pair’s second.  Set the status to 1 at that 
index.   
 
• The exists() method:  Hash the key obtaining an index.  Then starting at that index, search through the 
statusArr.  If it's a 1, see if the key matches.  If so, return true.  If not, keep searching.  If it’s a -1, keep 
searching.  If it’s a 0, then the item doesn't exist, so return false. 
 
• The remove() method: This is largely the same as the exists() method.  The difference being that instead of 
returning true, instead set the statusArray to -1 and return.  
 
• The retrieve() method: This is largely the same as the exists() method.  The difference being that instead of 
returning true, instead return the value at that index and return.   If it isn’t found throw a std::logic_error. 
 
• The operator[]() method: This is largely the same as the retrieve() method, it just doesn’t allow for a copy 
of the data anywhere. 
  
 
 ### Other notes: 
 
This assignment comments out the tests so the code can compile. Comment in tests one at a time, implementing 
only the methods required for the that test. Do not attempt to complete all methods at once. 
 
This assignment also has you implement much more from scratch. Most of the HashTable structure isn’t in the 
code and must be typed.   
 
This assignment is often regarded as the most difficult of the semester, simply due to many interacting parts. 
Please start early and reach out for help. 

== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

# start prompt

Closed Hashing (Hash Tables with Arrays). implement an array-based hash table. the key data type and 
the value data type will be a template.  Your responsibility is to support: 
 
• Arrays utilizing unique pointer arrays. No linked lists allowed.   
• The normal create/retrieve/exists/remove methods.   
 
## Class Overview:  

The HashTable class is as follows: 

//****************** 
//The HashTable class 
//****************** 
 
template <typename K, typename V> 

class HashTable { 

public: 

  HashTable(); 
  
  HashTable(const unsigned int customSlots); 
  
 
  void create(const K& key, const V& value); 
  
  V retrieve(const K& key) const; 
  
  V& operator[](const K& key); 
  
  bool exists(const K& key) const; 
  
  void remove(const K& key);
  
 
  void printTable() const; 
  
  unsigned int getNumSlots() { return numSlots; } 
  
  unsigned int getTotalCount() const; 
  
  unsigned int getWorstCluster() const; 
  
 
private: 

 
  unsigned int hash(const K& key) const; 
  
 
  unique_ptr<pair<K, V>[]> keyValueArr; 
  
  unique_ptr<int[]> statusArr; 
  
  unsigned int numSlots{ 20 }; 
  
  unsigned int numSlotsUsed{ 0 };
  
}; 
 
 
Most of the public constructors, copy semantics, move semantics, and other methods are described later in this 
document.  The last four public methods (getTable, getNumSlots, getTotalCount, getWorstCluster) are provided. 
 
The private members are as follows: 
 
• The hash function:   

The hashing algorithm is below.  The logic is such that a call to hash(key) returns the bucket slot/index: 

template <typename K, typename V> 

unsigned int HashTable<K, V>::hash(const K& key) const { 

  return std::hash<K>{}(key) % numSlots; 

  }

 The keyValueArr: 
 
This looks complicated at first. It’s an array of pairs. Each pair contains 1 key and 1 value.  This document 
is organized so that the keys and values are together, as it will help greatly later during the resizing process. The key and value array holds keys (type K), and values (type V).  Using this array is straightforward. A pair 
object has two data members, a first and a second.  For example, to access the key at index 5, the code 
would be: 

 cout << keyValueArr[5].first; 
 
To access the value at index 5, the code would be: 

 cout << keyValueArr[5].second; 
 
Similarly, to add a new key and value to an item at index 5, use: 

 this->keyValueArr[5].first = key; 
 
this->keyValueArr[5].second = value; 
 
If copying a key and moving a value at index 5, use: 

 this->keyValueArr[5].first = key; 
 
this->keyValueArr[5].second = std::move(value); 
 
• The statusArr: 
 
The status array holds a 0 if the slot is empty and has never been used, a 1 if the slot is currently in use, and 
a -1 if the slot was in use but removed.  Note that it is not initialized to all 0s when the array is made, that 
must be done via a loop. 
 
 
• numSlots: Holds the capacity of the array. Initialized to 20.  
 
• numSlotsUsed: Holds the number of slots with a status of 1.  
 
 
The public members are as follows:  
 
• Default constructor:  Allocate the two arrays.  Note that these are unique pointers.  Us make_unique. An 
example with the statusArr:  

 this->keyValueArr = make_unique<pair<K, V>[]>(numSlots); 
 
Repeat similarly for the status array. 
 
Set all the status array elements to zero using a simple for loop.   
 
• The overloaded constructor:  Similar to the default constructor, except the arrays are sized to the 
customSlots size. Also set the numSlots variable. 
 
• The create() method:  Hash the key using the hash function. Starting at the index indicated by the hash 
value, look for the first open slot (a slot that is 0 or -1).  Use linear probing to find the slot. 
 
When an open slot is found (a slot that is 0 or -1), insert the key and value into the keyValueArr at that 
index.  Note that the key is in the pair’s first, and the value is in the pair’s second.  Set the status to 1 at that 
index.   
 
• The exists() method:  Hash the key obtaining an index.  Then starting at that index, search through the 
statusArr.  If it's a 1, see if the key matches.  If so, return true.  If not, keep searching.  If it’s a -1, keep 
searching.  If it’s a 0, then the item doesn't exist, so return false. 
 
• The remove() method: This is largely the same as the exists() method.  The difference being that instead of 
returning true, instead set the statusArray to -1 and return.  
 
• The retrieve() method: This is largely the same as the exists() method.  The difference being that instead of 
returning true, instead return the value at that index and return.   If it isn’t found throw a std::logic_error. 
 
• The operator[]() method: This is largely the same as the retrieve() method, it just doesn’t allow for a copy 
of the data anywhere. show me the code. here's what i've got so far: #include <iostream>    // For input/output stream
#include <memory>      // For unique pointer tools
#include <functional>  // For the STL hash function
#include <string>     
#include <iomanip>     // Used for setting width in printTable()
#include <sstream>     // For stringstream, to help cast ints to strings
#include <stdexcept>   // For throwing a std::logic_error
#include <cmath>       // For sqrt() i added this line of code

using std::cout;
using std::cin;
using std::endl;
using std::unique_ptr;
using std::make_unique;
using std::hash;
using std::string;
using std::pair;
using std::stringstream;
using std::logic_error;
using std::sqrt;

template <typename K, typename V>
class HashTable {
public:
  HashTable();                                // TODO
  HashTable(const unsigned int customSlots);  // TODO

  void create(const K& key, const V& value);  // TODO
  V retrieve(const K& key) const;             // TODO
  V& operator[](const K& key);                // TODO
  bool exists(const K& key) const;            // TODO
  void remove(const K& key);                  // TODO

  void printTable() const;
  unsigned int getNumSlots() { return numSlots; }
  unsigned int getTotalCount() const;
  unsigned int getWorstCluster() const;

private:

  unique_ptr<pair<K, V>[]> keyValueArr;
  unique_ptr<int[]> statusArr;

  unsigned int hash(const K& key) const;
  unsigned int numSlots{ 20 };
  unsigned int numSlotsUsed{ 0 };
};

template <typename K, typename V>
void HashTable<K, V>::printTable() const {
  for (unsigned int i = 0; i < numSlots; i++) {
    std::stringstream sstr;
    sstr << "[" << i << "]";
    cout << std::setw(12) << sstr.str() << " ";
  }
  cout << endl;
  for (unsigned int i = 0; i < numSlots; i++) {
    cout << std::setw(12) << keyValueArr[i].first << "|";
  }
  cout << endl;
  for (unsigned int i = 0; i < numSlots; i++) {
    cout << std::setw(12) << keyValueArr[i].second << "|";
  }
  cout << endl;
  for (unsigned int i = 0; i < numSlots; i++) {
    cout << std::setw(12) << statusArr[i] << "|";
  }
  cout << endl;
}


template <typename K, typename V>
unsigned int HashTable<K, V>::getTotalCount() const {
  unsigned int count = 0;
  for (unsigned int i = 0; i < numSlots; i++) {
    if (statusArr[i] == 1) {
      count++;
    }
  }
  return count;
}

template <typename K, typename V>
unsigned int HashTable<K, V>::getWorstCluster() const {
  unsigned int clusterCount = 0;
  unsigned int maxCluster = 0;
  for (unsigned int i = 0; i < numSlots; i++) {
    if (statusArr[i] == 1) {
      clusterCount++;
    }
    else {
      if (clusterCount > maxCluster) {
        maxCluster = clusterCount;
        clusterCount = 0;
      }
    }
  }
  if (clusterCount > maxCluster) {
    maxCluster = clusterCount;
  }
  return maxCluster;
}

// my code starts below this line
template <typename K, typename V>
HashTable<K, V>::HashTable() {
  keyValueArr = make_unique<pair<K, V>[]>(numSlots);
  statusArr = make_unique<int[]>(numSlots);

  for (unsigned int i = 0; i < numSlots; i++) {
    statusArr[i] = 0; // Set all status array elements to zero
  }
}

template <typename K, typename V>
HashTable<K, V>::HashTable(const unsigned int customSlots) : numSlots(customSlots) {
  keyValueArr = make_unique<pair<K, V>[]>(numSlots);
  statusArr = make_unique<int[]>(numSlots);

  for (unsigned int i = 0; i < numSlots; i++) {
    statusArr[i] = 0; // Set all status array elements to zero
  }
}

template <typename K, typename V>
void HashTable<K, V>::create(const K& key, const V& value) {
  unsigned int index = hash(key);

  while (statusArr[index] == 1) {
    index = (index + 1) % numSlots; // Linear probing to find an open slot
  }

  keyValueArr[index].first = key;
  keyValueArr[index].second = value;
  statusArr[index] = 1; // Mark the slot as used
  numSlotsUsed++;
}

template <typename K, typename V>
V HashTable<K, V>::retrieve(const K& key) const {
  unsigned int index = hash(key);

  while (statusArr[index] != 0) {
    if (statusArr[index] == 1 && keyValueArr[index].first == key) {
      return keyValueArr[index].second;
    }
    index = (index + 1) % numSlots; // Linear probing to search for the key
  }

  throw logic_error("Key not found in hash table.");
}

template <typename K, typename V>
V& HashTable<K, V>::operator[](const K& key) {
  unsigned int index = hash(key);

  while (statusArr[index] != 0) {
    if (statusArr[index] == 1 && keyValueArr[index].first == key) {
      return keyValueArr[index].second;
    }
    index = (index + 1) % numSlots; // Linear probing to search for the key
  }

  create(key, V{}); // Create a new key-value pair with a default-constructed value
  return keyValueArr[index].second;
}

template <typename K, typename V>
bool HashTable<K, V>::exists(const K& key) const {
  unsigned int index = hash(key);

  while (statusArr[index] != 0) {
    if (statusArr[index] == 1 && keyValueArr[index].first == key) {
      return true;
    }
    index = (index + 1) % numSlots; // Linear probing to search for the key
  }

  return false;
}

template <typename K, typename V>
void HashTable<K, V>::remove(const K& key) {
  unsigned int index = hash(key);

  while (statusArr[index] != 0) {
    if (statusArr[index] == 1 && keyValueArr[index].first == key) {
      statusArr[index] = -1; // Mark the slot as removed
      numSlotsUsed--;
      return;
    }
    index = (index + 1) % numSlots; // Linear probing to search for the key
  }
}

