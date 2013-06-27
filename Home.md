# OpenOLAT

This repository contains a clone of the official OpenOLAT hg repository in the master branch.

The repository is updated automatically every two hours. If this fails and some new changes are missing, feel free to create an issue for it or contact me directly.

```sh
git checkout master
```

## [SimpleShibboleth](wiki/SimpleShibboleth) authenticator

Because the included Shibboleth authenticator was too complicated and had some hardcoded values for swiss universities, we decided to write our own simple authenticator. It can be included entirely using spring and providing the necessary config in olat.local.properties. See the included README for more details.

```sh
git checkout shibboleth
```

## [xman](http://pcai042.informatik.uni-leipzig.de/~swp13-olat) exam management and registration

The xman extension (OpenOLAT-PA) provides a new repository entry `Exam` which can be used to provide registration for oral and written exams for students. It includes some nice additions like earmarking (lecturer must approve registration) and electronic student files which record all previous exams including their marks and comments by the lecturer.

```sh
git checkout xman
```

There is a [user manual](https://github.com/klemens/xman-manual-de) and a [css snippet](wiki/xman-css) to hide non-exam related items in the OpenOLAT user interface.
