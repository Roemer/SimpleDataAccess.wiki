# Overview #
This is a quick guide on how to use SDA in PHP.

# Setup #
The whole thing is just one file. Just download the library from the downloads, put it somewhere on your server and include this file where you need it.

# Connection Setup #
To setup the Connection to your database just call this line of code with your values before using anything from the **SDAEntityHandler**.
```php
SDAConnectionProvider::SetDatabase('dbuser', 'dbpassword', 'dbname');
```

# Entity Generation #
Create one class for each of your entities. Be sure to extend your class from **SDAEntityBase**. Also make sure to create the mappings and initialize it at the end of your class.
The mapping is quite simple, just create an instance of **SDAMappingInfo** and add the fields with **AddField**, which has 5 parameters:
  * the number of the field
  * the name of the field
  * the sql-type of the Field
  * a boolean for primary key (default is false)
  * a boolean for autoincrement field (default is false)
The primary indicator is used for updating, to find the entity itself.

The autoincrement is used to automatically re-fill this field, after an insert call.

Here's a simple example of such an entity class:
```php
<?php
// Simulated Enum for all possible Fields for the Table
class MarkerColumns {
	const MarkerID = 1;
	const CreatSDAte = 2;
	const ChangSDAte = 3;
	const Description = 10;
}

// This is the Entity Class for the Table
class Marker extends SDAEntityBase {
	public $MarkerID;
	public $CreatSDAte;
	public $ChangSDAte;
	public static $MappingInfo;

	static function StaticInit() {
		self::$MappingInfo = new SDAMappingInfo('Marker');
		self::$MappingInfo->AddField(MarkerColumns::MarkerID, 'MarkerID', PDO::PARAM_INT, true, true);
		self::$MappingInfo->AddField(MarkerColumns::CreatSDAte, 'CreatSDAte', PDO::PARAM_STR);
		self::$MappingInfo->AddField(MarkerColumns::ChangSDAte, 'ChangSDAte', PDO::PARAM_STR);
		self::$MappingInfo->AddField(MarkerColumns::Description, 'Description', PDO::PARAM_STR);
	}
}

// Fake Static Initializer
Marker::StaticInit();
?>
```

# Querying #
Create an instance of **SDAQuery**, fill it with the parameters (by calling **Add()** on it) you want and then use the **SDAEntityHandler** with this SDAQuery-object.
All parameters used here are fully parameterized and therefore **absolutely SQL-Injection proof**!
There are the most basic types covered:
  * SDAEq = Equal (=)
  * SDAGe = Greater or Equal (>=)
  * SDAGt = Greater than (>)
  * SDALe = Less or Equal (<=)
  * SDALt = Less than (<)
  * SDAAnd = And (for nesting)
  * SDAOr = Or (for nesting)
  * SDAIsNull = Is Null
  * SDALike = Like
  * SDABetween = Between
  * SDAIn = In

You can negate any of the criterias above by calling **Negate()** on the criteria.

To define a sort order when getting entities, just call **AddOrder** on the SDAQuery-object with the column you want and the sort order. You can add as many as you want. They are used in the order they are added.

# Usage #
Now you can use the **SDAEntityHandler** class with it's static methods to easily Select/Update/Delete entities from this database.
Here are some simple samples to get you started:
```php
// Get all entities from a table (sorted by the primary key here)
$query = new SDAQuery();
$query->AddOrder(MarkerColumns::MarkerID, SDASortDirection::ASC);
$entityList = SDAEntityHandler::GetEntityList('Marker', $query);

// Get an entity by a field (primary key here)
$query = new SDAQuery();
$query->Add(new SDAEq(MarkerColumns::MarkerID, $entityID));
$foundEntity = SDAEntityHandler::GetEntity('Marker', $query);

// Delete an entity
SDAEntityHandler::Delete($entity);

// Delete an entity withoud loading it (by primary key)
$query = new SDAQuery();
$query->Add(new SDAEq(MarkerColumns::MarkerID, $entityID));
SDAEntityHandler::BatchDelete('Marker', $query);

// Save an entity (generates insert if it is a new entity and an update if the entity was loaded before)
SDAEntityHandler::Save($entity);
```
There are some more samples here: [PHP\_Samples](PHP_Samples.md)

# Debug Mode #
If you want to see the queries which it generates, just set
```php
SDAEntityHandler::$DEBUG = true;
```
before calling the functions from **SDAEntityHandler**