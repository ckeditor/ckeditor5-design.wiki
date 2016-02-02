CKEditor 5 is built out of multiple npm packages from which the [ckeditor5](https://github.com/ckeditor/ckeditor5) repository centralizes the environment. See the [Architecture Overview](./Architecture-Overview) and [Repositories](./Repositories) for more information on these subjects.

There are several building scenarios, depending on how the CKEditor 5 is being developed or integrated into some other project. However, all scenarios share one specific trait – the editor files are scattered around those multiple repositories and hence need to be gathered together in a simple directory structure. This process is called **building**.

