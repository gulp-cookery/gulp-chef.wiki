### Q. Does gulp-chef violate the "preferring code over configuration" philosophy of gulp?

__A__. No, you write codes as usual and abstract changes in configurations.

Gulp-chef adds flexibility by helping:

* [Split tasks across multiple files](https://github.com/gulpjs/gulp/blob/master/docs/recipes/split-tasks-across-multiple-files.md), and
* [Make recipes shareable and usable instantly](https://github.com/gulpjs/gulp/tree/master/docs/recipes).

### Q. Are there any alternatives?

__A__. Yes, there are [gulp-cozy](https://github.com/lmammino/gulp-cozy), [gulp-load-subtasks](https://github.com/skorlir/gulp-load-subtasks), [gulp-starter](https://github.com/vigetlabs/gulp-starter), [elixir](https://github.com/laravel/elixir), and a lot [more](https://github.com/search?utf8=%E2%9C%93&q=gulp+recipes&type=Repositories&ref=searchresults).

### Q. So, what advantages do gulp-chef have over others?

__A__.

* Gulp-chef is non-intrusive. It does not force or restrict you to its API to write recipes.
* Gulp-chef is powerful yet easy to use. Build in best practices such as merging, and queuing streams. This means you can keep your task [do one thing and do it well](https://en.wikipedia.org/wiki/Unix_philosophy), and then assemble your tasks via configuration.
* Gulp-chef itself and its sharable plugins are true node modules. That means you can install and manage dependencies via npm. No more copy and paste, stop worrying about outdated, or out of sync tasks.
* There is great flexibility you can decide how to use gulp-chef, [minimal](https://github.com/gulp-cookery/example-minimal-configuration) or [maximal](https://github.com/gulp-cookery/example-recipes-demo), whatever you choice.
