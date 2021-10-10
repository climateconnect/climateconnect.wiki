
_As with everything, these are pragmatic rules and should be taken with a grain of salt!_

## User interface design
- Designing and implementing responsively (for mobile devices)
- Designing and implementing accessibly 

## Code guidelines
List of high level codebase guidelines to follow when working on the frontend (FE) portion of Climate Connect.
* Alphabetize props when possible
* Delineate relative and 3rd party imports with a new line or space
* Ensure all text is added to `frontend/public/texts...` so that translations can be added for German

### React-specific
* `<>` over `React.Fragment`
* Favor direct calls to hooks like `useEffect` over `React.useEffect`