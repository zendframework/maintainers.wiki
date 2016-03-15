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
- zend-filter (used by the console router, the `FilePostRedirectGet` controller plugin, and the `InjectTemplateListener`; this latter is required for the default workflow)
- zend-json (used by `AbstractRestfulController`; could be removed if that class is refactored to remove automated JSON decoding)

#### Semi-required components

The following components are optional due to the fact that users may or may not opt into functionality that consumes them. As such, they could likely go in the `suggest` section of `composer.json`, and thus be required in development.

- zend-console (used for routing and in the view layer; if you're not defining any console routes, and not using any 3rd party tools that do, it's irrelevant. However invocation of `public/index.php` from the CLI will fail if it's not present)
- zend-psr7bridge (used by the MiddlewareListener, which is registered by default. However, if no routes map to middleware, no classes from this component are ever used)
- zend-text (used by the console `RouteNotFoundStrategy` for displaying errors; if console is not present, this becomes optional)
- zend-validator (used by the console router; optional based on usage of zend-console)

#### Tasks

- [ ] Reduce dependency list to those listed above.
- [ ] Remove factories and artifacts not related to the components listed above.
    - Predicated by the tasks in the next section.
    
### Controller plugins

Controller plugins are one area where integration is the norm, making de-coupling difficult. 
The proposed option is to move each into its own repository, and suggest each via zend-mvc.

In particular, the following plugins have external dependencies outside those of the zend-mvc core:

- [ ] `PostRedirectGet` (zend-session)
- [ ] `FilePostRedirectGet` (zend-filter, zend-form, zend-inputfilter, zend-session, zend-validator)
- [ ] `FlashMessenger` (zend-session)
- [ ] `Identity` (zend-authentication)
- [ ] `CreateConsoleNotFoundModel` (zend-console)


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

- [ ] zend-authentication (should bring in factories from zf-mvc-auth)
- [ ] zend-di
- [ ] zend-filter (remains a zend-mvc requirement; plugin factory should move to component)
- [ ] zend-form
- [ ] zend-hydrator
- [ ] zend-inputfilter
- [ ] zend-log
- [ ] zend-router [PR #1](https://github.com/zendframework/zend-router/pull/1)
- [ ] zend-session (factories are already in component; just needs config provider/module)
- [ ] zend-serializer
- [ ] zend-uri (just remove from list; this is a dependency of zend-http anyways)
- [ ] zend-validator (remains a zend-mvc dev requirement; plugin factory should move to component)
- [ ] zend-version (used to present console default console usage message; refactor to remove that)

Some components are listed in the dev section because one or more of the above make use of them; in most cases, they should get the same treatment:

- [ ] zend-cache is used specifically when testing the zend-i18n integration. It also defines factories in the component, so should be updated to add a config provider and `Module` class. If zend-mvc-specific zend-i18n is moved to another component, the requirement can be removed entirely from zend-mvc.

Some components require special treatment:

- [ ] zend-i18n
    - [ ] create a separate package for the MVC integration (zend-mvc-i18n)
        - [ ] provides the `DummyTranslator`
        - [ ] provides the "integration" translator (the one implementing multiple translation interfaces)
        - [ ] provides the translation service factory mapped to `MvcTranslator`
    - [ ] update the zend-i18n package
        - [ ] define the translator loader plugin manager factory
- [ ] zend-router
    - [ ] add optional dependency on zend-mvc-i18n
- [ ] zend-json
    - [ ] split server into separate component
    - [ ] consider refactoring `AbstractRestfulController` to remove automated deserialization


Interestingly, there are other components *not* currently in the `composer.json` that likely could stand the module treatment, too, due to their common appearance in applications:

- [ ] zend-db (already defines factories; add config provider and `Module` class)
- [ ] zend-ldap (currently has no factories, but should)
- [ ] zend-mail (defines an SMTP protocol plugin manager)
- [ ] zend-navigation (defines factories; needs config provider and `Module` class)
- [ ] zend-paginator (defines `AdapterPluginManager` and specific adapter factories, as well as `ScrollingStyle` plugin manager; needs config provider and `Module` class)