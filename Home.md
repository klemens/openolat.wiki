Besides the clone of the official [OpenOLAT](http://www.openolat.org/) hg [repository](http://hg.openolat.org/openolat/) this git repository contains some other extensions developed at Leipzig University and Leipzig University of Applied Sciences (HTWK).

## [OpenOLAT](http://www.openolat.org/)

The repository is [updated automatically](wiki/Automatic-OpenOLAT-update) every two hours. If this fails and some new changes are missing, feel free to create an issue for it or contact me directly.

```sh
git checkout master
```

**Note**: Because the project is configured to generate build-numbers form the underlying hg repository, you cannot directly compile from a git clone unless you apply this patch: [Change_repository_type_to_git.patch](wiki/Change_repository_type_to_git.patch)

## [Autolat](https://github.com/klemens/openolat/tree/autolat/src/main/java/de/htwk/autolat/)

[Autotool](http://www.imn.htwk-leipzig.de/~waldmann/autotool/) integration for OpenOLAT. See the included [README](https://github.com/klemens/openolat/blob/autolat/src/main/java/de/htwk/autolat/README.md) for more details.

```sh
git checkout autolat
```

## [SimpleShibboleth](https://github.com/klemens/openolat/tree/shibboleth/src/main/java/de/unileipzig/shibboleth) authenticator

Because the included Shibboleth authenticator was too complicated and had some hardcoded values for swiss universities, we decided to write our own simple authenticator. It can be included entirely using spring and providing the necessary config in olat.local.properties. See the included [README](https://github.com/klemens/openolat/blob/shibboleth/src/main/java/de/unileipzig/shibboleth/README.md) for more details.

```sh
git checkout shibboleth
```

## [UserInfoInterceptor](https://github.com/klemens/openolat/tree/userInfoInterceptor/src/main/java/de/unileipzig/UserInfoInterceptor)

If you use a login mechanism that does not provide the name (and student number) of an user, this interceptor forces the user to enter this information upon first login. See the included [README](https://github.com/klemens/openolat/blob/userInfoInterceptor/src/main/java/de/unileipzig/UserInfoInterceptor/README.md) for more details.

```sh
git checkout userInfoInterceptor
```

## [xman](https://github.com/klemens/openolat/tree/xman/src/main/java/de/unileipzig/xman) exam management and registration

The xman extension (OpenOLAT-PA) provides a new repository entry `Exam` which can be used to provide registration for oral and written exams for students. It includes some nice additions like earmarking (lecturer must approve registration) and electronic student files which record all previous exams including their marks and comments by the lecturer.

Unfortunately only a German translation is available currently, but an English one is planed!

```sh
git checkout xman
```

There is a german [user manual](http://pcai042.informatik.uni-leipzig.de/~swp13-olat/files/Handbuch.pdf) ([source](https://github.com/klemens/xman-manual-de)) and a [css snippet](wiki/xman-css) to hide non-exam related items in the OpenOLAT user interface.
