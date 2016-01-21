
*** 

## Install Stylus
1. Install nodejs.
2. NPM install stylus :
`$ npm install stylus -g`
3. `stylus --help`
```
Usage: stylus [options] [command] [< in [> out]]
              [file|dir ...]
Commands:
  help <prop>     Opens help info for <prop> in
                  your default browser. (OS X only)
Options:

  -u, --use <path>        Utilize the stylus plugin at <path>
  -i, --interactive       Start interactive REPL
  -w, --watch             Watch file(s) for changes and re-compile
  -o, --out <dir>         Output to <dir> when passing files
  -C, --css <src> [dest]  Convert CSS input to Stylus
  -I, --include <path>    Add <path> to lookup paths
  -c, --compress          Compress CSS output
  -d, --compare           Display input along with output
  -f, --firebug           Emits debug infos in the generated css that
                          can be used by the FireStylus Firebug plugin
  -l, --line-numbers      Emits comments in the generated CSS
                          indicating the corresponding Stylus line
  -V, --version           Display the version of Stylus
  -h, --help              Display help information  
```

## Usage

### Selectors
* Indentation
  
Stylus is “pythonic” (i.e. indentation-based). Whitespace is significant, so we substitute `{` and `}` with an indent, and an outdent as shown below:

```stylus
// stylus
body
  color white

body
  color: white
```
Which compiles to:
```css
/* css */
body {
  color: #fff
}

### Rule Sets
