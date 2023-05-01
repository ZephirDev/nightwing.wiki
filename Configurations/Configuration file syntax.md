The file is composed of three main part as following.

```yaml
surveys: ...
sites: ...
reports: ...
```

- `surveys` is a dictionnary that contains the tasks to execute when the application is run.
- `sites` is a dictionnary that contains the definition of a remote site with login/password. It's used to avoid repeat yourself over all the survey.
- `reports` is a dictionnary that contains the whole definition of the notification channel. You need to refer this channel into the survey to be able to get a notification on it.

Every items of each part will depend of the used remote service. You need to refer to the documentation of the matching part.
