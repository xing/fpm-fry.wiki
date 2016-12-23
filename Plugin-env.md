![since 0.3.1](https://img.shields.io/badge/since-0.3.1-blue.svg)

The `env` plugin is used to add environment variables to a build.

A small example:
```ruby
plugin 'env', 'PATH' => '$PATH:/foo/bin'

before_build do
  bash "echo $PATH" # PATH contains /foo/bin
end

bash "echo $PATH" # PATH contains /foo/bin
```

Symbols also work:

```ruby
plugin 'env', PATH: '$PATH:/foo/bin'
```

Variables are added even before dependencies are installed and even before the `before_dependencies` steps are executed. Furthermore, they apply to *all* steps even in `before_dependencies` and `before_build`. This behavior is not reproducible with simple `base "export ..."` steps.
