# Learning the website structure.
Understanding how the website works is important to understanding how to build it into your own.
## src/
### About
This directory has the files that will be build using `npm run build` and can be previewed by running `npm preview`.
Files from here will be built into `/_dist/` and will be used in production. 
Files here use the `.tsx` and `.ts` formats.
## src/Utils
### About
These are elements that are used across the site in different places for UI/UX, functionality, and security. 
## tests/
### About
These are files that are used by our playwright workflows to take screenshots and to make sure everything looks good when testing for production
## public/
These are files that are static and directly rendered to the website, this does not contain the core website as that is rendered in `src/`, but these are assets that do not need to be rednered.
## localTools
These are tools used for debugging and helping out with development in the local version of the website, these have no impact on production.