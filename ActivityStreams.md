## References

- ActivityStreams: http://activitystrea.ms
- Verbs: http://activitystrea.ms/registry/verbs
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

Verbs may be one from the `ActivitiyObject::VERB_*` constants.

## Turning an object into an activity object

1. must implement the [`keeko\core\utils\ActivityObjectInterface`](https://github.com/keeko/core/blob/master/src/utils/FilterUtils.php) interface.
2. Add method `toActivityObject()` as defined in the `ActivityObjectInterface`.
3. Make sure, to read an existing [`ActivityObject`](https://github.com/keeko/core/blob/master/src/model/ActivityObject.php), prior to create a new one (to avoid duplication).

Implementation may look like this (Example is [gossi\trixionary\model\Skill](https://github.com/gossi/trixionary/blob/master/src/model/Skill.php)):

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