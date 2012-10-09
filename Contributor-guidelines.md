> See also [
Coding conventions and licensing](https://github.com/easysoa/EasySOA/wiki/Coding-conventions-and-licensing) on the main EasySOA repository.

There is no strict guidelines to follow, but here are a few advices:

## Coding style

* 4 spaces for indenting Java sources, lines longer than 80 chars are okay ; otherwise, the default Eclipse configuration for indenting (use *Ctrl+Shift+F* to apply it all over a file) is usually fine.
* Uniform line endings with `git config --global core.autocrlf input` ([source](https://help.github.com/articles/dealing-with-line-endings))

## Repository

* A private CI project is active at Open Wide, so the tests should pass at all times on the `master` branch.