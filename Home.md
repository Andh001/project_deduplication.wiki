Data deduplication refers to a technique for eliminating <br /> 
redundant data in a data set. In the process of deduplication, <br /> 
extra copies of the same data are deleted, leaving only one copy <br /> 
to be stored. <br /> 
 <br /> 
Data is analysed to identify duplicate byte patterns to ensure the <br /> 
single instance of the duplicate part is considered and stored in <br /> 
the server <br /> 
 <br /> 
There are two levels of deduplication <br /> 
One is "File level deduplication", means that the whole file is compared to another <br /> 
to detect duplication, <br /> 
Example, <br /> 
	comparing two books. <br /> 
 <br /> 
This method is enfficient, <br /> 
Example, <br /> 
	Ram and Shyam have the same copy of the book of 50 pages.. <br /> 
	Ram has deposited his book in the library(means uploaded his data) <br /> 
	and Shyam cut 10 pages of the book and deposited it in the library. <br /> 
	Now for the library, those are totally different books, <br /> 
	library will store those 2 copies of books in the library.. <br /> 
	(Here library will store extra 40 pages..) <br /> 
	 <br /> 
to avoid this situation there is second type of duplication, <br /> 
"Block level deduplication" <br /> 
	In this, we are making blocks/chunking/splitting files in a fixed size, <br /> 
	and simply we are comparing them with existing blocks.. <br /> 
	like in above example.. <br /> 
	 <br /> 
	when ram submit his book in the library, the book will split with its pages <br /> 
	and stored into the library... <br /> 
	when Shyam submit his book in library, his book also will split in pages, <br /> 
	and will get stored into library, <br /> 
	Now library does not store extra 40 pages, <br /> 
	it will just keep a record of permissions of users.. <br /> 
	like ram can access the whole book. <br /> 
	and Shyam can access only 40 pages. <br /> 
 <br /> 
This whole idea is applied on files, <br /> 
the block size is 256KB <br /> 
and to keep duplication count of blocks(pages) we have implemented a  <br /> 
"In Memory Database" <br /> 
If we store our all data in databases such as MySQL, <br /> 
then it will have limited speed to access because all of the data is going to be store on HardDisk <br /> 
therefore to have faster access to data we have modified the Hash Table structure. <br /> 
 <br /> 
Hashtable is the array of addresses that stores only the addresses of first node of a linked list <br /> 
The hashtable stores actual checksum of a chunk <br /> 
and to store this information into hashtable, we reduced 256bit into 24bit  <br /> 
 <br /> 
Why 24 bit? <br /> 
checksum size is 256bit <br /> 
if we create an array of 2^256 then it will require 8 x 10^65 TBs of RAM and it is impossible (1 TB = 1024 GB) <br /> 
therefore we have reduced it into 24bit, now Hashtable will require only 128MB memory in RAM  <br /> 
(When there is only one node at each location of the array for 64bit OS) <br /> 
 <br /> 
 <br /> 
 <br /> 
