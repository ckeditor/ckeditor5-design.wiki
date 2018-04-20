<hr>
<hr>

<p align=center>⚠⚠ ⚠⚠ ⚠⚠

<p align=center>This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>.

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>


File and directory names must follow a standard that make their syntax easy to predict:

 * All lower-cased.
 * Only alphanumeric characters are accepted.
 * Words are separated by dashes (`-`) ([kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles)).
   * Code entities are considered single words, so the `DataProcessor` class is defined in the `dataprocessor.js` file.
 * HTML files have the `.html` extension.

## Examples

 * `ckeditor.js`
 * `tools.js`
 * `editor.js`
 * `dataprocessor.js`
 * `build-all.js` and `build-min.js`
 * `test-core-style-system.html`
 
## Standard Files
 
Widely used standard files do not obey the above rules:
 * `README.md`, `LICENSE.md`, `CONTRIBUTING.md`, `CHANGES.md`
 * `.gitignore` and all standard "dot-files".
 * `gruntfile.js`
 * `node_modules`
