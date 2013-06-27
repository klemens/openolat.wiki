# OpenOLAT

This repository contains a clone of the official OpenOLAT hg repository in the master branch.

The repository is updated automatically every two hours. If this fails and some new changes are missing, feel free to create an issue for it or contact me directly.

### Clone OpenOLAT
```sh
git clone git://github.com/klemens/openolat-pa.git
```

## Simple Shibboleth authenticator

Because the included Shibboleth authenticator was too complicated and had some hardcoded values for swiss universities, we decided to write our own simple authenticator. It can be included entirely using spring and providing the necessary config in olat.local.properties. See the included README for more details.

### Clone SimpleShibboleth
Use `checkout shibboleth` if you already cloned the repository. Otherwise use the following command to clone OpenOLAT including the authenticator:
```sh
git clone git://github.com/klemens/openolat-pa.git -b shibboleth
```

## PA extension (xman)

The OpenOLAT-PA extension is developed in the xman branch. For more information, see http://pcai042.informatik.uni-leipzig.de/~swp13-olat

### Clone xman
Use `checkout xman` if you already cloned the repository. Otherwise use the following command to clone OpenOLAT including xman:
```sh
git clone git://github.com/klemens/openolat-pa.git -b xman
```

### Only show exam relevant stuff
Use this css to hide all menu items that are not needed for exams.
```css
/* Hide other learning ressources */
li.o_sel_repo_search_generic,
li.o_sel_repo_my_student,
li.o_sel_repo_my_teacher,
li.o_sel_repo_course,
li.o_sel_repo_cp,
li.o_sel_repo_scorm,
li.o_sel_repo_wiki,
li.o_sel_repo_podcast,
li.o_sel_repo_blog,
li.o_sel_repo_portfolio,
li.o_sel_repo_test,
li.o_sel_repo_survey,
li.o_sel_repo_sharefolder,
li.o_sel_repo_glossary {
    display: none !important;
}

/* Hide unnecessary function on home */
li.o_sel_portal,
li.o_sel_calendar,
li.o_sel_notifications,
li.o_sel_bookmarks,
li.o_sel_userfolder,
li.o_sel_notelist,
li.o_sel_Mail,
li.o_sel_effstatements,
div#ddportfolioParent {
    display: none !important;
}
/* This hack should be replaced */
a[title='Visitenkarte anderer Benutzer'] {
    display: none !important;
}

/* Hide tabs groups and usermanagement */
li.o_site_groupsmanagement,
li.o_site_groups {
    display: none !important;
}

/* Hide social buttons and user counter */
div#b_share,
span#b_counter {
    display: none !important;
}

/* Hide links to creation of other learning ressources */
a.o_toolbox_course,
a.o_toolbox_content,
a.o_toolbox_wiki,
a.o_toolbox_podcast,
a.o_toolbox_blog,
a.o_toolbox_portfolio,
a.o_toolbox_test,
a.o_toolbox_sharedfolder,
a.o_toolbox_questionnaire,
a.b_toolbox_doc,
a.o_toolbox_scorm,
a.o_toolbox_glossary {
    display: none !important;
}

/* Icon for exman in toolbox
   Image by bocian (http://rzeszutek.net/) in Public Domain
   from http://openclipart.org/detail/60307/student-hat-rmx-by-bocian */
a.o_toolbox_exam,
a.b_with_small_icon_left.o_Exam_icon,
a.b_with_small_icon_left.o_Exam_icon_closed,
span.o_Exam_icon,
span.o_Exam_icon_closed {
    background-image: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAADdgAAA3YBfdWCzAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAAAVdEVYdFRpdGxlAFN0dWRlbnQgaGF0IHJteP/RUPsAAAANdEVYdEF1dGhvcgBib2NpYW7jFtSXAAAAIXRFWHRDcmVhdGlvbiBUaW1lADIwMTAtMDUtMTRUMTQ6NDY6MzQtLfEcAAAARHRFWHRTb3VyY2UAaHR0cDovL29wZW5jbGlwYXJ0Lm9yZy9kZXRhaWwvNjAzMDcvc3R1ZGVudC1oYXQtcm14LWJ5LWJvY2lhbmR63NgAAABJdEVYdENvcHlyaWdodABQdWJsaWMgRG9tYWluIGh0dHA6Ly9jcmVhdGl2ZWNvbW1vbnMub3JnL2xpY2Vuc2VzL3B1YmxpY2RvbWFpbi9Zw/7KAAABjklEQVQ4jdWTsUtbYRTFz/3y3gvJeyGSNNZ0KGkLNkEioktmKY5uWTo5+RdY6Nqh/0HGBoeunUsnhxqJoCKUgoM1gyaQhEIaSXl5T7/vdEiRCIEI4uDdz49zzr1XSOI+o+6lfnDAy9dL1jSAjHcwX1h8box5I0qVDFWRxDIglySOlbJ+Gl7/0EbtEtK4OD0kAEi+sLBOygaBEiFZUmAnogAIQICAGAYhtBFAFEgBIX0CB6R8FJLIF4orthvdSL5IvQ0HYap33ofRxMicgMaAIgAAw8gJIdsEPjdPD9s3EbbqH/LXPoPv776+73R/b0bjiZEDjISOreDG7M7Rwf7cxBKL6fzc02H81bPs7G6/18XgTxvm6i8sCZF0BYmYgr4aztTr9dhEQMqK/9JR5HK53LHneT5IUIdQ0P89AI7jnDWbzXAccLOmb42dRCqTLlUqlU++76+1Wq3VIAgWLctyPc/rOY5zlMlkvpTLZT0REBH7CYgVAKhWqzUAtWk3cCtCuubuaUbW7iIaH3n8z/QPZXul989DXCgAAAAASUVORK5CYII=");
}
```