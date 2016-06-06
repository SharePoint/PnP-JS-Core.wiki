There are three main ways to contribute: fixing an existing issues, providing a small enhancement, or adding significant functionality to the library. While all are welcome if you plan to create a large PR please reach out before you get started. We want to ensure that we avoid duplicating efforts and that your work will align to our roadmap and needs. All ideas are welcome for discussion!

### General Guidelines ###

1. We are currently **targeting es5** for the largest compatibility possible.
2. **Leave tslint on** - any pull requests that don't pass tslint will not be accepted as-is. If there is a setting causing you frustration please let's discuss. We would rather not have tslint be a hindrance, rather a guide to help our code remain consistent in form.
3. **Write tests** - if you create a new class/module/function please add test coverage along side. This is usually done by creating a *.test.ts file in the same directory. So if you create foo.ts we would expect a corresponding foo.test.ts.
4. “use strict”; - include this directive at the top of all your files. This helps catch some [common issues](http://stackoverflow.com/questions/1335851/what-does-use-strict-do-in-javascript-and-what-is-the-reasoning-behind-it) and throws errors in situations that would otherwise be allowed.
5. Document your commits and PRs - this helps the core team understand your changes and what they need to test/review.
6. Work to keep PRs simple, aim to solve specific problems with each PR.
7. Ensure you test your work, at a minimum it must lint and build or your PR will not be accepted as-is. If you are stuck on a particular bug note that in the PR submissions and others can help out.

### Looking for Opportunities to help? ###

Please check the [issues list](https://github.com/OfficeDev/PnP-JS-Core/issues) and look for the label "help wanted".

### Need a code review? ###

You can submit a PR and ask for a code review and members of the team will be happy to review your work and provide suggestions.

### Have Questions? ###

Reach out to the team on the [Yammer group](http://aka.ms/officedevpnpsigjavascriptyammer) or in [gitter](https://gitter.im/OfficeDev/PnP-JS-Core) and we can get you sorted!
