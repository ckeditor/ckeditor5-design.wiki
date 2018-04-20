<hr>
<hr>

<p align=center>⚠⚠ This wiki <a href="https://github.com/ckeditor/ckeditor5-design/issues/186">served in the early days of CKEditor 5 development</a> and can be <strong>severely outdated</strong>. ⚠⚠

<p align=center>Refer to the <a href="http://docs.ckeditor.com/ckeditor5/latest">official CKEditor 5 documentation</a> for up-to-date information.

<hr>
<hr>

<br><br><br>



As described in the [Architecture Overview](./Architecture-Overview) page, CKEditor 5 is split into multiple npm packages,  each kept in its own Git repository. This page describes main Git repositories in use for the CKEditor 5 development.

## [ckeditor5](https://github.com/ckeditor/ckeditor5)

This is the main repository. It centralizes all CKEditor 5 development resources, including:

 * Development samples files.
 * Documentation.
 * Development tools.
 * Builder.
 * Setup to have all development repositories put together with `npm install`.

It is the repository used by the core team for everyday development.

Additionally, the GitHub pages of this repository will be used as the community hub for the following:

 * **Issues tracking**: All issues targeting CKEditor 5 official distributions.
 * **Developer documentation**: Documentation for those interested in contributing to the CKEditor 5 project.

## [ckeditor5-design](https://github.com/ckeditor/ckeditor5-design)

The CKEditor 5 prototyping and design playground.

## [ckeditor5-core](https://github.com/ckeditor/ckeditor5-core)

The CKEditor 5 Core API. It provides the entry point for interaction with the API as well as the basic infrastructure used in it.

## ckeditor5-*

Several repos will be available for CKEditor 5 targeted packages. Those may contain features, UI libraries, themes, etc. Issues for the specific packages are handled on their repositories in GitHub directly.