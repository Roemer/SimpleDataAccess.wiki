# Overview #
This is a quick guide on how to use SDA in PHP.

# Setup #
The whole thing is just one file. Just download the library from the downloads, put it somewhere on your server and include this file where you need it.

# Connection Setup #
To setup the Connection to your database just call this line of code with your values before using anything from the **EntityHandler**.
```php
$connectionProvider = new ConnectionProvider('dbuser', 'dbpassword', 'dbname');
```

# Entity Generation #
Create one class for each of your entities. Be sure to extend your class from **EntityBase**. Also make sure to create the mappings and initialize it at the end of your class.
The mapping is quite simple, just create an instance of **MappingInfo** and add the fields with **AddField**, which has 5 parameters:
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
use SimpleDataAccess as SDA;

// Simulated Enum for all possible Fields for the Table
class MarkerColumns {
	const MarkerID = 1;
	const CreateDate = 2;
	const ChangeDate = 3;
	const Description = 10;
}

// This is the Entity Class for the Table
class Marker extends SDA\EntityBase {
	public $MarkerID;
	public $CreateDate;
	public $ChangeDate;
	public static $MappingInfo;

	static function StaticInit() {
		self::$MappingInfo = new SDA\MappingInfo('Marker');
		self::$MappingInfo->AddField(MarkerColumns::MarkerID, 'MarkerID', PDO::PARAM_INT, true, true);
		self::$MappingInfo->AddField(MarkerColumns::CreateDate, 'CreateDate', PDO::PARAM_STR);
		self::$MappingInfo->AddField(MarkerColumns::ChangeDate, 'ChangeDate', PDO::PARAM_STR);
		self::$MappingInfo->AddField(MarkerColumns::Description, 'Description', PDO::PARAM_STR);
	}
}

// Fake Static Initializer
Marker::StaticInit();
?>
```

# Querying #
Create an instance of **Query**, fill it with the parameters (by calling **Add()** on it) you want and then use the **EntityHandler** with this Query-object.
All parameters used here are fully parameterized and therefore **absolutely SQL-Injection proof**!
There are the most basic types covered:
  * EqCrit = Equal (=)
  * GeCrit = Greater or Equal (>=)
  * GtCrit = Greater than (>)
  * LeCrit = Less or Equal (<=)
  * LtCrit = Less than (<)
  * AndCrit = And (for nesting)
  * OrCrit = Or (for nesting)
  * IsNullCrit = Is Null
  * LikeCrit = Like
  * BetweenCrit = Between
  * InCrit = In

You can negate any of the criterias above by calling **Negate()** on the criteria.

To define a sort order when getting entities, just call **AddOrder** on the Query-object with the column you want and the sort order. You can add as many as you want. They are used in the order they are added.

# Usage #
Now you can use the **EntityHandler** class with it's static methods to easily Select/Update/Delete entities from this database.
Here are some simple samples to get you started:
```php
// Get all entities from a table (sorted by the primary key here)
$query = new Query();
$query->AddOrder(MarkerColumns::MarkerID, SortDirection::ASC);
$entityList = new EntityHandler($connectionProvider)->GetEntityList('Marker', $query);

// Get an entity by a field (primary key here)
$query = new Query();
$query->Add(new EqCrit(MarkerColumns::MarkerID, $entityID));
$foundEntity = new EntityHandler($connectionProvider)->GetEntity('Marker', $query);

// Delete an entity
new EntityHandler($connectionProvider)->Delete($entity);

// Delete an entity withoud loading it (by primary key)
$query = new Query();
$query->Add(new EqCrit(MarkerColumns::MarkerID, $entityID));
new EntityHandler($connectionProvider)->BatchDelete('Marker', $query);

// Save an entity (generates insert if it is a new entity and an update if the entity was loaded before)
new EntityHandler($connectionProvider)->Save($entity);
```
There are some more samples here: [PHP\_Samples](PHP_Samples.md)

# Debug Mode #
If you want to see the queries which it generates, just set
```php
$entityHandler = new EntityHandler($connectionProvider);
$entityHandler->$DEBUG = true;
```
before calling the functions from **EntityHandler**