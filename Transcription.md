Create component using ctrl+alt+k `Figma`
2023*09*26
# Figma Components
```
*Specific naming conventions help with organization
eg.
button / primary / large / default / false
button / primary / large / pressed / false
button / primary / large / inactive / false
* Component (variant) (size) (state) (icon) (set name)
```
Variable properties and values. Define the attributes of your variants. 
```
* Variable `properties` are variable aspects of your component. Eg. the properties of a button component could be: [size], [state], or [color].
* Values are the different options available for each property. Eg. The `State` property could have [Default], [Hover], [Pressed], and [Disabled] values.
```
Good for: when you'll find the need for components that are similar to each other with only slight differences.
* New terms: design system, container.
* Rename components using Figma's "/" slash naming system. Each "/" in a component's name will create another level of hierarchy.
* You can rename layers in bulk. You can use this naming system to convert your existing components to variants.
* componentName / property1Value / property2Value...
***
# WP Theme
* Theme hierarchy and folder structure
* How to read and deconstruct existing themes.
* WP dashboard features
* Plugins
* WP-Theme Functions
* How to name functions
# LLM React
* Desktop app feat. open-source LLM
* Prompt-engineering, front-end
# Living Wage
* $2500/month
* Ko-Fi
* Education website development
* WP theme catalog
* Apartment search
* Basic budget
# Publicity
* Platforms
* LLM assistant, LLM automation
* Content-type
# Adult Functions
* Taxes, medical, transport
* Financial planning
* Moving guide
` 2024 IS THE YEAR I MOVE OUT. `
# Personal Brand
* Website
* Identity
* Personalized education
# Workspace Setup
* Finances 101
* Tips - young adults
* Filing
* Game trailer
* Video editing, short-film content
# Contract and Invoice
* Wireframe kits on creativemarket.com
***
# Template Hierarchy, from developer.wordpress.org
* As discussed, template files are modular, reusable/files, used to generate pages on your WordPress site.
* Some template files (eg. header and footer templates) are used on all your site's pages, while others are used only under specific conditions(
## HOW DOES WORDPRESS DECIDE (/DETERMINE) WHICH TEMPLATE FILE(S) TO USE ON INDIVIDUAL PAGES?
## THEME FUNCTIONS: WHAT IS FUNCTIONS.PHP?
```
* Behaves like a WordPress plugin, adding features and functionality to a WordPress site.
* You can call WordPress functions or define your own functions.
```
Plugins: require specific, unique header text, is stored in WP-content/plugins, only executes on page load when activated, applies to all themes; and should have a single purpose.
# Functions.PHP:
* You can use WordPress `hooks` (eg. excerpt_length) allows you to change your post excerpt length (from default of 55 words)
* Enable WordPress features with (Add_Theme_Support) (eg. turn on post thumbnails, post formats, and navigation menus)
* Define functions you wish to reuse in multiple theme template file.
***
* Learn to use:
> * Autolayout
> * Components
***