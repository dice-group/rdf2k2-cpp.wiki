# RDF2K2 

The goal of rdf2k2 is to compress RDF files into a small but queryable file. 

The Idea behind rdf2k2 is to create adjacency matrices for each property and convert these matrices to k2 trees. 


## How does the compression work?

First rdf2k2 reads the RDF file and creates an HDT Dictionary on the fly. 
We now use the Dictionary indices to convert the graph. 

Each Node and Property will be now labled by the dictionary index instead of the actual label. 

As HDT uses indexes from 1 to N we can now use these indices to create our Adjecency matrices

### Create Adjacency matrices

We will create an adjacency matrix for each property p in the RDF Graph. 

The matrix is |S| x |O| dimensional, whereas S is the set of all subjects and O the set of all Objects.

Every Item is per default 0 and can be disregarded to save memory. 

We then look at all triples where the property is p. 
And add a 1 at the cell of the matrix represented by the triple (note that we can do that easily by using the dictionary indexes which now represents the subject and object)

Hence if we have the triple (Dog1, hasColor, Black) and the triple will be indexed  by the dictionary as (13, 7, 35), we set the cell at position (12, 34) in  the Matrix representing the property `hasColor` to 1. (Note that the dicitonary index starts at 1, thus we need to decrement the id by one to use it in the matrix)

After this step we'll have an adjacency matrix for each property where a value 1 in a cell represents a triple between the subject (repr. as the column Index) and the object (repr. as the row index) in the original graph.

### Create k2 trees


This step is slightly more complicated


TODO


### Store as bytes.

Now that we have a k2 tree representation for each matrix we can store each k2 tree using a DFS algorithm. (Note that we tried BFS as well, but the decompression is slower and more memory intense as using a DFS)

Note: Each Node inside our k2 tree is either 1 or 0 and each Node which is not a leaf node has 4 childs. 
However we declare each node by the values of their children (e.g. the Node represented by `1001` has a children at position 0 and 3.)

Now we walk through our k2 tree using a depth first search algorithm. 
We than concatenate the value of the visited nodes (each node represented by the values of their children) together.

An Example:

If we have the tree 

```
           .
   1       0 0       1
1 1 0 0   		   0 1 0 1 
```

we will get `1001` for the root node, then `1100` for the most left node and then `0101` for the most right node. 
The full serialization will then be `1001 1100 0101 0000`. 
Note the zero padding at the end as we work on Byte level.

The DFS goes through the tree from the left to the right and serializes the k2 tree as described in the example. 

Each tree will be stored in parallel and thus we add a the property ID before the serialized k2 tree. 

Hence we store 4 bytes representing the property ID and afterwards the serialized k2 tree. 

We simply concatenate each serialized k2 tree together and store it into a .k2 file additionally to the .k2.dict file representing the HDT Dictionary.


## How does the decompression work?


Here we explain how the decompression works in detail.


### Read bytes to paths to matrix

First thing to do is deserialize the k2 trees. For performance reasons we do not completely restore the k2 tree, but rather only look at one path in this tree at a time and directly store the Point inside the adjacency matrix. 

We first read the 4 bytes representing the property ID, then we read 1 byte representing the height of the tree. 
Then we stream all bytes until we finished our k2 tree.

As we know the height of the tree, we can simply reverese the DFS algorithm.

TODO


### Add Statement to the graph from the matrix

We now have each property matrix restored and can simply go through all points in the matrix and restore the original graph.

For simplicity we look at each matrix at once.
For each point in the matrix (set to 1) we know that this represents a triple in the graph. 
Hence, we now have the triple (s, p, o), whereas s is the column ID of the Point, p is the ID of our current matrix and o is the row ID of the Point. 

Now we do a simple lookup in our dictionary using 
```
subject = Dictionary.lookup(s+1) 
predicate = Dictionary.lookup(p+1) 
object = Dictionary.lookup(o+1) 
```

Be aware that we need to add the one, as the HDT Dictionary starts at 1. 

We now have the fully decompressed triple and can simply add it to the graph.

We do this for all points in all the matrices and will retrieve the original graph.

Now we have the full original graph and can store it to the disk again.