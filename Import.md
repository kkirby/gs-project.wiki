# Import

The import declaration is the most powerful of GSP. It allows you to include multiple assets from any other text driven asset (except for third party javascript).

The syntax for the import declaration is made up of two parts: the keyword/syntax for the actual declaration and the alias of which you are importing.

Assets are imported by default from the src folder. If you are wanting to import an html file into your GorillaScript file, you would need to inform the GSP compiler that you wish to do so. You would inform the GSPC by use of a postfix declaration to your alias. The syntax for such varies on the language.

Also, if supported by the asset builder, you can assign a local variable to a reference of the asset itself. If you were importing an HTML file, you would want to have immediate access to the nodes contained in the file without having to search for them yourself. Again, the syntax for this varies by language.

## Syntax

### Import Variables

Below you'll see usage of variables in the import statements. This section describes what the variables are.

- **$type**
    This is the type of asset you are importing. If you're importing css then you would use `css`, `html` for html, `js` for third-party javascript, and `src` for GorillaScript sources. The default is `src`.
- **$alias**
    The alias of the file you wish to import.
- **$variable**
    If the asset supports assignment to a variable, then you can define the variable to be set here.


### GorillaScript

`import [($type)] $alias [as $variable]`

### CSS/SCSS

`@import ($type)($alias)[($variable)]`