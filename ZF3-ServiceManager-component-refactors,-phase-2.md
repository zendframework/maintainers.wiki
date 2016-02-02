For phase 2 of the service manager migration, we are updating existing components to allow them to work with both v2 (specifically `^2.7.3`) and v3.  The following details typical steps/checks to perform, and then details the components to update.

## Steps/checks to perform

- Update zend-servicemanager dependency to `^2.7.3 || ^3.0`
- `AbstractPluginManager` implementations:
  - Aliases should be created for plugins using each of the forms:
    - lowercase
    - camelCase
    - TitleCase
  - InvokableFactory entries for plugins need to be created using each of the forms:
    - FQCN
    - Normalized version of FQCN (lowercase, no separators)
  - Set `$sharedByDefault` property of plugin managers to `$shareByDefault`, if defined.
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
       * @throws InvalidServiceException
       */
      public function validatePlugin($instance)
      {
          $this->validate($instance);
      }
    ```

    If this is done, make sure you also import `InvalidServiceException` into the file.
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

- [ ] zendframework/zend-barcode, [PR #16](https://github.com/zendframework/zend-barcode/pull/16)
- [ ] zendframework/zend-cache, [PR #64](https://github.com/zendframework/zend-cache/pull/64)
- [ ] zendframework/zend-code, [PR #36](https://github.com/zendframework/zend-code/pull/36)
- [ ] zendframework/zend-config, [PR #18](https://github.com/zendframework/zend-config/pull/18)
- [ ] zendframework/zend-db
- [ ] zendframework/zend-di
- [ ] zendframework/zend-feed
- [ ] zendframework/zend-file
- [ ] zendframework/zend-filter [PR #19](https://github.com/zendframework/zend-filter/pull/19)
- [ ] zendframework/zend-form
- [ ] zendframework/zend-hydrator [PR #17](https://github.com/zendframework/zend-hydrator/pull/17)
- [ ] zendframework/zend-i18n, [PR #22](https://github.com/zendframework/zend-i18n/pull/22)
- [ ] zendframework/zend-inputfilter [PR #86](https://github.com/zendframework/zend-inputfilter/pull/86)
- [ ] zendframework/zend-log, [PR #17](https://github.com/zendframework/zend-log/pull/17)
- [ ] zendframework/zend-mail
- [ ] zendframework/zend-modulemanager (WIP by @ezimuel and @weierophinney)
- [ ] zendframework/zend-mvc (WIP by @ezimuel and @weierophinney)
- [ ] zendframework/zend-navigation
- [ ] zendframework/zend-paginator
- [ ] zendframework/zend-permissions-acl
- [x] zendframework/zend-serializer, [PR #8](https://github.com/zendframework/zend-serializer/pull/8)
- [ ] zendframework/zend-session
- [ ] zendframework/zend-tag, [PR #10](https://github.com/zendframework/zend-tag/pull/10)
- [ ] zendframework/zend-test
- [ ] zendframework/zend-text [PR #9](https://github.com/zendframework/zend-text/pull/9)
- [ ] zendframework/zend-validator, [PR #51](https://github.com/zendframework/zend-validator/pull/51)
- [ ] zendframework/zend-view