This is the jQuery Foundation's ideas list for Google Summer of Code 2015.

If you're an interested student, [check out our Getting Started page](https://github.com/jquery/gsoc/wiki/Getting-started-for-students). For some further guidance, [this brief guide](http://www.di.ens.fr/~baghdadi/TXT_blog/5_advices_to_get_your_proposal_accepted.lyx.html) might help. Or [this more recent, not-so-brief one](http://danielpocock.com/getting-selected-for-google-summer-of-code-2015). For general guidelines to contributing to jQuery Foundation projects, visit our [Contribute to jQuery](http://contribute.jquery.org/) site. When applying, consider using [this template](https://code.google.com/p/openintents/wiki/GSoCApplication) (adjust accordingly).

# Ideas

These are grouped by project, then sorted by required skill level.

## [jQuery UI](http://jqueryui.com/) - new demo system

**Please note: We already have several students working on proposals for this. We suggest you pick something else from the list, or suggest your own idea (see bottom of page for blue sky proposals)**

Brief explanation: Demonstrating how to use the widgets, interactions and effects of jQuery UI is an integral part of the library. While there are existing demos, there is huge potential for improving these. There are almost no real-world demos, which could be built. Instead of forcing users to copy code to somewhere else, in order to experiment with it, we'd like to integrate `jsbin.com`, to make it trivial to edit each demo. [jqueryui.com issue #96](https://github.com/jquery/jqueryui.com/issues/96) has more details.

Expected results: A new information architecture to organize and browse our demos, between real-world demos and technical demos that show each aspect of a widget's API. Or the implemented `jsbin.com` integration. The latter should be reusable for other projects inside (jQuery Mobile, Chassis) and outside of the jQuery Foundation.

Knowledge prerequisite: JavaScript, HTML, CSS, some experience with information architecture will help

Skill level: novice to medium

IRC channel: #jqueryui-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))


## [jQuery UI](http://jqueryui.com/) - interactions rewrite

Brief explanation: Since touch events were first introduced, jQuery UI users wanted to use interactions, like draggable or sortable, on touch screens. Due to patent and design issues around touch events, jQuery UI never directly supported those. In 2014, the jQuery Foundation adopted the PointerEvents Polyfill (PEP), sending a strong signal in support for PointerEvents. The next step is to update our interactions to use PointerEvents directly, while using PEP to provide the necessary support. There are also plans for improving the APIs of all interactions, making them simpler and more flexible. The [wiki page for interactions](http://wiki.jqueryui.com/w/page/50166448/Interaction) has more details.

Expected results: Tackle one of the several tasks available here: Update the interactions branch to use only Pointer Events (instead of mouse/touch/pointer), while loading PEP. Help improving PEP itself, e.g. to extend support to IE8. Implement the draggable API redesign. Help redesign the other interactions, along with their implementation.

Knowledge prerequisite: JavaScript (DOM events), unit testing

Skill level: medium to high

IRC channel: #jqueryui-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [jQuery UI](http://jqueryui.com/) - slider rewrite

Brief explanation: The jQuery UI slider widget has accumulated a lot of technical debt over the years. Along with various bugs we also learned about design shortcomings, and we want to address all of that in a rewrite. We also want to merge this widget with the one in jQuery Mobile, replacing theirs. One idea is to split the widget into three parts: A slider widget with a single thumb, a rangeSlider widget (mirroring the range option in the current slider) and a multiSlider, supporting any number of thumbs.

Expected results: Come up with a proposal for a new API, involving just one widget as now, or multiple as suggested above. Start implementing that new API, addressing existing bugs and making sure it can also be used in jQuery Mobile.

Knowledge prerequisite: JavaScript (DOM APIs, jQuery), HTML, CSS, unit testing, basic understanding of ARIA will help

Skill level: medium to high

IRC channel: #jqueryui-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))


## [QUnit](http://qunitjs.com/) - Better diff output

Brief explanation: QUnit's HTML reporter (the user interface in the browser) can be super helpful when debugging test failures. It shows a diff between the actual and expected values of most assertions. Sometimes those diffs are too big or otherwise messed up. We want to improve this with a better diff implementation, along with some QUnit-specific optimizations. The [QUnit issue #364](https://github.com/jquery/qunit/issues/364) has more details.

Expected results: A new release of QUnit which includes one or more improvements to QUnit's diff implementation.

Knowledge prerequisite: JavaScript, HTML, unit testing

Skill level: novice to medium

IRC channel: #jquery-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), Leonardo Balter ([leobalter](https://github.com/leobalter))

## [QUnit](http://qunitjs.com/) - Standard reporter interface

Brief explanation: We want to provide a reporter interface that we can share with other testing tools like Jasmine and Mocha, to make it easier for integration tools - like Karma, browserstack-runner, grunt plugins - to hook into QUnit and other tools. Anyone writing a new JavaScript testing tool should be encouraged to provide the same interface, making it more reasonable to support these tools. [QUnit issue #531](https://github.com/jquery/qunit/issues/531) has more details. The [js-reporters](https://github.com/js-reporters/js-reporters) repo contains some initial work in this area.

Expected results: A js-reporter specification with enough detail to be implemented by QUnit and at least one other framework, along with at least pull requests to use that interface in integration tools.

Knowledge prerequisite: JavaScript, unit testing

Skill level: medium

IRC channel: #jquery-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), James M. Greene ([jamesmgreene](https://github.com/jamesmgreene))

## [QUnit](http://qunitjs.com/) - Support for nested suites

Brief explanation: QUnit currently only supports flat hierachies for specifying tests, while other tools support nesting suites and modules on multiple levels. This nesting can help with structuring unit tests into logical chunks that are easier to understand, e.g., by more closely mirroring the structure of the program under test. [QUnit issue #543](https://github.com/jquery/qunit/issues/543) has more details.

Expected results: Progress on the API discussion and improvements to the [existing prototype implementation](https://github.com/jquery/qunit/pull/670), preferably finishing the feature and documenting it.

Knowledge prerequisite: JavaScript, unit testing

Skill level: medium

IRC channel: #jquery-dev on Freenode

Mentors: Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer)), James M. Greene ([jamesmgreene](https://github.com/jamesmgreene))

## [Globalize](https://github.com/jquery/globalize/) - Non-gregorian calendars

Brief explanation: Globalize is an i18n library that supports formatting and parsing dates. Currently, gregorian is the only supported calendar. Although gregorian is the most widely used calendar, there are other ones. Since we believe in the accessible web, we want to support them as well. [Globalize issue #320](https://github.com/jquery/globalize/issues/320) has more details.

Expected results: Formatting and parsing dates for locales that use non-gregorian calendars.

Knowledge prerequisite: JavaScript, Mathematics (basic algebra), some experience with i18n will help.

Skill level: novice to medium

IRC channel: #globalize on Freenode

Mentor: Rafael Xavier ([rxaviers](https://github.com/rxaviers)), Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer))

## [Globalize](https://github.com/jquery/globalize/) - Runtime code (smaller and quicker) for production

Brief explanation: Suppose we need a plural function for English, i.e., we need a function that given a number, outputs its plural form. So, in order to get that we need the English plural rules (from CLDR) and the library code to parse those rules in order to generate a simple function like this `function( count ){ return count == 1 ? "one" : "other"; }`. In the end, this tiny thing is what matters. What if we could precompile that at build time and get it deployed to the production bundle? [Globalize issue #398](https://github.com/jquery/globalize/issues/398) has more details.

Expected results: Generate runtime code for production environment. The runtime code should be smaller and runs faster than the full library.

Knowledge prerequisite: JavaScript

Skill level: medium

IRC channel: #globalize on Freenode

Mentor: Rafael Xavier ([rxaviers](https://github.com/rxaviers)), Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer))

## [Globalize](https://github.com/jquery/globalize/) - Performance tests

Brief explanation: Globalize's new features and bug fixes are implemented incrementally one at a time. Each change is reviewed before it gets merged into master. Part of the review process is making sure the change introduces no regressions, doesn't add excessive bytes to the library, and doesn't harm performance. The first is checked automatically via our unit and functional tests. The second is assisted with a command line task that summarizes the gzipped bytes difference between two or more branches of interest. The third one is what we're looking for. We're want to compare how fixes or changes affect the performance of the library. [Globalize issue #397](https://github.com/jquery/globalize/issues/397) has more details.

Expected results: Create a performance test suite for Globalize. Compare performance metrics (benchmark) between two different branches.

Knowledge prerequisite: JavaScript, Node.js, Mathematics, some experience with performance testing will help.

Skill level: medium to high

IRC channel: #globalize on Freenode

Mentor: Rafael Xavier ([rxaviers](https://github.com/rxaviers)), Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer))

## [Globalize](https://github.com/jquery/globalize/) - Use native Ecma-402 implementation

Brief explanation: Globalize doesn't use native Ecma-402 yet, which could potentially improve date and number formatting performance. We need to investigate the compatability between Globalize and Ecma-402, the support for it in browsers and elsewhere (nodejs), the locale coverage, etc. [Globalize issue #399](https://github.com/jquery/globalize/issues/399) has more details.

Expected results: Figure out whether native Ecma-402 could be used reliably to improve Globalize's performance. In case it does, architect and implement a solution.

Knowledge prerequisite: JavaScript

Skill level: high

IRC channel: #globalize on Freenode

Mentor: Rafael Xavier ([rxaviers](https://github.com/rxaviers)), Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer))

## [scijs](https://github.com/scijs): Bindings

Brief explanation: Building a collection of high-performance numerical computing tools for the browser. This will be achieved by transpiling appropriate C/C++ libraries via emscripten.

Expected results: To have a lean library of general-interest numerical computing functions to be used inside the Browser which can be used in areas such as statistics, data visualisation, image and audio processing. In particular, algorithms of the library will prove useful in improving speed of front-end displays, e.g. responsive interfaces and allowing novel web applications. The project hopes to advance the web by building a bridge between front-end development and the scientific community.

Knowledge prerequisite: JavaScript, C, C++

Skill level: medium

IRC channel: #scijs on Freenode

Mentor: Mikola Lysenko ([mikolalysenko](https://github.com/mikolalysenko)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [scijs](https://github.com/scijs):  Native JS algorithms

Brief explanation: The goal of SciJS is to create an ecosystem for numerical computing in JavaScript.  To complement the efforts in binding/porting existing libraries, we would also like to develop native idiomatic JavaScript implementations of some commonly used functionality in parallel, both to supplement education and to facilitate the research of new techniques which may be more adapted to the browser environment.

Expected results: The goal for this project would be to implement some basic functions for working with dense matrices.  In order of priority, the goal would be to create 1. a robust linear solver, 2. fast code for linear least squares fitting, 3. singular value decomposition.  Time permitting, other linear algebra tools including various matrix factorizations, convex optimization tools or sparse solvers could be attempted.  Each piece of functionality would be implemented as an independent module and published to npm.

Knowledge prerequisite: JavaScript, Linear algebra, Numerical methods

Skill level: medium

IRC channel: #scijs on Freenode

Mentor: Mikola Lysenko ([mikolalysenko](https://github.com/mikolalysenko)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Styling Components for JS Libraries

Brief explanation: One of the goals of Chassis is to provide base styles and markup, that can be shared across many JavaScript libraries. Some library-specific layer may be necessary, so we want to explore this topic actively with input from existing libraries. Components should include common things like tabs, menus, modal windows, etc. Part of creating these components will include the need to evaluate the components for ease of integration into libraries, proper accessibility, and rendering performance. This task will require strong communication and organization skills. This task will require coordination between both chassis team members, and representatives of other projects.

Expected results: Styled commonly used components, preferably with an example of it working with a major JS framework (jQuery Mobile, jQuery UI, Angular, Ember, etc)

Knowledge prerequisite: CSS, HTML, JavaScript

Skill level: novice to medium

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Create a Pattern Library of Chassis components

Brief explanation: Create a pattern library of all components for Chassis (including form elements, typography, and the CSS components for JS frameworks) all on one page. This will help for developing and testing the library, and can provide a quick overview for users. It might be possible to generate this page from inline documentation, using tools like hologram or StyleDocco. More details in the issue tracker. This will also tie into testing in several different ways, so it will require knowledge of basic testing practices, for integration into those efforts.

Expected results: An organized, searchable page (or set of pages), of the Chassis components, potentially generated from inline documentation.

Knowledge prerequisite: CSS, HTML, JavaScript

Skill level: medium

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Work on the Chassis website, adding demos, tutorials, and API documentation

Brief explanation: Since Chassis is looking to not only set standards for CSS, but also be compatible with multiple JS frameworks. For that we need documentation, demos, and tutorials. Chassis needs a website to help get the word out and give a place to point both potential users and contributors at. We would like to re-use the existing jQuery foundation infrastructure where possible for this, using jquery-wp-content https://github.com/jquery/jquery-wp-content. jQuery Foundation have always prided themselves on the quality of the documentation. We need to work on the best way to document Chassis as its needs differer from other foundation projects being CSS based. Investigate other css frameworks and work on a reusable way to best document chassis.

Expected results: Documentation on existing Chassis components, including examples of how to use them with different JavaScript frameworks.

Knowledge prerequisite: CSS, SCSS, HTML, JavaScript

Skill level: medium

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Themes: Using the base classes for form elements/typography/components, come up with different implementations

Brief explanation: Create multiple themes using the Chassis framework using the existing base classes. To encourage use of a variety of themes and custom theme development create a variety of starter themes for chassis. These could be as simple as a variation on the base theme using custom themeroller settings ( http://jqueryui.com/themeroller/ see gallery ) or as complex as a from scratch new implementation.

Expected results: At least one complete alternative theme for Chassis.

Knowledge prerequisite: CSS, SCSS, HTML, JavaScript, visual design

Skill level: medium

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Create a theme for a CMS that implements Chassis

Brief explanation: In order to help expedite adoption of Chassis, we would like to have a few base themes for some major open source Content Management Systems that implement Chassis. This year we are hoping to target both Wordpress and Drupal. This task will require familiarity with CMS platforms to create proper integration into that frameworks theming system. Sticking with the multilayered approach of chassis, this should include both a barebones started theme and a fully styled theme, based on the Chassis base theme.

Expected results: A new base theme for either Drupal or Wordpress that is ready for use.

Knowledge prerequisite: CSS, HTML, JavaScript, PHP

Skill level: medium to high

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [Chassis](https://github.com/jquery/css-chassis) - Create a theme roller for Chassis

Brief explanation: Create a theme roller for Chassis, that is to replace the theme roller for both jQuery Mobile and jQuery UI. For an example of what we mean by "theme roller" see: http://themeroller.jquerymobile.com More details on the issue tracker. This tool should provide the maximum amount of visual customization possible and reasonable in a GUI css tool, and should be implemented through the use of sass preprocessing. Ideally this would also implement contrast ratio checking for accessibility and suggest complementary colors similar to how the Kuler swatches work on the mobile theme roller. Additionally investigate porting this tool to a firefox / chrome extension to be able to do tweaks on your own actual site ( jQuery UI used to have a similar tool in a bookmarklet ).

Expected results: A theme roller for Chassis that allows you to customize existing Chassis components utilizing the existing SCSS variables.

Knowledge prerequisite: CSS, SCSS, HTML, JavaScript, PHP/node.js

Skill level: high

IRC channel: #css-chassis on Freenode

Mentors: Sarah Frisk ([sfrisk](https://github.com/sfrisk)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [jQuery Mobile](http://jquerymobile.com) - Upgrade and cleanup test suite

Brief explanation: In order to ensure maximum test coverage, on all supported platforms, the test suite needs an overhaul. The code needs to be upgraded to the QUnit 2.0 API, and the tests need to be converted to use promises, replacing `setTimeout`. At the same time it needs to be ensured full test suite passage on all supported devices on BrowserStack, to allow integration with existing CI services.

Expected results: A new test suite using the 2.0 QUnit API and passing on all supported devices via BrowserStack.

Knowledge prerequisite: HTML, JavaScript, CSS, unit testing

Skill level: medium to high

IRC channel: #jqueryui-dev

Mentors: Alexander Schmitz ([arschmitz](https://github.com/arschmitz)), Sarah Frisk ([sfrisk](https://github.com/sfrisk))

## [jQuery Mobile](http://jquerymobile.com) - Switch library to use pointerevents

Brief explanation: Currently the library abstracts mouse and touch events, with a plugin named vmouse. There is no direct support for Pointer Events. Implement Pointer Events throughout the library, to replace the vmouse plugin, and add [PEP (PointerEvents Polyfill)](https://github.com/jquery/pep/) to provide cross-browser coverage.

Expected results: Update the library to use Pointer Events and PEP.

Knowledge prerequisite: JavaScript (DOM events)

Skill level: medium to high

IRC channel: #jqueryui-dev

Mentors: Alexander Schmitz ([arschmitz](https://github.com/arschmitz)), Sarah Frisk ([sfrisk](https://github.com/sfrisk))

## [jQuery Mobile](http://jquerymobile.com) - Prototype JavaScript transition module

Brief explanation: Currently the library uses CSS transitions and animations. These have been found to be a less than ideal solution, compared to JavaScript based animations, for the libraries needs. Prototype a new transition module using JavaScript based animations, based on jQuery's animation module.

Expected results: A new JavaScript based transition module.

Knowledge prerequisite: JavaScript (timers, animations), CSS, HTML, basic understanding of performance testing

Skill level: medium to high

IRC channel: #jqueryui-dev

Mentors: Alexander Schmitz ([arschmitz](https://github.com/arschmitz)), Sarah Frisk ([sfrisk](https://github.com/sfrisk))

## [jQuery Learning Center](http://learn.jquery.com/) - Interactive tutorials for learn and other sites

Brief explanation: We would like to develop a framework for the development and presentation of interactive tutorials. The system should contain some teaching material followed by a list of tasks that should be completed by the student to test their knowledge on the material presented. The teaching material could consist of videos and/or pdf slides. Each task that should be completed by the student will have hints that the student can reveal if they get stuck. The system should detect when the student has completed the task successfully, and offer the possibility to view the correct solution. Please see the corresponding [Github issue](https://github.com/jquery/learn.jquery.com/issues/641) 

Expected results: A new information architecture to create, organize and interact with our tutorials.

Knowledge Prerequisite: JavaScript, HTML, CSS, basic understanding of information architecture

Skill level: medium to high

IRC channel: #jquery-content on Freenode

Mentors: Anne-Gaelle Colom ([agcolom](https://github.com/agcolom)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [jQuery Content](https://github.com/jquery/content) - Tracking of jQuery Issues on GitHub

Brief explanation: We would like to develop a system that tracks jQuery issues on GitHub, which would enable us to see how many issues and how many PRs are open and closed over time as well as their average age and age range. We would also like to have tracking per team (each repo falls under the responsibility of a team), and who opened and closed PRs and issues. More details can be found on the [content issue](https://github.com/jquery/content/issues/4)

Expected results: A visual tool to track the jQuery issues and PRs over time

Knowledge Prerequisite: JavaScript, HTML, CSS, basic understanding of information architecture

Skill level: medium to high

IRC channel: #jquery-content on Freenode

Mentors: Anne-Gaelle Colom ([agcolom](https://github.com/agcolom)), Alexander Schmitz ([arschmitz](https://github.com/arschmitz))

## [jQuery Core](http://jquery.com/) - better testing infrastructure

Brief explanation: The jQuery test suite currently depends on [TestSwarm](https://github.com/jquery/testswarm) in order to automatically run tests in all supported browsers, after changes are pushed to specific branches. That means contributors and reviewers have to run those tests manually, to make sure proposed changes are good.

We would like to create the environment that would allow those tests to run in all supported browsers (through [karma](http://karma-runner.github.io/0.12/index.html) or [browserstack-runner](https://github.com/browserstack/browserstack-runner)) by typing single command on the user system, without setting up the complicated TestSwarm server.

This would include removing the PHP dependency, which is currently needed for AJAX tests, by replacing them with node.js based scripts.

Expected result: Provide a CLI command to contributors that allows running the jQuery Core test suite across all supported browsers.

Knowledge prerequisite: JavaScript (node.js and browser), HTML, CSS, unit-testing, HTTP

Skill level: high

IRC channel: #jquery-dev on Freenode

Mentors: Oleg Gaidarenko ([markelog](https://github.com/markelog)), Jörn Zaefferer ([jzaefferer](https://github.com/jzaefferer))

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