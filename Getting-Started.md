## Getting Started

### Install gulp cli 4.0 globally

``` bash
npm install -g "gulpjs/gulp-cli#4.0"
```

### Install gulp 4.0 in your project's devDependencies

``` bash
npm install --save-dev "gulpjs/gulp#4.0"
```

See this [tutorial](http://blog.reactandbethankful.com/posts/2015/05/01/how-to-install-gulp-4/) for detailed installation instructions.

### Install gulp-chef in your project's devDependencies

``` bash
$ npm install --save-dev gulp-chef
```

### Create a gulpfile.js at the root of your project

``` jsavascript
var gulp = require('gulp');
var chef = require('gulp-chef');

var ingredients = {
    src: 'src/',
    dest: 'dist/',
    clean: {},
    make: {
        postcss: {
            src: 'styles.css',
            processors: {
                stylelint: {},
                import: {},
                cssnext: {
                    features: {
                        autoprefixer: {
                            browser: 'last 2 versions'
                        }
                    }
                },
                lost: {},
                production: {
                    cssnano: {}
                }
            }
        },
        browserify: {
            bundle: {
                entry: 'main.js',
                file: 'scripts.js',
                transform: ['stringify', 'browserify-shim'],
                production: {
                    uglify: true
                }
            }
        },
        assets: {
            src: [
                'index.html',
                'favicon.ico',
                'opensearch.xml'
            ],
            recipe: 'copy'
        }
    },
    build: ['clean', 'make'],
    default: 'build'
};

var meals = chef(ingredients);

gulp.registry(meals);
```

### Run Gulp

``` bash
$ gulp
```
