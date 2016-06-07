# PnP-JS-Core: Style Guide

This article outlines the general style and coding expectations for folks who want to contribute to the library. As with everything related to the project it will evolve as we grow and learn.

* Refer to the [TypeScript style guide](http://www.typescriptlang.org/docs/handbook/writing-declaration-files.html) for general code guidance
* Code should have test coverage where possible, it is ongoing to find a way to create true in SharePoint testing
* Submitted code will be tested using lint and test commands; if either fail the PR will be rejected
* Code should be commented using the JSDoc syntax where appropriate. Include inline code comments where needed to explain potentially confusing code
* When adding import statements use all lower case for the module names, such as: import Util from "./utils/util";

## Naming standards
Interfaces are prefixed with 'I' to re-use the naming standard used in the SharePoint Framework, e.g. ```IWeb```.
