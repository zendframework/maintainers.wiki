This page tracks development tasks for getting zend-mvc ready for a v3 release.  It is primarily targeted at reducing overall component dependencies to a small core; this will allow users to adopt only the components they need for their given application, and reduce initial overhead.

Most components in zend-mvc are already optional. However, a huge number of factories exist within the component that actually initialize features from other components. These should be moved to the relevant components instead.

> ## Help wanted!
> 
> We need help with these initiatives! If you are willing or able, please jump in! If you do, please do the following:
> 
> - Edit this page, and update the task with `(WIP by @yourGithubUsername)`
> - When a pull request is ready, edit the page, and update the task with `([PR #XX](https://github.com/zendframework/COMPONENT/pull/XX))`
>
> 
> **DO NOT** mark tasks complete; we'll do that once we've reviewed and merged any pull requests you create.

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

## Split out console functionality

Surprisingly, console integration provides the most integration points, including:

- zend-console
- zend-text (for displaying console usage messages)
- zend-filter and zend-validator (used in console routes)

In examination, zend-filter and zend-validator are no longer actually used in the console routes, and that usage could be removed without affecting functionality.

Some of us consider mixing the MVC with console usage an anti-pattern, and we have recommended usage of [zf-console](https://github.com/zendframework/zf-console) as an alternative. However, we also do not want to break existing applications unnecessarily on upgrading to version 3. As such, the recommendation is:

- [x] Separate console functionality into a separate package, zend-mvc-console
    - [x] move all console-specific factories to this package
    - [x] move the console routes present in zend-router into this package
        - [x] add a delegator factory for the `RouterInterface` service that returns the `ConsoleRouter` service if a console environment is detected
        - [x] remove the requirements on zend-filter and zend-validator
    - [x] move the `AbstractConsoleController` into this package
    - [x] move the console view manager and related classes to this package
        - [x] add a delegator factory for the `ViewManager` service that returns the `ConsoleViewManager` service if a console environment is detected
    - [x] add a specialized `InjectRoutematchParamsListener` that injects `ConsoleRequest` params, and registers at the same priority as the one in zend-mvc
    - [x] add a delegator factory for the `Request` and `Response` services that return console-specific instances if a console environment is detected
    - [x] move the `ConsoleResponseSender` to this package
        - [x] add a delegator factory for the `Zend\Mvc\SendResponseListener` to attach the `ConsoleResponseSender at the appropriate priority
- [x] Update zend-router
  - [x] remove console-based routing and configuration
  - [x] update `RouterFactory` to remove console awareness; have it simply proxy to the `HttpRouter` service
- [x] update zend-mvc
    - [x] update `ViewManagerFactory` to only proxy to the `HttpViewManager`
    - [x] update the `InjectRoutematchParamsListener` to remove `ConsoleRequest` awareness
    - [x] update the `RequestFactory` and `ResponseFactory` to remove `ConsoleRequest` awareness
    - [x] update the `SendResponseListener` to remove registration of the `ConsoleResponseSender`
    - [x] add a suggestion for zend-mvc-console
    - [x] merge [#99](https://github.com/zendframework/zend-mvc/pull/99)
    
## Split out (some) controller plugins

Controller plugins are one area where integration is the norm, making de-coupling difficult.  The proposed option is to move each into its own repository, and suggest each via zend-mvc.

In particular, the following plugins have external dependencies outside those of the zend-mvc core:

- [x] `PostRedirectGet` (zend-session) [zend-mvc-plugin-prg](https://github.com/zendframework/zend-mvc-plugin-prg)
- [x] `FilePostRedirectGet` (zend-filter, zend-form, zend-inputfilter, zend-session, zend-validator) [zend-mvc-plugin-fileprg](https://github.com/zendframework/zend-mvc-plugin-fileprg)
- [x] `FlashMessenger` (zend-session) [zend-mvc-plugin-flashmessenger](https://github.com/zendframework/zend-mvc-plugin-flashmessenger)
- [x] `Identity` (zend-authentication) [zend-mvc-plugin-identity](https://github.com/zendframework/zend-mvc-plugin-identity)
- [x] `CreateConsoleNotFoundModel` (moved to zend-mvc-console)
- [x] Update zend-mvc to remove the above ([PR #108](https://github.com/zendframework/zend-mvc/pull/108))

Suggested approach:

- Create a repository in the name format `zend-mvc-plugin-<lowercase plugin name>`.
- Create a `composer.json` that lists zend-mvc as a dependency, as well as any other components required by the plugin, and lists itself as a zend-component-installer component.
- Copy src and tests for the plugin to that repository. You *will* need to create a new namespace for the plugin, typically along the lines of `Zend\Mvc\Plugin\<TitleCasePluginName>`; this is necessary to ensure that you can expose the component as a module.
- Add a `Module` class with a `getConfig()` method that returns `controller_plugins` configuration; this configuration should add entries for the plugin, *including aliases from the previous fully qualified class name to the new class name*.
- Once complete, remove component from develop branch of zend-mvc (via a pull request). Pull request must include:
  - removal of source and tests for the component
  - removal of the plugin's entry in the controller `PluginManager`.
  - documentation in the migration guide indicating the removal, and which package to install to provide the functionality.

## Split out MVC-specific i18n functionality

zend-mvc defines a number of things that are related to zend-i18n:

- Translatable routes (now in zend-router)
- MVC-specific translators
  - `DummyTranslator` for when ext/intl is missing
  - `Translator`, which decorates a zend-i18n translator, and implements the translator interfaces from zend-i18n and zend-validator

The proposal is to split this into its own zend-mvc-i18n package, with the following tasks:

- [x] create a separate package for the MVC integration ([zend-mvc-i18n](https://zendframework.github.io/zend-mvc-i18n/)    - [x] provides the `DummyTranslator`
    - [x] provides the "integration" translator (the one implementing multiple translation interfaces)
    - [x] provides the translation service factory mapped to `MvcTranslator`
    - [x] add a config provider and a module class
- [x] update the zend-i18n package ([PR #40](https://github.com/zendframework/zend-i18n/pull/40))
    - [x] define the translator loader plugin manager factory
    - [x] add a config provider and a module class
      - [x] register the i18n view helper configuration
- [x] zend-router
    - [x] add optional dependency on zend-mvc-i18n
- [x] remove i18n functionality from zend-mvc ([PR #110](https://github.com/zendframework/zend-mvc/pull/110))


## zend-json

zend-json is used specifically with the `AbstractRestfulController` for auto-deserialization of JSON payloads. If this functionality is removed (and delegated to a dispatch listener), the dependency can be removed.

Alternately, we can keep it; however, it would be useful if it could split out the `Zend\Json\Server` subcomponent.

As such, tasks are:

- [x] split zend-json server subcomponent into separate component ([zend-json-server](https://zendframework.github.io/zend-json-server/), accomplished by @webit4me)
- [x] split `Zend\Json\Json::fromXml()` into separate component ([zend-xml2json](https://zendframework.github.io/zend-xml2json/))
- [x] consider refactoring `AbstractRestfulController` to remove automated deserialization (modified to use `json_decode()` by default, fallback to `Zend\Json\Json::decode()` if present, and raise an exception if neither is available)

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
- zend-filter (used by the `FilePostRedirectGet` controller plugin, and the `InjectTemplateListener`; this latter is required for the default workflow. Inlining the logic would allow removal of zend-filter)
- zend-json (used by `AbstractRestfulController`; could be removed if that class is refactored to remove automated JSON decoding)

#### Semi-required components

The following components are optional due to the fact that users may or may not opt into functionality that consumes them. As such, they could likely go in the `suggest` section of `composer.json`, and thus be required in development.

- zend-psr7bridge (used by the MiddlewareListener, which is registered by default. However, if no routes map to middleware, no classes from this component are ever used)

#### Tasks

- [x] Reduce dependency list to those listed above. ([PR #115](https://github.com/zendframework/zend-mvc/pull/115))
- [x] Remove factories and artifacts not related to the components listed above.
    - Predicated by the tasks in both the previous and next sections.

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

- [x] zend-authentication (could also consider bringing in factories from zf-mvc-auth)
- [x] zend-di (see [zend-servicemanager-di](https://github.com/zendframework/zend-servicemanager-di) and [PR #116](https://github.com/zendframework/zend-mvc/pull/116))
- [x] zend-filter ([zend-filter PR #25](https://github.com/zendframework/zend-filter/pull/25) and [zend-mvc PR #117](https://github.com/zendframework/zend-mvc/pull/117))
- [x] zend-form ([zend-form PR #53](https://github.com/zendframework/zend-form/pull/53) and [zend-mvc PR #124](https://github.com/zendframework/zend-mvc/pull/124))
- [x] zend-hydrator ([zend-hydrator PR #26](https://github.com/zendframework/zend-hydrator/pull/26) and [zend-mvc PR #120](https://github.com/zendframework/zend-mvc/pull/120))
- [x] zend-inputfilter ([zend-inputfilter PR #100](https://github.com/zendframework/zend-inputfilter/pull/100) and [zend-mvc PR #123](https://github.com/zendframework/zend-mvc/pull/123))
- [x] zend-log ([zend-log PR #39](https://github.com/zendframework/zend-log/pull/39) and [zend-mvc PR #121](https://github.com/zendframework/zend-mvc/pull/121))
- [x] zend-navigation (HelperConfig is directly consumed by ViewHelperManagerFactory; defines factories; needs config provider and `Module` class) ([zend-navigation PR #26](https://github.com/zendframework/zend-navigation/pull/26) and [zend-mvc PR #125](https://github.com/zendframework/zend-mvc/pull/125))
- [x] zend-router
- [x] zend-serializer ([zend-serializer PR #14](https://github.com/zendframework/zend-serializer/pull/14) and [zend-mvc PR #119](https://github.com/zendframework/zend-mvc/pull/119))
- [x] zend-uri (just remove from list; this is a dependency of zend-http anyways)
- [x] zend-validator ([zend-validator PR #63](https://github.com/zendframework/zend-validator/pull/63) and [zend-mvc PR #118](https://github.com/zendframework/zend-mvc/pull/118))
- [x] zend-version (used to present console default console usage message; refactor to remove that)

Interestingly, there are other components *not* currently in the `composer.json` that likely could stand the module treatment, too, due to their common appearance in applications:

- [ ] zend-cache (already defines factories; add a config provider and `Module` class) ([zend-cache PR #94](https://github.com/zendframework/zend-cache/pull/94))
- [ ] zend-db (already defines factories; add config provider and `Module` class) (WIP by [@weierophinney](https://github.com/weierophinney))
- [ ] zend-ldap (currently has no factories, but should)
- [x] zend-mail (defines an SMTP protocol plugin manager) ([zend-mail PR #80](https://github.com/zendframework/zend-mail/pull/80))
- [x] zend-paginator (defines `AdapterPluginManager` and specific adapter factories, as well as `ScrollingStyle` plugin manager; needs config provider and `Module` class) ([zend-paginator PR #19](https://github.com/zendframework/zend-paginator/pull/19))
- [x] zend-session (factories are already in component; just needs config provider/module) ([zend-session PR #37](https://github.com/zendframework/zend-session/pull/37))