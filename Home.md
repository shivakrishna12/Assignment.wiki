*****************************java Collection****************************************************

why Collection:-??
------------------------------

first initialize the variables like this

 int a=10;
String s="shiva"

when ever we need to initilaze more variables at the we use array
int[] array1=new int[3];///size must be decleard
int[] array1={10,20,30};


by using of array also we have some disadvantages to overcome these we have collection

what are the disadvantages by using arrays comapre with collections
-------------------------------------------------------------------------------------------------

1.in arrays we must declear size,its fixed not changed
2.only similar datatype variable are stored
3.In colletion we have so many pre-defined methods


java collections is a framefork,it provides the redemade architecture and also provide pre-defined method for simplify the program.

java collection is an interface it provides several interfaces and classes

interfaces in java collection:-
----------------------------------
1.Iteretor
2.collection
3.Deque
4.list
5.Queue
6.Set
7.sorted set
8.Map

classes in java:-
--------------------------
1.ArrayList
2.LinkedList
3.PriorityQueue
4.vector
5.stack
6.arraydeque
7.hash set
8.linked hashset
9.TreeSet
*************************************************************************************************************************************
isEmpty()---------check weather is data is available r not
                   if data is available----false
                   if data is not available-----true

add()------------add the elements to the given arrayList

indexOf()---------check position of value

remove()----remove the given value
  List extends random access,clonable,serializable:-
*************************************************************************************************************************************

Arraylist:-
----------------------------

Java ArrayList class uses a dynamic array for storing the elements.It extends AbstractList class and implements List interface.
Java ArrayList class can contain duplicate elements.
Java ArrayList class maintains insertion order.
Java ArrayList class is non synchronized.
***Java ArrayList allows random access because array works at the index basis.

**it is better for feteching the data comapre with linked list

***public class ArrayList<E> extends AbstractList<E>
                 implements List<E>, RandomAccess, Cloneable, java.io.Serializable
***serializable(marker Interface):- used to move  the elements to network
-----------------
**dupliCATES are allowed 
**insertion order is maintains
**heterogenous elements insertion is allowed(in collection only expect treeset and treemap ,every where we can insert heterogeonous elements)

**null insertion is allowed
**



   

Ex:-
----- 

import java.util.*;
  public  class ArrayList1{
public static void main(String []args){

scanner s=new Scanner(System.in);

ArrayList<String> al= new Arraylist<String>(); 
al.add("shivakrishna");
al.add("ramreddy");
al.add("prakash");
al.add("prasad");

Iterator i = al.iterator();                                                       for(String obj:al)  {
                                                                                                                                                                                   System.out.println(obj); }

while(i.hasNext()){

System.Out.println(i.next());

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Iterete the elements in two ways
1.by using Iterator interface
2.by using ListIterator interface
3.by using for-each loop
4.Enumareation


2.by using ListIterator interface::: Example
----------------------------------------------------------------------------------------------
Note::-----with out calling listItertor obj.hashNext() and obj.next()...........................we can not get the obj.hasprevious() and obj.previous  below examle with arrayList and LinkedList
---------
import java.util.ListIterator;
public class MyList {
	public static void main1(){
		ArrayList<String>  al=new ArrayList<String>();
		al.add("ccc1");
		al.add("dd2");
		al.add("hai");
		al.add("2jsa");
		al.add("mNOP");
	for(int i=0;i<al.size();i++){
		System.out.println(al.get(i));
	}

ListIterator<String> li=al.listIterator();
while(li.hasNext()){
System.out.println(li.next());
}
while(li.hasPrevious()){
	System.out.println(li.previous());
}
	}
	
	public static void main(String[] args) {
		MyList m=new MyList();
		
		
		LinkedList<String> ll=new LinkedList<String>();
		
		ll.add("hai");
		ll.add("dd2");
		ll.add("hai");
		ll.add("2jsa");
		ll.add("mNOP");
		ListIterator<String> lll=ll.listIterator();
		
		while(lll.hasPrevious()){
			System.out.println(lll.previous());
		}
		
		
	}
	
	
	

}



***Diff Enumareation and Iterator::
------------------------------------------------------------------------------------
http://javaconceptoftheday.com/differences-between-enumeration-vs-iterator-in-java/

1.enumareation and iterator both are interfaces belogs to java.util package
2.Iterator interface is introduced from JDK 1.2 where as Enumeration interface is there from JDK 1.0. so enumaration si legacy interface
3.Iterator methods------hasNext(),next(),remove()
4.enumareation methods------------hasMoreElements(),nextElement(),not availabe remove() in enumareation
5.Iterator is a fail-fast in nature. i.e it throws ConcurrentModificationException if a collection is modified while iterating other than it’s own remove() method. 
    Where as Enumeration is fail-safe in nature. It  doesn’t throw any exceptions if a collection is modified while iterating. 



class EnumExample1{  
public enum Season { WINTER, SPRING, SUMMER, FALL } 
public static void main(String[] args) {  
for (Season s : Season.values())  
System.out.println(s);  
}}  
output::
---------------
       WINTER
       SPRING
       SUMMER
       FALL

***for loop::
-----------------------------
for loop is mostly  commonly  used loop in java
if u know no.of iterations in advance for loop is best choice
for(intilization;condition;updation)
curly braces are optional,wihout curly braceswe can take only statement under for loop,which should not bedeclarative statement

for(int i=0;true;i++){

right
}

for(int i=0;i<10;i++);-----------right
for(int i=0;i<10;i++)-------------wrong
int x=10;
_____________________________________________________________________________________________________________________________________
Java LinkedList class:-
----------------------------------------------

1.Java LinkedList class uses doubly linked list to store the elements. It extends the AbstractList class and implements List and Deque interfaces.
2.Java LinkedList class can contain duplicate elements.
3.Java LinkedList class maintains insertion order.
4.Allow null insertion,0 also(Verified)

import java.util.*;  
public class TestCollection7{  
 public static void main(String args[]){  
   
  LinkedList<String> al=new LinkedList<String>();  
  al.add("Ravi");  
  al.add("Vijay");  
  al.add("Ravi");  
  al.add("Ajay");  
  
  Iterator<String> itr=al.iterator();  
  while(itr.hasNext()){  
   System.out.println(itr.next());  
  }  
 }  
}  


Difference between ArrayList and LinkedList:-
------------------------------------------------------------
ArrayList and LinkedList both implements List interface and maintains insertion order. Both are non synchronized classes.

But there are many differences between ArrayList and LinkedList classes that are given below.

ArrayList	                                                                                                              LinkedList
----------------------------------------                                                       ------------------------------------------------------------

1) ArrayList internally uses dynamic array to store the elements.	LinkedList internally uses doubly    linked list to store the elements.

2) Manipulation with ArrayList is slow 
because it internally uses array. 
If any element is removed from the array, 
all the bits are shifted in memory.	                           Manipulation with LinkedList is faster than  
ArrayList                                                                              because it uses doubly                                                                                                         

                                                                                            linked list so no bit shifting is                                                                               
                                                                                             required in memory.


3) ArrayList class can act as a list only 
because it implements List only.	                           LinkedList class can act as a list and 
                                                                                             queue both   because it implements List and 
                                                                                               Deque interfaces


4) ArrayList is better for storing and accessing data.	                         LinkedList is better for   manipulating data.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
vector and Stack:-(jdk1.0)
----------------------------
both are legency classes


**the underlying data strucuture for the vector is resizable array or growable array

*** Duplicate objects are allowed
***Insertion Order is preseved
**null isertion is possible
**heterogenous object are allowed
** vector class implements list,serializable,clonable and random access interfaces..

**ArrayList and vector implements RandomAccess interface..

**Vector object is always thread safe because it has methods mostly synchronized methods

   methods in Vector
  1.add(Object o)--from Collection(List)
2.add(int index, Object o)--from list

3.addElement(Object 0)----from vector


ForRemovng Objects:-
--------------------------
Remove(Object o)---from Collection
removeElement(Object o)---from Vector
remove(int index)---from List
RemoveElementAt(int index)--vector
clear()--Collection
removeAllElements()---vector

for Accessing elements:
------------------------
Object get(int index)----Collection
Object elementAt(int index)--Vector
firstElement()----Vector
lastElement()----Vector

***most of the methods present in  vector are synchronized.hence vector object is thread-safe
**bset choice if the frequent opreation is retrieval..
stack----------------------------------------



LIFO operation
1.It is a child class of vector.
2.it is specially designed class for   last in first out order(LIFO)
**Constructor of stack:-
---------------------------------
Stack s=new Stack();

***methods in Stack:-
----------------------------------
1.Object push(Object obj)
  for inserting an object to the   stack

2.Object pop()
  --to removes and returns top of the stack.


3.Object peak()

QUEUE------------------------------------FIFO operation


------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

set:-
--------------
set is used to store the multiple elements,duplicate elements are not allowed.

it is implements the  HashSet,LinkedHashSet,TreeSet


HashSet:-
------------------------

1.uses hashtable to store the elements.It extends AbstractSet class and implements Set interface.
2.contains unique elements only.
3.insertion order not preserved,the data not inserted orderly
4.allow null insertion,dublicate nulls are eliminated

Example of HashSet class:-
----------------------------------------------------------------------------------

import java.util.*;  
class TestCollection9{  
 public static void main(String args[]){  
   
  HashSet<String> al=new HashSet<String>();  
  al.add("Ravi");  
  al.add("Vijay");  
  al.add("Ravi");  
  al.add("Ajay");  
  
  Iterator<String> itr=al.iterator();  
  while(itr.hasNext()){  
   System.out.println(itr.next());  
  }  
 }  
}  

LinkedHashSet:-
------------------------
contains unique elements only like HashSet. It extends HashSet class and implements Set interface.
**maintains insertion order.
EXAMPLE:-
-------------------------------------------
import java.util.*;  
class TestCollection10{  
 public static void main(String args[]){  
   
  LinkedHashSet<String> al=new LinkedHashSet<String>();  
  al.add("Ravi");  
  al.add("Vijay");  
  al.add("Ravi");  
  al.add("Ajay");  
  
  Iterator<String> itr=al.iterator();  
  while(itr.hasNext()){  
   System.out.println(itr.next());  
  }  
 }  
}  



Difference between HashSet and LinkedHashSet:-
--------------------------------------------------

1.hashSet is not maintain insertion order but LSet maintains order





TREE SET:-
--------------------------------------------------
1.contains unique elements only like HashSet. The TreeSet class implements NavigableSet interface that implements the SortedSet interface.
2.maintains ascending order.
3.when insert null value ,it arise "NullPointerException"
EXAMPLE:-
-------------------------------------------------------------
import java.util.*;  
class TestCollection11{  
 public static void main(String args[]){  
   
  TreeSet<String> al=new TreeSet<String>();  
  al.add("Ravi");  
  al.add("Vijay");  
  al.add("Ravi");  
  al.add("Ajay");  
  al.add(null)---------->** ---nullpointerException
  
  Iterator<String> itr=al.iterator();  
  while(itr.hasNext()){  
   System.out.println(itr.next());  
  }  
 }  
}  
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


MAP:-
----------------------
A map contains values based on the key i.e. key and value pair.Each pair is known as an entry.Map contains only unique elements.
--> Map is not child interface of collection.
-->if you want represent a group of  objects as key value pairs then we should go for Map.

key       value

100       shiva
101       Durga
102       pavan
103       raju

-->both keys and values are objects only.
-->duplicate keys are not allowed ,but values can be duplicate.
-->Each key,value pair is called entry,hence Map is considered as Collection of entry objects.

Methods in java Map interface:-
------------------------------------------
public Object put(Object key, Object value):- is used to insert an entry in this map.
-------------------------------------------------------
if the key already present tahn old value will be replaced with new value, and returns old value.

        m.put(100,durga);
        m.put(101,shiva);
        m.put(100,ravi);---------------->returns durga


public void putAll(Map map): is used to insert the specified map in this map.
--------------------------------------
public Object remove(Object key):- is used to delete an entry for the specified key.
---------------------------------------------
public Object get(Object key): is used to return the value for the specified key.
----------------------------------------
public boolean containsKey(Object key): is used to search the specified key from this map.
-------------------------------------------------------
public boolean containsValue(Object value): is used to search the specified value from this map.
------------------------------------------------------
public Set keySet(): returns the Set view containing all the keys.
----------------------------

public boolean isEmpty();:--returns our hash map have elemnts or not
-----------------------------




Methods of Entry interface:-
--------------------------------------------------------------

public Object getKey(): is used to obtain key.
public Object getValue():is used to obtain value.
public Set entrySet(): returns the Set view containing all the keys and values.



Java HashMap class:-
---------------------------------------------------------------------------

A HashMap contains values based on the key. It implements the Map interface and extends AbstractMap class.
It contains only unique elements.
It may have one null key and multiple null values.
1

1.the underline data structure is hash table 
2.insertion order is preserved and it is based on hashcode of keys
3.duplicate keys are not allowed but values can be duplicated
4.heterogenous objects are allowed for both key and value
5.null is alowed for key(only once),null is allowed for values(multiple time)

6.hash map implements serilazible and clonable interfaces but not random access
7.hash map is best choice  if our frequent operation search operation

8.It maintains no order.


Example:-
-----------------------------------
import java.util.*;  
class TestCollection13{  
 public static void main(String args[]){  
   
  HashMap<Integer,String> hm=new HashMap<Integer,String>();  
  
  hm.put(100,"Amit");  
  hm.put(101,"Vijay");  
  hm.put(102,"Rahul");  
  
  for(Map.Entry m:hm.entrySet()){  
   System.out.println(m.getKey()+" "+m.getValue());  
  }  
 }  
}  


Example:-2
------------------
package collections;

import java.util.*;

public class HashMapNUll {




	public static void main(String []args){
		
		
		HashMap<Integer,String>  hs=new HashMap<Integer,String>();
		
		
		hs.put(100, "shiva");
		hs.put(101, "kumar");
		hs.put(102, "krishna");
		hs.put(100, "super");
		hs.put(null, "jagadhesh");
		hs.put(null, "kamal");
		hs.put(null, "saraiah");
		hs.put(1002, "nagarjuna");
		
		
		hs.put(1003, null);
		hs.put(1004,null);
		hs.put(1005, null);
		hs.put(1006, null);
		
		
		for(Map.Entry m:hs.entrySet()){
			
			
			
			System.out.println(m.getKey()+"    "+m.getValue());
		}
		
		String str=hs.get(102);  //get values based on key
		System.out.println(str);
		System.out.println(hs.isEmpty()); // is boolean type it check hashMap is empty or not
		
		
		System.out.println(hs.containsKey(100)); // boolean type
		System.out.println(hs.containsValue("kamal"));
		
		System.out.println(hs.get(null));


	}
}


****Java LinkedHashMap class:-
-------------------------------------------------------------------------------------------

A LinkedHashMap contains values based on the key. It implements the Map interface and extends HashMap class.
It contains only unique elements.
It may have one null key and multiple null values.
It is same as HashMap instead maintains insertion order.


*****HashTable and HashSet::-
--------------------------------------------------------

hashtable is synchronized and hash set is not synchronized
*************************************************************************************************************************************

12) What is the difference between Comparable and Comparator?


No.

Comparable                                                                           Comparator
-----------------------------------                                              -------------------------------------------
it is an interface                                                                 interfcae

 It is found in java.lang package.                                            it is found in java.util package. 
1) It is meant for default  natural sorting order                        It is meant for customized sorting order 
2) It provides one abstract method is compareTo().                        it provides two abstract methods compare(),equals() 
3) All wrapper classes and string class implemnts comparable      the only implemented class of comparetor is collator and                                                                                     rollbasecollator                              
4) If we implement Comparable interface, actual class is modified.          Actual class is not modified. 

*************************************************************************************************************************************
Comparator:-(telsuko learnig video)
---------------------------

-->Comaprator present in java.util package
--> Comparator has two methods 1.public int comapre(Object obj1,Object obj2)  2.public boolean equals(Object obj)

-->when ever we are implementing Comparator interface complusary we should provide implemenation only for comapre method and we not   required to provide implemetation for equals()  ,because it s already avaliable to our class from object class throw inheritence..

-->write a program to insert Integer Objects into the treeset where the sorting order is desending order...


class Sortbyname implements Comparator<Student>
{
    // Used for sorting in ascending order of
    // roll name
    public int compare(Student a, Student b)
    {
        return a.name.compareTo(b.name);
    }
}
 
// Driver class
class Main
{
    public static void main (String[] args)
    {
        ArrayList<Student> ar = new ArrayList<Student>();
        ar.add(new Student(111, "bbbb", "london"));
        ar.add(new Student(131, "aaaa", "nyc"));
        ar.add(new Student(121, "cccc", "jaipur"));

        Collections.sort(ar, new Sortbyname());
 
        System.out.println("\nSorted by name");
        for (int i=0; i<ar.size(); i++)
            System.out.println(ar.get(i));
    }
*************************************************************************************************************************************
HashMap	Hashtable
1) HashMap is non synchronized. It is not-thread safe and can't be shared between many threads without proper synchronization code.	Hashtable is synchronized. It is thread-safe and can be shared with many threads.
2) HashMap allows one null key and multiple null values.	Hashtable doesn't allow any null key or value.
3) HashMap is a new class introduced in JDK 1.2.	Hashtable is a legacy class.
4) HashMap is fast.	Hashtable is slow.
5) We can make the HashMap as synchronized by calling this code
Map m = Collections.synchronizedMap(hashMap);              Hashtable is internally synchronized and can't be unsynchronized.
6) HashMap is traversed by Iterator.	                               Hashtable is traversed by Enumerator and Iterator.
7) Iterator in HashMap is fail-fast.	                               Enumerator in Hashtable is not fail-fast.
8) HashMap inherits AbstractMap class.	               Hashtable inherits Dictionary class.






---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------diff btween hash map and concurrentHashmap?
diff btween hash map and hash table
====================================================================================================