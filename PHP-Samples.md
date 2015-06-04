# Introduction #

This is a page with some samples for PHP


# Examples #
### Nested Queries ###
```php
// Query which selects ID > 100 AND (Status 1 OR Status 3)
$query = new Query();
$query->Add(new GtCrit(SomeColumns::ID, 100));
$statusOr = new OrCrit();
$statusOr->Add(new GtCrit(SomeColumns::Status, 1));
$statusOr->Add(new GtCrit(SomeColumns::Status, 3));
$query->Add($statusOr);
new EntityHandler($connectionProvider)->GetEntityList('SomeEntity', $query);
```

### Exclude Fields when Selecting ###
```php
// Selects the MarkerImage without the Data Column
$query = new Query();
$query->Add(new EqCrit(MarkerImageColumns::MarkerImageID, $entityID));
$query->AddExcludeField(MarkerImageColumns::Data);
new EntityHandler($connectionProvider)->GetEntity('MarkerImage', $query);
```

### Exclude Fields when Updating ###
```php
// Excludes some Fields for Updating if the Flag $withData is false
$excludeFields = null;
if (!$withData) {
	$excludeFields = array();
	$excludeFields[] = MarkerImageColumns::Data;
	$excludeFields[] = MarkerImageColumns::MimeType;
	$excludeFields[] = MarkerImageColumns::ImageWidth;
	$excludeFields[] = MarkerImageColumns::ImageHeight;
}
new EntityHandler($connectionProvider)->Save($entity, $excludeFields);
```
