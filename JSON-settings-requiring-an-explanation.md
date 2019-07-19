This page was created because comments are not allowed in JSON files.

- `"content_security_policy"` in `manifest.json`: `create-react-app`(which is the command I used to create the React app) creates an inline script but [Google's Content Security Policy (CSP)](https://developer.chrome.com/extensions/contentSecurityPolicy#relaxing) forbids it. `content_security_policy` is needed to relax the default policy.
- `"__MSG_something__"` in `manifest.json`: These kinds of strings in `manifest.json` and CSS files are automatically converted to different strings (as specified in `_locales/localeCode/messages.json`). See [chrome.i18n](https://developer.chrome.com/extensions/i18n#l10) for detail. First appeared in Issue [#54](https://github.com/jeongm-in/webmark/issues/54).
- `tsconfig.other.json`: This file is needed for the additional transpilation process, which creates `.js` files with known names such as `background.js` and `options.js`. First appeared in [Issue #43](https://github.com/jeongm-in/webmark/issues/43) and later simplified in [Issue #68](https://github.com/jeongm-in/webmark/issues/68).
- `babel` in `package.json`: [Because Node.js cannot handle ES6 modules](https://stackoverflow.com/questions/49263429/jest-gives-an-error-syntaxerror-unexpected-token-export), I got import/export errors as soon as I started using jest. The following error was fixed thanks to [this StackOverflow answer](https://stackoverflow.com/a/52224329/4370146).

```
Jest encountered an unexpected token

    This usually means that you are trying to import a file which Jest cannot parse, e.g. it's not plain JavaScript.

    By default, if Jest sees a Babel config, it will use that to transform your files, ignoring "node_modules".

    Here's what you can do:
     • To have some of your "node_modules" files transformed, you can specify a custom "transformIgnorePatterns" in your config.
     • If you need a custom transformation specify a "transform" option in your config.
     • If you simply want to mock your non-JS modules (e.g. binary assets) you can stub them out with the "moduleNameMapper" config option.

    You'll find more details and examples of these config options in the docs:
    https://jestjs.io/docs/en/configuration.html

    Details:

    C:\Users\bartl\webmark\src\events.js:181
    export default class EventsModule {
    ^^^^^^

    SyntaxError: Unexpected token export
```
