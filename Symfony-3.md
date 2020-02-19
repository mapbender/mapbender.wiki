## Module compatibility status
|Module|Minimum version|
|---|---|
|mapbender/mapbender|v3.0.8.5-RC1|
|mapbender/fom|v3.1.10, v3.2.10|
|mapbender/owsproxy|v3.0.6.5|
|mapbender/digitizer|v1.1.72|
|mapbender/coordinates-utility|1.0.7.2|
|mapbender/data-source|0.1.14|
|mapbender/data-manager|*incompatible as of Feb-04 2020*|
|mapbender/query-builder|*incompatible as of Feb-04 2020*|

Note that even though all code shipping directly within Mapbender is compatible, the configurations on some Mapbender Elements may produce incompatibilites. In particular, SearchRouter carries a free-form configuration of form types that must be retested and [potentially updated](https://github.com/mapbender/mapbender/wiki/Best-practices:-form-types) to work with Symfony 3.x.

## Preparations
Update at least the packages listed above using `bin/composer update mapbender/mapbender mapbender/fom mapbender/owsproxy mapbender/digitizer mapbender/coordinates-utility mapbender/data-source`. You may omit digitizer and coordinates-utility if you do not have them installed.
The Mapbender packages should now no longer touch any deprecated parts of Symfony, and no warning messages should be logged. Any remaining deprecation messages in the logs should now trace back to project-specific code.

Clear your log and start monitoring for deprecation messages.
```sh
echo > app/logs/dev.log
tail -f app/logs/dev.log | grep -iP 'deprecated|warning:' | grep -vP 'The Twig'
```

Visit as many areas of your system as possible in a browser while monitoring for new messages. Any message asserting a touched feature will be removed in Symfony 3.0 needs to be resolved. Mapbender core code and its associated packages should not generate any Symfony deprecation messages anymore after updating.

## Common updating procedures
See [Best practices: form types](https://github.com/mapbender/mapbender/wiki/Best-practices:-form-types).  
See [Best practices: the request object](https://github.com/mapbender/mapbender/wiki/Best-practices:-the-Request-object).

### Security / user access
The `security.context` service has been deprecated since Symfony 2.4 and is no longer functional on Symfony 3.4. If you need to inspect the current user, replace usages with `security.token_storage`. If you need to check grants, use `security.authorization_checker`.

If you are performing user inspection or grants checks in a controller, neither is necessary. Use the built-in controller methods [`getUser`](https://github.com/symfony/symfony/blob/2.8/src/Symfony/Bundle/FrameworkBundle/Controller/Controller.php#L339) and / or [`isGranted`](https://github.com/symfony/symfony/blob/2.8/src/Symfony/Bundle/FrameworkBundle/Controller/Controller.php#L116) instead.

## Installing Symfony 3.4 LTS
```sh
bin/composer require --no-update symfony/symfony:~3.4.0
bin/composer update symfony/symfony
```

