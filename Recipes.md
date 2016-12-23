Fpm-fry recipes are written in ruby code. A recipe contains information that is necessary to build a linux package. Typically that is the name and version of the package, its dependencies and the source.

h2. Package Basics

h3. `name`

<details>
<summary>
Sets the name of package
</summary>
<p>
Example:
```
name "my-awesome-package"
```
</p>
</details>