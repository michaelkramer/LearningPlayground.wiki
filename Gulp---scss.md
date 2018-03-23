## Gulp - Get started

Gulp get started guide https://github.com/gulpjs/gulp/blob/v3.9.1/docs/getting-started.md

## Gulp - Watch

### What does this do?

This will watch a group of files then run some commands

```
npm install --save-dev gulp-watch
```

```
gulp.task('watch-css', () => {
  watch('./server/web/public/**/*.scss', {ignoreInitial: true}, recompileCSS);
});
```

## recompileCSS

This is a custom file for compiling scss into css.

### libraries

* autoprefixer
* postcss
* csso
* node-sass
