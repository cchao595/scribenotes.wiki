#Scribe notes copy
![](https://github.com/cchao595/scribenotes/blob/master/2.png)  
<br/>
"> ANY": Output sailor from S1 that has rating greater than people named Bobby. 
<br/>
"> ALL": Output sailor from S1 that has rating greater than **all** sailors named Bobby.
Equivalences- can find min or max of ratings of people named Bobby and compare to ratings in S1 to get > ANY and > ALL equivalences respectively. Good to try equivalences on Instabase. (Multinested queries may be on midterm)
<br/>
![](https://github.com/cchao595/scribenotes/blob/master/3.png)
<br/>
Find sailors where their ratings are greater then two and have made a reservation.  
What if want names instead of sids?
- sid is distinct, not unique.
- Syntactically does not work- reserves do not store the names.  <br/>
What if we replace **intersect** with **intersect all**?
- Intersect all includes duplicates, but for this example this will not change anything, We know sid are primary keys, so we know there won't be duplicates. <br/>
Similar trick for EXCEPT--> NOT IN
<br/>
![](https://github.com/cchao595/scribenotes/blob/master/4.png)
<br/>
Break query into smaller parts first. First, we take a look at Sailor 1.
<br/>
![](https://github.com/cchao595/scribenotes/blob/master/5a.png)
<br/>
Hint says that we can look at the negation of boats reserved by Sailor 1.
<br/>
![](https://github.com/cchao595/scribenotes/blob/master/6.png) 
<br/>
For each boat, we want only boats that have not been reserved by Sailor 1. Equivalent statement: Select the boats which have not been reserved by Sailor 1.
<br/>
![](https://github.com/cchao595/scribenotes/blob/master/7.png)
<br/>
Want to be able to express "All sailors without unreserved boats." Double negation is present in "without unreserved". To go from one sailor to all sailors, we take s.sid and s.name from Sailors. We use NOT EXISTS check if the query is true. 
<br/>
Alternatively, we can approach the problem the following way:  
![](https://github.com/cchao595/scribenotes/blob/master/8.png)
The general structure of nested query of a statement "noun verb noun":  
NOUN--> NOUN--> VERB  
ENTITY1--> ENTITY2--> RELATIONSHIP  
Check [Instabase](https://www.instabase.com/ewu/w4111-public/fs/Instabase%20Drive/Examples/sql.ipynb) to see the swap between Reserves and Boats and why the outputs are different.  




