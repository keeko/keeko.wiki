## References

- ActivityStreams: http://activitystrea.ms
- [Activity Stream design pattern](http://ui-patterns.com/patterns/ActivityStream)

## Code

Simple support has been made available.

### Adding an activity

```php
$user->newActivity([
	'verb' => 'post',
	'object' => $activityObject,
	'target' => $activityObject
]);
```

## Turning an object into an activity object

1. must implement the `keeko\core\utils\ActivityObjectInterface` interface.
2. Add method `toActivityObject()` as defined in the ActivityObjectInterface.
3. Make sure, to read an existing ActivityObject, prior to create a new one (to avoid duplication).

Implementation may look like this (Example is gossi\trixionary\model\Skill):

```php
class Skill extends BaseSkill implements ActivityObjectInterface {

	// ...

	public function toActivityObject() {
		$ao = $this->getActivityObject();
		
		if ($ao) {
			return $ao;
		}
		
		$obj = new ActivityObject();
		$obj->setType(SkillTableMap::CLASS_DEFAULT);
		$obj->setClassName(SkillTableMap::OM_CLASS);
		$obj->setDisplayName($this->getName());
		$obj->setReferenceId($this->getId());
		$obj->setVersion($this->getVersion());
		return $obj;
	}
	
	protected function getActivityObject() {
		return ActivityObjectQuery::create()
			->filterByClassName(SkillTableMap::OM_CLASS)
			->filterByType(SkillTableMap::CLASS_DEFAULT)
			->filterByDisplayName($this->getName())
			->filterByReferenceId($this->getId())
			->filterByVersion($this->getVersion())
			->findOne();
	}

	// ...

}
```