# AngularJS Recipes: Project Architecture

**A free, practical guide to keeping AngularJS 1.x applications readable and maintainable.**

### [📥 Download the PDF](https://github.com/asduser/angularjs-recipes/raw/master/Angular_ViewingAround.pdf) · [📖 Read online](BOOK.md)

> **Note:** AngularJS (1.x) reached end of life in January 2022. This guide is for people who maintain or migrate existing AngularJS apps. For new projects, use a supported framework such as [Angular](https://angular.dev).

## Who it's for

- You maintain a legacy AngularJS application.
- You're preparing an AngularJS codebase for migration and want to untangle it first.
- You inherited a project with too much logic in its HTML and controllers.

## What you'll learn

- How to keep logic out of templates
- A folder and module structure that scales
- How to split work between controllers, services, helpers and utils
- How to organize constants, settings, modals and HTTP requests

![Suggested project structure](image1.png)

## Contents

1. [Decrease the HTML confusion](BOOK.md#1-decrease-the-html-confusion)
2. [Don't forget about ng-include](BOOK.md#2-dont-forget-about-ng-include)
3. [Explicit named variables](BOOK.md#3-explicit-named-variables)
4. [Project architecture](BOOK.md#4-project-architecture)
5. [Designation Components](BOOK.md#5-designation-components)
6. [Use filters](BOOK.md#6-use-filters)
7. [Controller logic division](BOOK.md#7-controller-logic-division)
8. [Controller naming](BOOK.md#8-controller-naming)
9. [Helpers](BOOK.md#9-helpers)
10. [Useful directives](BOOK.md#10-useful-directives)
11. [Constants](BOOK.md#11-constants)
12. [Utils](BOOK.md#12-utils)
13. [Libraries](BOOK.md#13-libraries)
14. [Modals](BOOK.md#14-modals)
15. [Application Settings](BOOK.md#15-application-settings)
16. [webApi module](BOOK.md#16-webapi-module)
17. [Repositories](BOOK.md#17-repositories)
18. [Useful links](BOOK.md#18-useful-links)

## Version notes

Some examples use older APIs:

- `$http`'s `.success()` and `.error()` were removed in AngularJS 1.6. Use `.then()` and `.catch()`.
- In current versions of UI Bootstrap, `$modal` is named `$uibModal`.

## Related projects

- [webApi-angularjs](https://github.com/asduser/webApi-angularjs): a RESTful module for working with `$http`
- [form-validator](https://github.com/asduser/form-validator): a directive for HTML form validation
- [ui-notifications](https://github.com/asduser/ui-notifications): a UI notification service
- [storage-manager](https://github.com/asduser/storage-manager-anguarljs): a service for client-side data storage
- [grunt-automation-example](https://github.com/asduser/grunt-automation-example): task automation with Grunt

## Feedback

Found a mistake or have a better recipe? [Open an issue](https://github.com/asduser/angularjs-recipes/issues) or send a pull request. If the guide helped you, please ⭐ the repository so others can find it.

## License

MIT License. Copyright (c) 2017 [asduser](https://github.com/asduser).