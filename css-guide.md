# CSS Guide

1. [Tools](#1-tools)
    - [Preprocessors](#preprocessors)
    - [BEM](#bem)
2. [General formatting](#2-general-formatting)    
3. [Naming Conventions](#3-naming-conventions)
    - [JavaScript](#javascript)
    - [Components](#components)
        - [Block](#block)
        - [Element](#element)
        - [Modifier](#modifier)
4. [Sources](#4-sources)

## 1. Tools

### Preprocessors

### BEM

## 2. General formatting

1. Four spaces for indentation (no tabs!!!)
1. Put a space between the property and value
  1. GOOD: `display: block;`
  1. BAD : `display:block;`
1. Put a semicolon at the end of every declaration
1. Put a space between the last selector and the opening brace
  1. GOOD: `.block { ...`
  1. BAD: `.block{ ...`
1. Use a newline for every selector and every declaration
1. Use shorthand when appropriate, but avoid the unnecessary use of it
1. When using vendor prefixed features, put the standard declaration at the end
1. Do not specif units for zero values
  1. GOOD: `margin: 0 10px;`
  1. BAD: `margin: 0px 10px;`
1. Use single quotes instead of double quotes
1. Do not use quotes in URI values
  1. GOOD: `url(/img/sprite.svg);`
  1. BAD: `url('/img/sprite.svg');`

```
// Recommended example
.block {
    display: block;
    margin-top: 1px;
    -webkit-transition: all 100ms; 
    transition: all 100ms;
    background-image: url(/img/sprite.svg);
    font-family: 'open sans', arial, sans-serif;
}

.header,
.footer {
    padding: 10px 0;
    margin: 5px 3px 2px 1px;
}

// Avoid unnecessary shorthand declarations
// GitHub Example
.not-so-good {
  margin: 0 0 20px;
}

.good {
  margin-bottom: 20px;
}

```
## 3. Naming Conventions
We use a modified [BEM](https://en.bem.info/method/naming-convention/#alternative-naming-schemes/ "BEM - block, element, modifier") for the CSS/SCSS naming conventions. This means we name CSS classes to give them a deeper meaning. 

* Every selector is a class
* Do not style #ids, element selectors and .js-xyz classes
* Use hyphens (-) for the components and camelCase for names

### JavaScript
`.js-(className)`

To separate styling and functional behaviour, use the `.js-` prefix. 
Add a `.js-(className)` class to an element that you would like to select by JavaScript. 

**Do not** style those classes.

```
<a class="btn js-openMenu"</a>
```
### Components
TODO


```
//Overview
.nav {} /* Block */
.nav-listItem {} /* Element */
.m-signUp {} /* Modifier */
.u-clearfix {} /* Utility */
.is-open {} /* State */
```

#### Block
`.blockName`

```
//html
<div class="nav">
    ...   
</div>

//css
.nav {
    ...
}
```
#### Element
`.blockName-elementName`

```
//html
<div class="nav">
    <ul>
        <li class="nav-listItem>
            <a class="nav-link"> ... </a>
        </li>
        ...
    </ul>
</div>

//css
.nav-listItem {
    ...
}

.nav-link {

}
```
#### Modifier
`.m-modifierName`

```
//html
<a class="nav-link m-signUp"> ... </a>

//css
nav-link.m-signUp {
    ...
}
```

#### Utility
`.u-utilityName`

```
//html
<div class="gallery u-clearfix>
    ...
</div>

//css
.u-clearfix {
    ...
}
```

#### State
`.is-stateName`

```
//html
<li class="nav-listItem is-active">
    ...
</li>

//css
nav-listItem.is-active {
    ...
}
```

## Sources

- [LESS Coding Guidelines](https://gist.github.com/fat/a47b882eb5f84293c4ed#components/)
- [GitHub CSS toolkit and guidelines](http://primercss.io/guidelines/#scss)
- [Trello CSS Guide](https://gist.github.com/bobbygrace/9e961e8982f42eb91b80)
- [More Transparent UI Code with Namespaces](http://csswizardry.com/2015/03/more-transparent-ui-code-with-namespaces/)