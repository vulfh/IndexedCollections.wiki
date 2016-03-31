##  Preliminaries 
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





