##  Preliminaries 
Indexed dictionary is the first collection object in the indexed collections family.<br/>
The ordinary dictionary  or hashtable  usually satisfy software developer needs, but sometimes  there is a need to find stored item not only by  keys, but  by some additional property as well. It is just like in database where we have   a  key   by row and we index certain fields. For this purpose I propose to use the following in the dictionary .<br/>
Imagine you have a dictionary of persons, where  the key is person ID.  Assume an object has first name and last name.  There is no difficulties to fetch person by ID, but what if we want to search person by last name as well.  We have only two possibilities.  The first one is: each time we need to find a person by last name just run over the dictionary and look for specific last name.  The second one is to maintain an additional dictionary where we store some index the for original dictionary  last name. <br/>
The Indexed Dictionary allows you to use as regular dictionary on the one hand, and define index properties on the other.

<br/>
## Usage
Let’s go over the example with person  from above and will solve using Indexed Dictionary. Assume, we have a person object, which looks like:


    class Person
    {
       [Key]
       public int Id { get; set; }

        [Index]
        public string LastName { get; set; }

        [Index]
        public string FirstName { get; set; }

        public override string ToString()
        {
            return string.Format("{0} - {1},{2}", Id, LastName, FirstName);
        }
     }

**Key** - attribute defines a key property in the class. Indexed Dictionary will look for this attribute. In case it will not find it will raise an exception of NoKeyPropertyException.<br/>
**Index** - attribute defines a property which will used as index. It means, that the the is marked as a field, that the dictionary can queried by. There two types of indexes: Unique and not Unique. The only difference between them is, that ,surprisingly,  the values of unique property should be unique in the dictionary.<br/>
_**IMPORTANT**_<br/>
All the properties, which are marked either as Key or as Index must implement GetHashCode method, and it must return different hash codes for different values and identical hash codes for identical values.<br/><br/>
Now, let’s define the dictionary:<br/>



      IndexedDictionary<int,Person> people = new IndexedDictionary<int, Person>();

It pretty reminds the declaration of regular dictionary :<br/>
**int** -  type of key <br/>
**Person** - type of value <br/><br/>

## Add item
Now let’s add an item <br/>
_Step one:_ create a Person instance:<br/>

      Person p1 = new Person(){Id = 1,First = “ John”, LastName = “Johnson”}
_Step two:_ add the instance to dictionary:<br/>


        people.Add(p1);
We do not pass the key value explicitly, since the property **Id** of **Person** class had been marked as Key already.<br/>
Another way to add item to the dictionary is to use the indexer ([]).<br/>

      people[p1.Id]  = p1

## Fetching data
There are two different ways to fetch item from indexed dictionary.<br/>
_1 - using indexer_<br/>

    Person p = people[1];
_2 - using the GetByTemplate method_<br/>

     Person t = new Person(){Id = 1,FirstName = “John”};
     Person [] p  = people.GetByTemplate(t,LogicOperator.OR,true);
<br/>
Let’s go over the parameters of the method. The very first parameter is template according which we are going to select the <br/>items. Indexed dictionary takes into account properties which are marked either as Key or as Index. If I wanted <br/>to match items by indexed properties only, ignoring the key, I must provide the very last parameter  as false, <br/>otherwise it should be true. It is a default parameter and its default value is true.<br/>
The second parameter tells the dictionary how to perform matching of the items. <br/>
 **OR** - tells, that match of any of marked property of provided template will add item to result set<br/>
**AND** - tells, that only match of all marked properties of provided template will add item to result set<br/>
 **AND_IGNORE_NULLS** - just like and, but the template marked properties, which have nulls as values will be ignored during <br/>the matching process.<br/>
**NOT** - Items, which have at least one not identical marked property value will be added to the result set.<br/>
The third parameter tells dictionary either encounter key property in matching process or not. If value of this parameter is <br/>false, the key property will be ignored in the matching process. This default parameter and its default value is true.<br/>
## ForEach
The Indexed dictionary implements both IEnumerable and IEnumerator interfaces, so you definitely can perform iteration using foreach statement.

















