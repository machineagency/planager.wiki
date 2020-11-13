# Adding Custom Actions
Planager actions are written as React components. To create a new action, you must copy the action template, add your custom code, and import it into the action loader.

1. Make a copy of `Template.js` and it with your custom action name. Note that React requires components to be named in PascalCase (camelCase with the first letter capitalized). Make sure to also rename the `Template` class in the template to your action name.
2. Implement your action. (under construction)
3. If your action needs a custom stylesheet, put it in the `css` directory and import it into your action component.
4. Finally, 

## Anatomy of an Action
1. inports
2. GenericAction
    - Actions are wrapped in a GenericAction component which handles rendering of outports and inports.
3. outports
4. HTML/JSX and stylesheets
5. internal logic
6. How to get data from/send data to ports