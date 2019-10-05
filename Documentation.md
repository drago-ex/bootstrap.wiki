**Configuration example**

```php
class Bootstrap
{
	public static function boot(): ExtraConfigurator
	{
		$app = new ExtraConfigurator;

		// ...

		// Finder configuration files.
		$app->addFindConfig(__DIR__);

		return $app;
	}
}
```

```php
// index.php
$boot = Bootstrap::boot();
$boot->app()->run();
```

**Description of the method that searches for configuration files**

When running an application, the existence of the cache **(Drago.CacheConf)** is verified, and if it is empty, it activates
searching for configuration files. During searches, the paths to the configuration files found are found,
which is stored in the cache and then passed to the system container.

**How to specify the priorities for configuration files**

If we need to preload some configuration files, we will do so before the file name
add a number. In general, the rule that the higher the number, the higher the priority will be.

**Notice**

Because caches only save paths to configuration files, it must always be deleted when
create or delete configuration files to generate a new system container.
