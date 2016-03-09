> ## COMPLETED
> 
> We have officially completed this refactoring stage as of 2016-03-01! Many thanks to all who assisted!

----

For phase 2 of the service manager migration, we are updating existing components to allow them to work with both v2 (specifically `^2.7.5`) and v3.  The following details typical steps/checks to perform, and then details the components to update.

## Steps/checks to perform

- Update zend-servicemanager dependency to `^2.7.5 || ^3.0.3`
- `AbstractPluginManager` implementations:
  - Aliases should be created for plugins using each of the forms:
    - lowercase
    - camelCase
    - TitleCase
  - InvokableFactory entries for plugins need to be created using each of the forms:
    - FQCN
    - Normalized version of FQCN (lowercase, no separators, alphanumerics only)
  - Set `$sharedByDefault` property of plugin managers to `$shareByDefault`, if defined; if one is defined, *both* need to be defined.
  - Implement `validatePlugin()` as a proxy to `validate()`. Import `Zend\ServiceManager\Exception\InvalidServiceException`, and add the following:
  
    ```php
  
        /**
         * Validate the plugin is of the expected type (v3).
         *
         * Validates against `$instanceOf`.
         *
         * @param mixed $instance
         * @throws InvalidServiceException
         */
        public function validate($instance)
        {
            if (! $instance instanceof $this->instanceOf) {
                throw new InvalidServiceException(sprintf(
                    '%s can only create instances of %s; %s is invalid',
                    get_class($this),
                    $this->instanceOf,
                    (is_object($instance) ? get_class($instance) : gettype($instance))
                ));
            }
        }
  
        /**
         * Validate the plugin is of the expected type (v2).
         *
         * Proxies to `validate()`.
         *
         * @param mixed $instance
         * @throws ComponentSpecificException
         */
        public function validatePlugin($instance)
        {
            try {
                $this->validate($instance);
            } catch (InvalidServiceException $e) {
                throw new ComponentSpecificException($e->getMessage(), $e->getCode(), $e);
            }
        }
    ```

    When you do the above, replace `ComponentSpecificException` with the exception thrown by the v2 version of the plugin manager.

    If this is done, make sure you also import `InvalidServiceException` into the file.
  - Create a "compatibility" test for the plugin manager, by composing `Zend\ServiceManager\Test\CommonPluginManagerTrait`:

    ```php
    use PHPUnit_Framework_TestCase as TestCase;
    use Zend\ComponentName\Exception\InvalidPluginException;
    use Zend\ComponentName\PluginInterface;
    use Zend\ComponentName\PluginManager;
    use Zend\ServiceManager\ServiceManager;
    use Zend\ServiceManager\Test\CommonPluginManagerTrait;

    class PluginManagerCompatibilityTest extends TestCase
    {
        use CommonPluginManagerTrait;

        protected function getPluginManager()
        {
            return new PluginManager(new ServiceManager());
        }

        protected function getV2InvalidPluginException()
        {
            return InvalidPluginException::class;
        }

        protected function getInstanceOf()
        {
            return PluginInterface::class;
        }
    }
    ```

    If you do not have any aliases defined in the plugin manager, you will also need to override the `testPluginAliasesResolve()` method to correct a test failure; the following is an example:

    ```php
        public function testPluginAliasesResolve()
        {
            $this->markTestSkipped(
                'No aliases defined; remove implementation if/when aliases are added to plugin manager'
            );
        }
    ```

- Update `FactoryInterface` implementations:
  - Create an `__invoke()` method compatible with v3, if it doesn't exist already; this method should encapsulate the logic for instance creation.
  - Modify or create the `createService()` method to proxy to `__invoke()`. It should pass the class name of the instance being created to that method as the `$requestedName`.
- Update `AbstractFactoryInterface` implementations:
  - Create a `canCreate()` method compatible with v3; this method should encapsulate the logic for instance creation check.
  - Modify the `canCreateServiceWithName()` method:
    - implement the signature for v2
    - have it proxy to `canCreate()`.
  - Create an `__invoke()` method compatible with v3; this method should encapsulate the logic for instance creation.
  - Implement the `createServiceWithName()` method as a proxy to `__invoke()`.

### Troubleshooting common test failures

- `ServiceManager` expects a `(Container|Config)Interface` instance, received…

  The constructors between version 2 and 3 changed; in v2, a `ConfigInterface` is expected, while v3 expects an array of configuration.

  The way to resolve this is to instantiate the `ServiceManager` without any configuration, create a `Zend\ServiceManager\Config` instance with the desired configuration, and then pass the SM instance to its `configureServiceManager()` method.

## Components to update

- [x] zendframework/zend-barcode [PR #16](https://github.com/zendframework/zend-barcode/pull/16)
- [x] zendframework/zend-cache [PR #64](https://github.com/zendframework/zend-cache/pull/64) / [PR #68](https://github.com/zendframework/zend-cache/pull/68) / [PR #69](https://github.com/zendframework/zend-cache/pull/69)
- [x] zendframework/zend-captcha [PR #18](https://github.com/zendframework/zend-captcha/pull/18)
- [x] zendframework/zend-code [PR #36](https://github.com/zendframework/zend-code/pull/36)
- [x] zendframework/zend-config [PR #18](https://github.com/zendframework/zend-config/pull/18)
- [x] zendframework/zend-db [PR #85](https://github.com/zendframework/zend-db/pull/85)
- [x] zendframework/zend-di [PR #15](https://github.com/zendframework/zend-di/pull/15)
- [x] zendframework/zend-feed [PR #20](https://github.com/zendframework/zend-feed/pull/20)
- [x] zendframework/zend-file [PR #18](https://github.com/zendframework/zend-file/pull/18)
- [x] zendframework/zend-filter [PR #19](https://github.com/zendframework/zend-filter/pull/19)
- [x] zendframework/zend-form [PR #40](https://github.com/zendframework/zend-form/pull/40)
- [x] zendframework/zend-hydrator [PR #17](https://github.com/zendframework/zend-hydrator/pull/17)
- [x] zendframework/zend-i18n [PR #22](https://github.com/zendframework/zend-i18n/pull/22)
- [x] zendframework/zend-inputfilter [PR #86](https://github.com/zendframework/zend-inputfilter/pull/86) / [PR 95](https://github.com/zendframework/zend-inputfilter/pull/95)
- [x] zendframework/zend-log [PR #17](https://github.com/zendframework/zend-log/pull/17)
- [x] zendframework/zend-mail [PR #47](https://github.com/zendframework/zend-mail/pull/47)
- [x] zendframework/zend-modulemanager [PR #29](https://github.com/zendframework/zend-modulemanager/pull/29)
- [x] zendframework/zend-mvc [PR #76](https://github.com/zendframework/zend-mvc/pull/76)
- [x] zendframework/zend-navigation [PR #20](https://github.com/zendframework/zend-navigation/pull/20)
- [x] zendframework/zend-paginator [PR #18](https://github.com/zendframework/zend-paginator/pull/18)
- [x] zendframework/zend-permissions-acl [PR #14](https://github.com/zendframework/zend-permissions-acl/pull/14)
- [x] zendframework/zend-serializer [PR #8](https://github.com/zendframework/zend-serializer/pull/8)
- [x] zendframework/zend-session [PR #29](https://github.com/zendframework/zend-session/pull/29)
- [x] zendframework/zend-tag [PR #10](https://github.com/zendframework/zend-tag/pull/10)
- [x] zendframework/zend-test [PR #19](https://github.com/zendframework/zend-test/pull/19)
- [x] zendframework/zend-text [PR #9](https://github.com/zendframework/zend-text/pull/9)
- [x] zendframework/zend-validator, [PR #51](https://github.com/zendframework/zend-validator/pull/51)
- [x] zendframework/zend-view [PR #35](https://github.com/zendframework/zend-view/pull/35)