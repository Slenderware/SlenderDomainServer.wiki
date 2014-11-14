### findById
**Return type**: 	Entity Object

**Parameters**: 	int 

**Description**:	This function returns the entity from the database with the matching ID you passed as a parameter.  

### findAll
Return type: 	List<Entity Objects>

Parameters: 	none

Description:	This function returns a list of all the entities in the database table.

### persist
Return type: 	Entity Object

Parameters: 	Entity Object

Description:	This function persists the entity passed as a parameter into the database and returns the entity that was just persisted with its auto generated ID.

### merge
Return type: 	void

Parameters: 	Entity Object

Description:   	This function passes an entity as a parameter and updates that entity in the database. 

### remove
Return type: 	void

Parameters: 	Entity Object

Description:	This function removes the entity passed as a parameter from the database.

### removeById
Return type: 	void

Parameters: 	int 

Description:	This function removes the row from the database table that matches the ID passed as a parameter.

### count
Return type: 	int

Parameters: 	none

Description:	This function returns the number of rows/entities there are in the database table.

### getByPropertyName
Return type: 	Entity Object

Parameters: 	String name, String/int value

Description:	This overridden function allows you to search for an entity by a property/column name in the database table. It returns the entity retrieved from the database table that matches its property/column name with the value passed as an input parameter. 

### getEntitiesByProperName
Return type: 	List<Entity Objects>

Parameters: 	String name, String/int value

Description:	This overridden function allows you to search for entities by a property/column name in the database table. It returns a list of entity retrieved from the database table that matches its property/column name with the value passed as an input parameter. 
