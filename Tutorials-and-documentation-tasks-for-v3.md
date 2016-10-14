The following is a list of known documentation tasks regarding tutorials and migration.

## Skeleton application

- The `ModuleRouteListener` is no longer activated within the skeleton application. This does not affect new users, but may affect experienced users who relied on this functionality being active in new projects previously.
- The `/[:controller][/[:action]]` route was removed from the skeleton application. Again, this does not affect new users, but may affect experienced users who relied on this functionality being active in new projects previously.

## Tutorials

Tutorials need to be updated to follow the changes as presented in the [skeleton application changes](https://github.com/zendframework/ZendSkeletonApplication/pull/329). Examples of things that may change:

- Walking through the various optional packages prompts, and choosing sane defaults for the tutorial.
- Demonstrating adding a component after development on a project starts.
- Many factories and abstract factories no longer need to be manually enabled, due to addition of `Module` classes in components.

Concrete tasks:

- [x] Create a new "tutorials" repository.
- [x] Port tutorials to the new repository, and convert documentation to Markdown.
- [x] Add Mkdocs configuration for the tutorials.