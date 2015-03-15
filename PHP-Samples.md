# Introduction #

This is a page with some samples for PHP


# Examples #
### Nested Queries ###
```php
// Query which selects ID > 100 AND (Status 1 OR Status 3)
$query = new SDAQuery();
$query->Add(new SDAGt(SomeColumns::ID, 100));
$statusOr = new SDAOr();
$statusOr->Add(new SDAGt(SomeColumns::Status, 1));
$statusOr->Add(new SDAGt(SomeColumns::Status, 3));
$query->Add($statusOr);
SDAEntityHandler::GetEntityList('SomeEntity', $query);
```

### Exclude Fields when Selecting ###
```php
// Selects the MarkerImage without the Data Column
$query = new SDAQuery();
$query->Add(new SDAEq(MarkerImageColumns::MarkerImageID, $entityID));
$query->AddExcludeField(MarkerImageColumns::Data);
SDAEntityHandler::GetEntity('MarkerImage', $query);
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
SDAEntityHandler::Save($entity, $excludeFields);
```

More are coming soon!