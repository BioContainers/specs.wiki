**1. Create an automated build**
![Create an automated build](http://biodocker.org/docs/governance/dockerhub/01_create.png)
**2. Choose containers/sandbox**
![Choose containers/sandbox](http://biodocker.org/docs/governance/dockerhub/02_container.png)
**3. Fill the form with**
  - repository name

  - short description as in the README.md.

  - Tags

      - Add the version number

      - 'latest' (delete the latest tag from any older version).

  - Set as public.

![Fill the form](http://biodocker.org/docs/governance/dockerhub/03_tags.png)

**4. Add full description from the README.md**
![Add full description from the README.md](http://biodocker.org/docs/governance/dockerhub/04_description.png)
**5. If using the 'latest' release of a repository, set the repository upstream for automatic update in 'build settings'**
![set the repository upstream](http://biodocker.org/docs/governance/dockerhub/05_upstream.png)
**6. In 'webhooks', add the status page (http://status-biodocker.rhcloud.com/callback/dockerhub/ ) as webhook:**
![webhooks](http://biodocker.org/docs/governance/dockerhub/06_webhook.png)
