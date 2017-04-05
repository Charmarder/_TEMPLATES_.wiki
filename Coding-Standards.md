## General Coding Standards

1. The verbosity of all names should be proportional to the scope of their use
1. The plurality of a variable name should reflect the plurality of the data it contains. In Perl, $name is a single name, while @names is an array of names
1. In general, follow the language's conventions in variable naming and other things. If the language uses variable_names_like_this, you should too. If it uses ThisKindOfName, follow that.
1. Failing that, use UPPER_CASE for globals, StudlyCaps for classes, and lower_case for most other things. Note the distinction between words by using either underscores or StudlyCaps.
1. Function or subroutine names should be verbs or verb clauses. It is unnecessary to start a function name with do_.
1. Filenames should contain underscores between words, except where they are executables in $PATH. Filenames should be all lower case, except for class files which maybe in StudlyCaps if the language's common usage dictates it.

## Perl Coding Standards
1. Use the -w command line flag and the strict pragma at all times, and -T (taint checking) where appropriate.
1. Name top-level Mason components with a .html extension, and subordinate MASON components with a .mhtml extension, and Perl scripts with a .pl extension.
1. Naming standards:
  * Constants and global objects should always be all-uppercase, with underscores to separate words.
  * Classes should be named using CamelCasing.
  * Functions, methods and variables should be named using lowercase, and words should be separated with an underscore.
4. For all other things read perldoc perlstyle and follow all suggestions contained therein, except where they disagree with the general coding standards, which take precedence.

## CSS Coding Standards
1. Selectors
* Use lowercase and separate words with hyphens when naming selectors. Avoid CamelCase and underscores.
* Use human readable selectors that describe what element(s) they style.
* A blank line should be placed between each group, section, or block of multiple selectors of logically related styles.
2. Properties and Values:
* should be organized alphabetically inside each block.
* should be followed by a colon and a space.
* All properties and values should be lowercase, except for font names and color hex code.
* Use hex code for colors. Avoid RBG and lowercase, and shorten values when possible: #FFF instead of #ffffff.
* Use shorthand (except when overriding styles) for background, border, font, list-style, margin, and padding values.

## JavaScript Coding Standards
1. Unlike the variables and functions defined in Perl, multi-word variables and functions in JavaScript should be lowerCamelCased. The first letter of each variable or function should be lowercase, while the first letter of subsequent words should be capitalized. There should be no underscores between the words.
1. Functions and methods should be named using lowerCamelCase.
1. Constants and Global Variables should be named using lowerCamelCasing. Unlike the Perl standards, you should use lowercase true, false and null as the uppercase versions are not valid in JS.