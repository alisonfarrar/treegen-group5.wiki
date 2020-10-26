# Quick Overview for Collaborators: Nuxt, Vue, Vuetify, and Continuous Integration
## Acknowledgement
This overview was compiled from information found on the Quick Start guides published by Nuxt.js, Vue.js, and Vuetify. It is summarized here as a resource for collaborators on the TreeGen team. Please reference those original sources for more information.
### Links

[Vue.js Guide](https://vuejs.org/v2/guide/)

[Nuxt Components Guide](https://nuxtjs.org/guides/features/nuxt-components) 

[Vuetify Introduction](https://vuetifyjs.com/en/introduction/why-vuetify/) 

## Nuxt.js Basics
* Our homepage is stored in the file `index.vue`
* Use `yarn dev` to run development interface
* When launching Nuxt.js in development mode, it will listen for changes without the need to restart, for example when adding new pages
* `.nuxt` should be ignored from version control
* **vue-router** looks at `router.js` and uses pages from the `pages` directory `.vue` files
* use NuxtLink to navigate between internal pages
`<NuxtLink to = "/about"> About (internal link belongs to Nuxt app) </NuxtLink>`

### Directories
* `pages` reads all .vue files and Net.js creates an app router
* `components` contains all vue.js components which are then imported into pages automatically when components are set to True
* `assets` holds uncompiled assets, e.g. styles, images, fonts
* `static` holds files that have to keep their names (e.g. robots.txt) or that likely won't change (e.g. the favicon)
* `nuxt.config.js` configures Nuxt.js, add modules, override defaults
* `package.json` holds all dependencies and scripts for your app
_**The following directories may not be needed for smaller projects:**_
* `content` has Markdown, JSON, YAML, CSV files which can be read through MongoDB like API
* `layout` can have a `layouts/default.vue` which is used for pages without specified layout
* `middleware` has custom functions that run before rendering a page or group of pages
* `modules` contains functions called when booting Next.js, can be incorporated into npm packages
* `plugins` holds JavaScript plugins which can be run before instantiating Vue.js
* `store` contains Vuex Store files, a container which holds the application state

### Commands
* Launch commands as seen in the package.json file such as `yarn dev` or `npm run dev`, which launches the development mode with hot module replacement on a local host
* To build a production server: `nuxt dev` launches the development server, `nuxt build` builds app with a webpack for production with everything needed to be deployed on the server in a `.nuxt` directory, and `nuxt start` starts a production server for Node.js hosting
* To build a static app: `nuxt dev` launches the development server, `nuxt generate` builds the app, generating every route as an HTML file and exporting to the `dist` directory for static hosting, and `nuxt start` will serve static hosting

## Vuetify
* Vuetify is a component library for Vue.js
* Wireframes are scaffolded templates in Vuetify that provide a consistent approach to layouts
* Components for each part of the web app can be found in Vuetify documentation

## Testing
* JavaScript testing can be run in Jest
* vue-test-utils allows interaction with Vue components in Jest
* See this for more information [Vue.js documentation on testing](https://vuejs.org/v2/guide/testing.html)

## Continuous Integration
* Using GitHub Actions
* Testing with Jest
* CircleCI