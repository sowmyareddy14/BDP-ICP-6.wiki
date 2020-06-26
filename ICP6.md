Welcome to the BDP-ICP-6 wiki!

#  This Icp is about solr and executing queries in solr 

## (1)  Film Dataset:

### Creating and editing schema Config :

	        solrctl instancedir --generate /tmp/films

		cd /tmp/films/conf

		gedit /tmp/films/conf/schema.xml

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/films-schema-xml.PNG)


### Creating Collection for films dataset :

		solrctl instancedir --create films /tmp/films

		solrctl collection --create films


![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/films-creation.PNG)


##  Queries on film dataset:

### (1) KeyWord Matching - name "15 Park Avenue" ( displays names with "15 Park Avenue" )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/word-matching-query.PNG)

### (2) Wildcard matching - ?ark ( displays names that matches word with "ark")

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/films-wildcard-matching.PNG)

### (3) Proximity matching - name : "Dancer dark"~2 (displays names with name Dancer and dark seperated by 2 words)

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/films-proximity-matching.PNG)

### (4) Range searches - initial_release_date: [2003-01-01 TO 2004-01-01] (displays initial_release_date ranging between specified range values)

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/fils-range.PNG)

### (5) Fuzzy logic - name : water~ ( displays the names macthing with the characters specified)

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/films-fuzzy-logic.PNG)

## (2) Books Dataset:

### Creating and editing schema Config :

	       solrctl instancedir --generate /tmp/books

		cd /tmp/books/conf

		gedit /tmp/books/conf/schema.xml

### Creating Collection for books dataset :

		solrctl instancedir --create books /tmp/books

		solrctl collection --create books

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-creation.PNG)

## Queries on books dataset:

### (1) Genre Matching - genre_s : "fantasy" ( displays genres with fantasy )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-query.PNG)

### (2) Price range matching query - price : [1 TO 6] (displays price ranging between 1 and 6 )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-range-query.PNG)

### (3) author matching - author : "Glen Cook" ( displays author matching Glen Cook )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-query-2.PNG)

### (4) Facet Query - Keeping price range : price : [1 TO 6] and facet field as instock ( it displays the count of instock in result )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-facet.PNG)

### (5) Logical Operation - instock : "true" AND price : [1 TO 6] ( displays data where instock is true and price ranges between 1 to 6 )

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-logical-query.PNG)

### (6) Displaying only specific fields - instock : "true" and selecting authour in fl field. ( it displays only author fields where instock is true)

![](https://github.com/sowmyareddy14/BDP-ICP-6/blob/master/Documentation/books-specific%20filed-query.PNG)
