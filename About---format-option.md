# Available template variables

- `file_path`
- `file_name`
- `line_number`
- `column_number`
- `severity`
- `description`
- `policy_name`
- `reference`

# Example

```shell
vint --format '{file_path}:{line_number}:{column_number}: {severity}: {description} (see {reference})'
```