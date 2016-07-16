## Releasing Jenkins Brakeman Plugin
* Create account on https://accounts.jenkins.io/
* Add username/password for this account to `~/.m2/settings.xml` in the `<settings>` group:
```
<servers>
  <server>
    <id>maven.jenkins-ci.org</id>
    <username>...</username>
    <password>...</password>
  </server>
</servers>
```
(If you don't do this, it will try to use this username/password for git as well.)
* Run `mvn release:prepare release:perform` (add `-B` to go with defaults)

## Fixing Botched Build
* `rm release.properties pom.xml.releaseBackup`

If a commit was created:
* `git reset [previous commit]`
* `git push -f origin master` if it was pushed to GitHub

If a tag was created (check `git tag`):
* `git tag -d brakeman-0.8` (replace with version number)
* `git push origin :refs/tags/brakeman-0.8` (replace with actual tag name)

## Help

[Official documentation](https://wiki.jenkins-ci.org/display/JENKINS/Hosting+Plugins#HostingPlugins-Releasingtojenkinsci.org)