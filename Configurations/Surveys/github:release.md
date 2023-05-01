This survey will notify you when a new tag is created on the project.

## Examples

```yaml
surveys:
  survey.nightwing.release:
    type: github:release
    site: public.github
    project: ZephirDev/nightwing
    reports:
      - my.smtp
```

## Parameters

This suvery inherit of [basic_survey](https://github.com/ZephirDev/nightwing/wiki/basic_survey).

- `type` must be always `github:release`
- `project` must be the project reference: `${namespace}/${project_name}`
- `site` must be a key reference of a github site
