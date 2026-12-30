# hugotool - Basic Hugo post modification and management tool

hugotool is a POSIX shell script that allows some basic modifications to the
frontmatter section of Hugo posts. It does so in a **destructive** way, by
modifying the original file.

## Usage

To use hugotool just invoke the script as follows:

```shell-session
hugotool CMD POST
```

Available commands follow:

- `update:` Update a top-level `date` in YAML (`---`) or TOML (`+++`)
  front matter. The date must be on one line. Posts without a matching date
  or closing delimiter are left alone.
- `undraft:` Remove draft status from a post.

By default, the `POST` argument refers to a Markdown (or other supported file
format) under `content/posts/` (e.g. `hugotool update test.md` would update
`content/posts/test.md`). The namespace (i.e. `posts` in the example) can be
changed by setting `HUGOPREFIX`.

## License

hugotool is licensed under the MIT License. See LICENSE file for copyright and
license details.
