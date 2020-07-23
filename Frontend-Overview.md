# Project structure
The Deimos frontend is written in VueJS and attempts to follow common design patterns.
```
frontend/
|-- dist/  # holds the completed, built version of the frontend
|-- public/  # holds static content to be referenced by components
|-- src/  # holds the raw source of the frontend
|    |-- main.js  # The entry point for the application.
|    |-- plugins/  # Holds libraries and configurations to support main.js
|    |    |-- c2/c2VuePlugin.js # Implements all the logic for sending and parsing data to the C2 Server
|    |    |-- jquery-terminal/  # contains commands for Term. Term commands are implemented on top of [jquery.terminal](https://github.com/jcubic/jquery.terminal)
|    |-- router/ # Implements Vue-Router to manage HTML5 history-mode routing
|    |-- store/  # Implements Vuex, the centralized store for all data in an application
|    |    |-- base/  # Holds helper Vuex modules. The main modules inherit these helper modules
|    |    |-- modules/  # Holds the main Vuex modules
|    |    |    |-- <primary_module_name>.js  # Used to combine all Vuex files into a single export
|    |    |    |-- actions.js  # Defines asynchronous VueX state writes
|    |    |    |-- getters.js  # Defines VueX state gets
|    |    |    |-- mutations.js  # Defines synchronous VueX state writes
|    |    |    |-- state.js  # Defines the primary VueX data store 
|    |-- components/ # Holds the Vue components (ie. tables, button, etc...)
|    |-- pages/ # Holds pages 
|    |    |-- <routable-component-1>
|    |    |-- <routable-component-2>
|    |    |-- <primary_function_name>  # ie. agents, listeners, etc...
|    |    |    |-- <non-routable-component1>
|    |    |    |-- <non-routable-component2>
|    |-- layout/ # Holds components that the same on all pages
|    |    |-- dahboard/ # layout for the authenticated user
|    |    |-- login/ # layout for the unauthenticated user
|    |-- locales/ # Holds localization files 
```

### What is a routable-component?
This means the component is referenced in the `router.js` file and will appear as a path in the browser address bar.

### What is a non-routable component?
These are components that can be "plugged in" to routable components. You won't be able to access them directly from a URL, but they will be rendered by their parent, routable component.

### How does this fit together?
Let's use the Agents portion of the frontend as an example

1. From the left Nav Bar, clicking the Agents menu will trigger a link to [router.js](https://github.com/AdvancedThreatAnalytics/DeimosC2/blob/develop/frontend/src/router/routes.js) to load the route associated with `/agents`, which means unloading the current component and loading the [Agents.vue](https://github.com/AdvancedThreatAnalytics/DeimosC2/blob/develop/frontend/src/pages/Agents.vue) component.

```javascript
//chopped down example of router.js
import Vue from 'vue';
import Router from 'vue-router';
...
import Agents from '@C2/components/agents/Agents.vue';  // Imports the routable component
...
export default new Router({
  mode: 'history',
  base: process.env.BASE_URL,
  routes: [
    {
      path: '/agents',
      name: 'agents',
      beforeEnter: guard,
      component: Agents
    }
  ]
});
```

2. Now that `Agents.vue` is loaded and the URL path shows `/agents`, Vue will render any referenced components.  In this case, for example, it will render [PivotGraph](https://github.com/AdvancedThreatAnalytics/DeimosC2/blob/develop/frontend/src/pages/Agent/PivotGraph.vue).

3. Each Vue component has two main parts, a `<template>` and a `<script>` section.  The template section will be used by the script section to format what is displayed.  In the script section, we import the `PivotGraph.vue` component, then register the component with Vue by adding it to the `components` object.  Now we can render the component in the template section using the custom tag `<PivotGraph />`.

4. Inside the PivotGraph component there are the familiar `template` and `script` sections.  The template section might also use common components (located under src/components folder), like buttons, tables, etc.  The `script` section will then interact with the state table, VueX, to gather data and populate the table.

TODO: i18n, skin themes