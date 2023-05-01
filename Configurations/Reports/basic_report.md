Basic report contains shared between all the report configuration.

## Parameters

- `titlePatternFile` is a handlebars template file that be used to format the title before sending on the channel. If it's not mentionned it will use the `$HOME/snap/nightwing/reports.template.d/default.title.template` file.
- `titlePattern` is a handlebars template with the same use than `titlePatternFile` but it's overload it.
- `messagePatternFile` is a handlebars template file that be used to format the body before sending on the channel. If it's not mentionned it will use the `$HOME/snap/nightwing/reports.template.d/default.$(type).template` file.
- `messagePattern` is a handlebars template with the same use than `messagePatternFile` but it's overload it.
