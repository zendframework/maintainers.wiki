> ## Help wanted!
>
> We could use your help with these tasks! If you are able and/or willing to work on a component, edit this page and put your name by the component (bonus points if you link to your GitHub profile!).
> 
> When done, edit the page and provide a link to the pull request.

The following is a list of components for which documentation is not yet published.

## Components to complete:

- [x] zend-authentication ([PR #9](https://github.com/zendframework/zend-authentication/pull/9))
- [x] zend-captcha (@weierophinney)
- [x] zend-db ([PR #110](https://github.com/zendframework/zend-db/pull/110))
- [x] zend-debug ([PR #5](https://github.com/zendframework/zend-debug/pull/5))
- [x] zend-di (@weierophinney)
- [x] zend-diactoros ([PR #170](https://github.com/zendframework/zend-diactoros/pull/170))
- [x] zend-dom (@weierophinney)
- [x] zend-escaper ([PR #13](https://github.com/zendframework/zend-escaper/pull/13))
- [ ] zend-eventmanager ([PR #26](https://github.com/zendframework/zend-eventmanager/pull/26))
- [x] zend-file ([PR #25](https://github.com/zendframework/zend-file/pull/25))
- [x] zend-form ([PR #70](https://github.com/zendframework/zend-form/pull/70))
- [x] zend-http
- [x] zend-i18n-resources ([PR #15](https://github.com/zendframework/zend-i18n-resources/pull/15))
- [x] zend-inputfilter ([PR #105](https://github.com/zendframework/zend-inputfilter/pull/105))
- [ ] zend-ldap ([PR #48](https://github.com/zendframework/zend-ldap/pull/48))
- [x] zend-loader ([PR #8](https://github.com/zendframework/zend-loader/pull/8))
- [x] zend-mail ([PR #88](https://github.com/zendframework/zend-mail/pull/88))
- [x] zend-math ([PR #20](https://github.com/zendframework/zend-math/pull/20))
- [x] zend-memory ([PR #11](https://github.com/zendframework/zend-memory/pull/11))
- [x] zend-modulemanager ([PR #38](https://github.com/zendframework/zend-modulemanager/pull/38))
- [x] zend-navigation ([PR #27](https://github.com/zendframework/zend-navigation/pull/27))
- [x] zend-paginator ([PR #20](https://github.com/zendframework/zend-paginator/pull/20))
- [x] zend-permissions-rbac ([PR #12](https://github.com/zendframework/zend-permissions-rbac/pull/12))
- [x] zend-progressbar ([PR #17](https://github.com/zendframework/zend-progressbar/pull/17))
- [x] zend-psr7bridge ([PR #8](https://github.com/zendframework/zend-psr7bridge/pull/8))
- [x] zend-serializer ([PR #17](https://github.com/zendframework/zend-serializer/pull/17))
- [x] zend-server ([PR #13](https://github.com/zendframework/zend-server/pull/13))
- [x] zend-session ([PR #40] (https://github.com/zendframework/zend-session/pull/40))
- [x] zend-stratigility ([PR #38](https://github.com/zendframework/zend-stratigility/pull/58))
- [x] zend-test ([PR #22](https://github.com/zendframework/zend-test/pull/22))
- [x] zend-uri ([PR #4](https://github.com/zendframework/zend-uri/pull/4))
- [ ] zend-validator ([PR #79](https://github.com/zendframework/zend-validator/pull/79))
- [x] zend-view ([PR #59](https://github.com/zendframework/zend-view/pull/59))

## Tasks for each component

- [ ] Rename documentation files to remove component-specific prefix (e.g., `zend.db.`).
- [ ] Switch from Bookdown to MkDocs configuration (i.e., convert `doc/bookdown.json` into a valid `doc/mkdocs.yml` file; look at how other components accomplish this for ideas).
- [ ] Edit documentation for formatting and content (there may already be pull requests for many of these tasks); ensure documentation is consistent between components!
- [ ] Symlink `README.md` to `doc/book/index.md`.
- [ ] Create a `doc/book/index.html` placeholder page (typically, copy and edit one from another component).
- [ ] Add `doc/html/` and `zf-mkdoc-theme/` to the `.gitignore` file.
- [ ] Update `.travis.yml` to add in the documentation automation; see other components for how this is done.
- [ ] Submit a pull request with the changes.