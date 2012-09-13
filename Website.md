Features for the keeko website

## Authentication
- Login with Github
- Later Bitbucket, too.

## Projects
Projects can be modules or apps, later designs, too.

- Create new projects
- Creates a new repository. If there is just one login, create it over at this service (Github or bitbucket). If both accounts are connected present a dialog to select the desired service
- Has an issue listing and code repository
- Issues are hosted on the respective services, github or bitbucket
- Admin features for creating new versions. Maybe some generators, too? See [Keeko Tools](wiki/Keeko-Tools)

- These projects are searchable from within keeko installations, see [Modules](wiki/Modules)

### Problems
- Writing issues on keeko project pages. It's easy as long there is one services and everybody connects through it on the keeko website (= github).
- What happens if there are more login services (+ bitbucket)
- User will write an issue on the keeko website, logged in with github, but issue service backend is bitbucket?
  - Solution one: Ask for bitbucket connection?
  - Solution two: Write as 'keeko'
  - Ask for either of these ways in a dialog.
