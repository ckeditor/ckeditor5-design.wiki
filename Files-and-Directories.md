Status: **Working Draft** ([#4](//github.com/ckeditor/v5-protos/issues/4))

***

**/.gitignore** (mandatory)<br>
The list of paths to be ignored by git.

**/.gitattributes** (mandatory)<br>
EOL and content type rules for git.

**/.editorconfig**<br>
Unified configurations for coding IDEs, including the project standards. See editorconfig.org.

**/gruntfile.js**<br>
This is the grunt programming file. See “Grunt” for more details.

**/package.json**<br>
The npm configuration file, which describes the project and, mainly, includes dependencies for node tools used in the project (like grunt).

**/CHANGES.md**<br>
The changelog between releases.

**/LICENSE.md** (mandatory)<br>
Copyright notice and license information, including information about third-party code included in the project.

**/CONTRIBUTING.md** (mandatory)<br>
Details on what can be done to help and how to proceed to contribute to the project.

**/README.md** (mandatory)<br>
A quick and clear introduction about the project added by a short license information and, when applicable, installation instructions, configuration options, build instructions, etc.

**/src/**<br>
The source code of the project.

**/build/**<br>
If any build is created, it should be placed in this folder.

**/dev/**<br>
If necessary, any development exclusive scripts or tools are to be placed here.

**{module|group}/tests/**<br>
The place for tests. It's final placement is per project. It can either stay in the project root or inside sub-directories that represent parts of the project, like modules or plugins.