# Homework – Closed Hashing (Hash Tables with Arrays) 
Also known as “The Monster Hash”   Brad Peterson – Weber State University 
 
Introduction:  
For this assignment, we want to implement an array-based hash table.  In this assignment, the key data type and 
the value data type will be a template.  Your responsibility is to support: 
 
• Arrays utilizing unique pointer arrays. No linked lists allowed.   
• The normal create/retrieve/exists/remove methods.   
 
Class Overview:  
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
