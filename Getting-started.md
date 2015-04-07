# Introduction

The adf consists of 3 parts:

* The framework itself
* Structures
* and widgets

The widgets are the content of the dashboard, they can render any type of content.

To get started you need the framework, at least one structure and at least one widget.

## Framework

The framework contains the services and directives to render the dashboard. The dashboard can be installed with bower, just execute the following command:

```bash
bower install angular-dashboard-framework --save-dev
```

Include the framework and its dependencies in your index.html:

```html
<!-- styles -->
<link href="bower_components/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="bower_components/angular-dashboard-framework/dist/angular-dashboard-framework.min.css" rel="stylesheet">

<!-- scripts -->
<script type="text/javascript" src="bower_components/angular/angular.js"></script>
<script type="text/javascript" src="bower_components/Sortable/Sortable.js"></script>
<script type="text/javascript" src="bower_components/angular-bootstrap/ui-bootstrap.js"></script>
<script type="text/javascript" src="bower_components/angular-bootstrap/ui-bootstrap-tpls.js"></script>
<script type="text/javascript" src="bower_components/angular-dashboard-framework/dist/angular-dashboard-framework.js"></script>
```

Add the adf module to the list of your required angular modules:

```javascript
angular.module('sample', ['adf']);
```

## Structures

Structures are sets of rows and columns and they describe how the widgets are placed on the dashboard. You could write your own structures or you can use the existing structure base package.

### Use structure base package

Install the base package with bower:

```bash
bower install adf-structures-base --save-dev
```

Include it in your index.html:

```html
<script type="text/javascript" src="bower_components/adf-structures-base/dist/adf-structures-base.min.js"></script>
```

Add the dependency to your module:

```javascript
angular.module('sample', ['adf', 'adf.structures.base']);
```

### Define you own structure

The other option is to define your own structures. The following example defines a structure with one row and two columns with the same size:

```javascript
angular.module('sample', ['adf'])
  .config(function(dashboardProvider){

    dashboardProvider
      .structure('6-6', {
        rows: [{
          columns: [{
            styleClass: 'col-md-6'
          }, {
            styleClass: 'col-md-6'
          }]
        }]
      });
  });
```