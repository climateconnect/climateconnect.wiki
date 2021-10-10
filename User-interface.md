_As with everything, these are evergreen pragmatic rules and should be taken with a grain of salt!_

## User interface design
- Designing and implementing responsively (for mobile devices)
- Designing and implementing accessibly 

## Code guidelines
List of high level codebase guidelines to follow when working on the frontend (FE) portion of Climate Connect. This should document anything that's external to our already opinionated linting and formatting rules (e.g. https://prettier.io/docs/en/option-philosophy.html). 

* Alphabetize props when possible
* Delineate relative and 3rd party imports with a new line or space
* Ensure all text is added to `frontend/public/texts...` so that translations can be added for German
* Prefer newlines for `if` and `else` blocks over same line 

### React-specific
* `<>` over `React.Fragment`
* Favor direct calls to hooks like `useEffect` over `React.useEffect`