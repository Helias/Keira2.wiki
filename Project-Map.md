## Libraries and Framework used

Keira2 is built using:
- [Bootstrap](http://getbootstrap.com/) as main CSS framework
- [Squel](https://hiddentao.github.io/squel/) as JavaScript library to build SQL queries
- [HighlightJS](https://highlightjs.org/) as Syntax highlighting for the SQL code
- [AngularJS](https://angularjs.org/) as main JavaScript framework
- [angular-ui-bootstrap](https://angular-ui.github.io/bootstrap/) as AngularJS module (replacement of jQuery bootstrap)
- [angular-ui-router](http://mattiash.github.io/angular-tablesort/) as AngularJS module
- [angular-loading-bar](chieffancypants.github.io/angular-loading-bar/) as AngularJS module
- [angular-tablesort](http://mattiash.github.io/angular-tablesort/) as AngularJS module
- [angular-highlightjs](https://github.com/pc035860/angular-highlightjs) as AngularJS module to use highlight.js


Keira2 retrieves all datas using the [TrinityCore RESTful JSON API](https://github.com/ShinDarth/TC-JSON-API).

## Main Views

There are 9 main **Views**:
- Quest
- Creature
- Game Object
- Item
- Character
- SmartAI

Each **View** has its separate **Controller**, partial HTML files and contains a set of **Tabs**.

Tabs are handled as [ui-bootstrap directives](https://angular-ui.github.io/bootstrap/#/tabs).

## File Structure

### ./index.html
Application index (main file, it imports everything else).

### ./config.js
Application config file.

### ./css/
All css files.

### ./fonts/
All fonts.

### ./js/app/
Contains Keira2 core, all Controllers are placed here.

There is one Controller into a separated file for each View.

Modal controllers and query functions have their separate file too.

### ./js/libs/
All Angular modules and libraries.

### ./partials/
Contains all partial HTML files.

Each View has its own separated main file and subfolder.

Each View subfolder contains all the HTML files ng-included by each tab, one separated file for each tab.
