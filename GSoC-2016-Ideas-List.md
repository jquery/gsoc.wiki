This is the jQuery Foundation's ideas list for Google Summer of Code **2016**.

If you're an interested student, [check out our Getting Started page](https://github.com/jquery/gsoc/wiki/Getting-started-for-students). For some further guidance, [this brief guide](http://www.di.ens.fr/~baghdadi/TXT_blog/5_advices_to_get_your_proposal_accepted.lyx.html) might help. Or [this more recent, not-so-brief one](http://danielpocock.com/getting-selected-for-google-summer-of-code-2015). For general guidelines to contributing to jQuery Foundation projects, visit our [Contribute to jQuery](http://contribute.jquery.org/) site.

# Ideas

These are grouped by project, then sorted by required skill level.

## [jQuery Mobile](https://jquerymobile.com/) - Bug Hunt

Brief explanation: jQuery Mobile currently has a large backlog of un-triaged, unfixed, or stale issues. We are looking for someone to take ownership of the issue tracker and clean up its current state. This person will need to be comfortable working with a large diverse group of people both part of the team and community members. Candidates should be comfortable with
* Use of GitHub issue tracker
* Responding to community members who have opened bugs
* Diagnosing and reproducing bug reports
* Fixing basic JS and CSS issues
* Working both independently and with a team

Expected results: Reduce the jQuery Mobile issue back log to a manageable state ( < 100 open issues ) and label and organize remaining issues.

Knowledge prerequisite:
HTML, JS, CSS

Skill level: novice - medium

Mailing list or IRC channel: `#jquery-ui` on freenode

Mentors: [Alexander Schmitz](https://github.com/arschmitz), [Jörn Zaefferer](https://github.com/jzaefferer)

## [jQuery Mobile](https://jquerymobile.com/) - Bug Hunt

Brief explanation: jQuery Mobile currently has a large backlog of un-triaged, unfixed, or stale issues. We are looking for someone to take ownership of the issue tracker and clean up its current state. This person will need to be comfortable working with a large diverse group of people both part of the team and community members. Candidates should be comfortable with
* Use of GitHub issue tracker
* Responding to community members who have opened bugs
* Diagnosing and reproducing bug reports
* Fixing basic JS and CSS issues
* Working both independently and with a team

Expected results: Reduce the jQuery Mobile issue back log to a manageable state ( < 100 open issues ) and label and organize remaining issues.

Knowledge prerequisite:
HTML, JS, CSS

Skill level: novice - medium

Mailing list or IRC channel: `#jquery-ui` on freenode

Mentors: [Alexander Schmitz](https://github.com/arschmitz), [Jörn Zaefferer](https://github.com/jzaefferer)

## [jQuery Mobile](http://jquerymobile.com) - Update touch gestures to use Hammer.js

Brief explanation: Currently jQuery Mobile uses its own custom set of gesture events. We would like to switch to using the more robust Hammer.js library for gesture event support. This task is to update the library to depend on Hammer.js and to remove all use of our custom events and replace them with Hammer.js events.

Expected results: All custom touch events replaced with Hammer.js equivalent. 

Knowledge prerequisite: JavaScript

Skill level: medium

IRC channel: #jqueryui-dev

Mentors: [Gabriel Schulhof](https://github.com/)), [Alexander Schmitz](https://github.com/arschmitz))

## [jQuery UI](http://jqueryui.com) - Native select button

Brief explanation: jQuery UI has a custom selectmenu widget. We would like to add support for native select with styled button. This will be mostly useful on mobile devices where the soft keyboard select may be more user friendly especially with long lists. jQuery Mobile does something similar to this now.

Expected results:
Implement a native version of the selectmenu with a custom button. 
Knowledge prerequisite: JS, CSS, HTML, Knowledge of accessibility tools like screen readers a plus

Skill level: Medium

Mailing list or IRC channel: `#jquery-ui` on freenode

Mentors: [Alexander Schmitz](https://github.com/arschmitz), 

## [PEP](https://github.com/jquery/pep) - W3C test suite

Brief explanation: PEP is a polyfill for the W3C pointer events spec. to ensure the polyfill is complete we would like to run against the official W3C test suite as part of our CI. This task to to finish hooking these tests into our test suite which automates the manual W3C tests via webdriver.

Expected results: 100% test coverage for the W3C pointer events test suite

Knowledge prerequisite: JS, testing, Knowledge of webdriver, Pointer events, touch events a plus

Skill level: medium - high

Mailing list or IRC channel: `#pep` on freenode

Mentors: 

## [QUnit](http://qunitjs.com/) - Standard reporter interface

Brief explanation: We want to provide a reporter interface that we can share with other testing tools like Jasmine and Mocha, to make it easier for integration tools - like Karma, browserstack-runner, grunt plugins - to hook into QUnit and other tools. Anyone writing a new JavaScript testing tool should be encouraged to provide the same interface, making it more reasonable to support these tools. [QUnit issue #531](https://github.com/jquery/qunit/issues/531) has more details. The [js-reporters](https://github.com/js-reporters/js-reporters) repo contains a draft specifiction as well as adapters for various frameworks. This requires communication with the QUnit team, as well as the maintainers and contributors of other open-source projects. 

Expected results: Implementing the js-reporters specification in QUnit, figuring out the missing details along the way. And at least one pull requests to use that interface (with the existing adapters) in integration tools like [Karma](https://github.com/karma-runner/karma) or [browserstack-runner](https://github.com/browserstack/browserstack-runner/). Gaining contributors to the js-reporters project will be a big plus.

Knowledge prerequisite: JavaScript, unit testing, GitHub

Skill level: medium

IRC channel: #jquery-dev on Freenode

Mentors: [Jörn Zaefferer](https://github.com/jzaefferer), [Leo Balter](https://github.com/leobalter)

## [commitplease](https://github.com/jzaefferer/commitplease) - Support various commit message formats presets

Brief explanation: Commitplease is a tool used in various jQuery Foundation projects (and elsewhere) to validate git commit message as the git user enters them on the command line. This leads to consistent commit messages, which helps with debugging and automatically generating changelogs. The current version of commitplease allows some customizations, but not enough to support for example the [Angular commit message format](https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#commit). The goal of this is to extend commitplease to support that format and others, as presets, similar to how [jscs](http://jscs.info/) uses presets. Related issues should be addressed along the way.

Expected results: An implementation of the Angular commit message format in the existing commitplease validator module (addressing issue [#43](https://github.com/jzaefferer/commitplease/issues/43). Adoption of that new feature in a few projects, like angular itself.

Knowledge prerequisite: JavaScript, node.js, communicating and collaborating with open-source projects

Skill level: medium

Mailing list or IRC channel: #jquery-dev

Mentors: Mentors: [Jörn Zaefferer](https://github.com/jzaefferer), [Alexander Schmitz](https://github.com/arschmitz)


## [Chassis](http://css-chassis.com/) - Components for CSS Framework and Javascript Libraries

Brief explanation: Chassis is creating open standards designed for CSS libraries, JavaScript UI libraries, and web developers in general. Chassis is developing base styles and designing markups that can be easily shared across various javascript libraries. 

This project will include working on styles and markup of some common components of  css framework like Grids and Forms and some UI components like tabs, panels, menus, modals and popups. This task may include the need to evaluate the components for ease of integration into libraries, proper accessibility, and rendering performance. Applicants for this project will be expected to showcase their abilities either by contributing code to the Chassis repo or providing some sample work.  Examples of possible sample work can be found below:

* [Apple's Calculator](http://codepen.io/sfrisk/pen/BymJer)
* [Button Hover Effects](http://codepen.io/kristyjy/pen/adXxax)
* [Search Bar Animation](http://codepen.io/kristyjy/pen/zGOXYb)

All Code samples will be expected to work in Safari, Chrome, Firefox, IE 11, IE 10

Expected results: Styling for basic css framework components like grid, and javascript library components like tabs, menus, with, preferably, a working example with jquery-ui or jquery-mobile. At least five components must be completed as part of the project.

Knowledge prerequisite: html, javascript, css, scss, designing skills, jquery-ui/jquery-mobile. 

Skill level: medium - high

IRC channel: #css-chassis on Freenode

Mentors: [Rohit Mulange](https://github.com/geekman-rohit), [Sarah Frisk](https://github.com/sfrisk)

## [Chassis](http://css-chassis.com/) - Chassis website with Theme and Template Library

Brief explanation: Chassis is creating open standards designed for CSS libraries, JavaScript UI libraries, and web developers in general. Chassis currently needs a website with documentation, tutorials which also showcases the use of chassis using some starter templates and alternative themes.  

This Project will include designing and developing the website, starter templates that showcase basic usage of Chassis and alternative themes for chassis. Applicant to this project may also have to help with writing documentation for Chassis and website content. 

The chassis website should preferably reuse the existing jQuery foundation infrastructure where possible for the website. (Please see [jquery-wp-content](https://github.com/jquery/jquery-wp-content)). 

Applicants must showcase their web design skills by providing sample work (eg. A fully working website they designed and made, a sample Wordpress theme, etc)

Expected results: A Chassis website including documentation, tutorials, and at least one starter template and one chassis theme.

Knowledge prerequisite: html, javascript, css, scss, designing skills

Skill level: medium - high

IRC channel: #css-chassis on Freenode

Mentors: [Rohit Mulange](https://github.com/geekman-rohit), [Sarah Frisk](https://github.com/sfrisk)


## [jQuery Learning Center](http://learn.jquery.com/) - Interactive tutorials for learn and other sites

Brief explanation: We would like to develop a framework for the development and presentation of interactive tutorials. The system should contain some teaching material followed by a list of tasks that should be completed by the student to test their knowledge on the material presented. The teaching material could consist of videos and/or pdf slides. Each task that should be completed by the student will have hints that the student can reveal if they get stuck. The system should detect when the student has completed the task successfully, and offer the possibility to view the correct solution. Please see the corresponding [Github issue](https://github.com/jquery/learn.jquery.com/issues/641) 

Expected results: A new information architecture to create, organize and interact with our tutorials.

Knowledge Prerequisite: JavaScript, HTML, CSS, basic understanding of information architecture

Skill level: medium to high

IRC channel: #jquery-content on Freenode

Mentors: [Anne-Gaelle Colom] (https://github.com/agcolom), [Aurelio De Rosa](https://github.com/AurelioDeRosa)

## [Hammer.js](https://hammerjs.github.io) - Module System
Brief explanation: Hammer.js is currently not using any typeof module system for managing the different files and components within the library. We would like to switch to use ES6 modules for managing the files that make up hammer.js along with this we would like the build updated to be able to exclude different recognizers or input types. 

Expected results: Hammer.js and its build process are converted completely to use ES6 Modules and the build updated to be able to exclude optional recognizers or input types.

Knowledge prerequisite: JS

Skill level: Medium

Mailing list or IRC channel: [Hammer.js on Slack](https://hammerjs.herokuapp.com/) or hammerjs.irc.slack.com on irc

Mentors: [Chris Thoburn](https://github.com/runspired), [Alexander Schmitz](https://github.com/arschmitz)

## [Hammer.js](https://hammerjs.github.io) - Testing update
Brief explanation: The Hammer.js test suite has become outdated. The test suite needs to be updated and gaps in coverage filled in. We also need to start testing on multiple browsers as part of the CI process including adding functional testing. We are looking for someone that would like to overhaul and update our test suite to a modern Unit testing framework and add functional test.

Expected results: Hammer.js tests will be updated to lastest unit testing framework and have functional tests added.
Knowledge prerequisite: JS, HTML, Testing

Skill level: Medium

Mailing list or IRC channel: [Hammer.js on Slack](https://hammerjs.herokuapp.com/) or hammerjs.irc.slack.com on irc

Mentors: [Chris Thoburn](https://github.com/runspired), [Alexander Schmitz](https://github.com/arschmitz)

## [Hammer.js](https://hammerjs.github.io) - Website and api facelift
Brief explanation: The Hammer.js website and api documentation need a facelift and a modernized build process. The current website has been around for several years and has become a bit dated. We want someone to redesign and rebuild our website and api documentation to give it a new fresh look and make it easier to use. 

The current website also uses make to build and has several manually installed dependencies. We would like to update this to use a modern node build process and task runner as part of this process.

Expected results: A new redesigned website and api documentation for hammer.js and new modern node based build process for it.
Knowledge prerequisite: JS, HTML, Testing

Skill level: Medium

Mailing list or IRC channel: [Hammer.js on Slack](https://hammerjs.herokuapp.com/) or hammerjs.irc.slack.com on irc

Mentors: [Chris Thoburn](https://github.com/runspired), [Alexander Schmitz](https://github.com/arschmitz)
--

# Blue Sky proposals

We invite students to propose their own ideas. These need to fit into the scope of an existing [jQuery Foundation project](https://jquery.org/projects/). If you're not sure if something fits or not, [find us on IRC](http://irc.jquery.org/) and we can discuss your idea. When you have something to propose, use the following template.

## [project]

Brief explanation:

Expected results:

Knowledge prerequisite:

Skill level: (novice, medium, high)

Mailing list or IRC channel:

Mentors:

When adding an idea to this section, please try to include the following data:
* if the application is not widely known, a description of what it does and where its code lives
* a brief explanation
* the expected results
* pre-requisites for working on your project
* if applicable, links to more information or discussions
* mailing list or IRC channel for your application/library/module
* your name and email address for contact (if you're willing to be a mentor)