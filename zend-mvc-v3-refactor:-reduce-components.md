This page tracks development tasks for getting zend-mvc ready for a v3 release.  It is primarily targeted at reducing overall component dependencies to a small core; this will allow users to adopt only the components they need for their given application, and reduce initial overhead.

Most components in zend-mvc are already optional. However, a huge number of factories exist within the component that actually initialize features from other components. These should be moved to the relevant components instead.

## Component installer

If factories are moved to the components, then we need some way of notifying the application about them. Zend Framework already has a mechanism for this via modules; these can both provide configuration, as well as hook into the application lifecycle via event listeners. However, currently, these need to be manually added to the application after installation.

The proposed [zend-component-installer](https://github.com/zendframework/zend-component-installer) provides a potential solution to this, by providing Composer event hooks that would, on detection of a package that provides a component or module, inject configuration into the application.

- [x] Complete zend-component-installer:
  - [x] Allow injection to any of several supported locations:
    - [x] `application.config.php` (vanilla ZF2)
    - [x] `modules.config.php` (Apigility)
    - [x] `development.config.php` (zend-development-mode)
    - [x] `config.php` (Expressive)
  - [x] Provide option to "do not inject".
  - [x] Allow re-use of a selection for remaining packages.

## Proposed Dependencies

The following is a list of required and optional components for zend-mvc.

### Dependencies to keep

#### Required components

- zend-eventmanager (which provides the internal workflow engine)
- zend-servicemanager and container-interop (from which all services are retrieved)
- zend-view (used within the default workflow; however, if you return responses from your listeners and/or controllers, it can be omitted, but omission fails the default use cases as outlined by @akrabat above)
- zend-http (not required for console-only applications, but required for the default use cases as outlined by @akrabat above)
- zend-modulemanager (used by the `Application` during bootstrapping)
- zend-stdlib (`DispatchableInterface`, `RequestInterface`, `ResponseInterface`, `SplQueue`, `ArrayUtils`, etc.)

#### Semi-required components

The following components are optional due to the fact that users may or may not opt into functionality that consumes them. As such, they could likely go in the `suggest` section of `composer.json`, and thus be required in development.

- zend-psr7bridge (used by the MiddlewareListener, which is registered by default. However, if no routes map to middleware, no classes from this component are ever used)
- zend-console (used for routing and in the view layer; if you're not defining any console routes, and not using any 3rd party tools that do, it's irrelevant. However invocation of `public/index.php` from the CLI will fail if it's not present)
- zend-authentication (used by the `Identity` controller plugin; only required if using that plugin)

#### Tasks

- [ ] Reduce dependency list to those listed above.
- [ ] Remove factories and artifacts not related to the components listed above.
    - Predicated by the tasks in the next section.

### Dependencies to remove

Everything else can and should be removed. Removal includes:

- Porting the factories and other artifacts to the respective component.
  - Potentially adding zend-servicemanager and/or zend-eventmanager as optional dependencies (if not present already).
- Adding configuration providers to the component:
  - `ConfigProvider` class with general purpose configuration, typically for use with Expressive.
  - `Module` class for wiring with zend-mvc; this *can* and typically *should* use the `ConfigProvider` to ensure consistency; see https://github.com/zendframework/zend-router/pull/1 for an example.
- Removing the dependency within the zend-mvc develop branch:
  - Remove from `composer.json`
  - Remove factories and other artifacts
- Tag new minor release of component.

These include:

- [ ] zend-cache
- [ ] zend-di
- [ ] zend-filter
- [ ] zend-form
- [ ] zend-hydrator
- [ ] zend-i18n
- [ ] zend-inputfilter
- [ ] zend-json
- [ ] zend-log
- [ ] zend-router [PR #1](https://github.com/zendframework/zend-router/pull/1)
- [ ] zend-session
- [ ] zend-serializer
- [ ] zend-text
- [ ] zend-uri (this is a dependency of zend-http anyways)
- [ ] zend-validator
- [ ] zend-version (this component is legacy at best at this time)

Interestingly, there are other components *not* currently in the `composer.json` that likely could stand the module treatment, too, due to their common appearance in applications:

- [ ] zend-navigation
- [ ] zend-paginator
- [ ] zend-db
- [ ] zend-ldap
- [ ] zend-mail
