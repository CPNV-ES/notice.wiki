# Development environment configuration

## VS Code plugins
- [Document This](https://marketplace.visualstudio.com/items?itemName=oouo-diogo-perdigao.docthis)
- [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
- [Debugger for Firefox](https://marketplace.visualstudio.com/items?itemName=firefox-devtools.vscode-firefox-debug)
- [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)
- [Drawio](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)

## Other tools
- jsdoc
- [draw.io](draw.io)
- [sequencediagram](https://sequencediagram.org/)
- npm

## Browser
- Profiler
- React Devtools
- (Redux Devtools)

# Framework choice

The following frameworks were considered :

- React
- Vue
- Angular

Our choice was mainly based on the new hooks API that React ships with. The Hooks API allows to share state logique between components more easily.

[More details](https://reactjs.org/docs/hooks-intro.html#motivation)

It was also based on the ease of integration of state management librairies such as Redux. The state management might become important in the future of the app development, as there will be a lot of state to handle such as notes, text blocs, images, user profiles... 

[More details](https://redux.js.org/faq/general#when-should-i-use-redux)


## Librairies used

### Translations

- react-i18next  

We decided to go to i18next given its popularity, its plugin for detecting the user's preferred language, its plugin for loading translations in ajax as well as its hooks allowing us to generate all the translations

### Build tools

- webpack  
- snowpack  

### State Management

- (Redux)

# App template choice

Our choice was mainly based on 3 criteria :

- Available templates
- The community size (NPM downloads)
- Ease of use

We found the following UI frameworks :

- [https://www.npmjs.com/package/react-bootstrap](react-bootstrap)
- [https://www.npmjs.com/package/@material-ui/core](material-ui)

We decided the best way to choose a template was to merge multiple templates together from the [MaterialUi website](https://material-ui.com/getting-started/templates).

We will use the [create-snowpack-app](https://github.com/snowpackjs/snowpack/tree/main/create-snowpack-app/app-template-react) template to generate the base file structure and we will then merge the different MaterialUI templates into the project.
