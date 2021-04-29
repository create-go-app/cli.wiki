<a href="https://pkg.go.dev/github.com/create-go-app/cli?tab=doc" target="_blank"><img src="https://img.shields.io/badge/Go-1.16+-00ADD8?style=for-the-badge&logo=go" alt="go version" /></a>&nbsp;<a href="https://gocover.io/github.com/create-go-app/cli/pkg/cgapp" target="_blank"><img src="https://img.shields.io/badge/Go_Cover-94%25-success?style=for-the-badge&logo=none" alt="go cover" /></a>&nbsp;<a href="https://goreportcard.com/report/github.com/create-go-app/cli" target="_blank"><img src="https://img.shields.io/badge/Go_report-A+-success?style=for-the-badge&logo=none" alt="go report" /></a>&nbsp;<img src="https://img.shields.io/badge/license-apache_2.0-red?style=for-the-badge&logo=none" alt="license" />

Create a new production-ready project with **backend** (Golang), **frontend** (JavaScript, TypeScript) & **deploy automation** (Ansible, Docker) by running one CLI command! :rocket:

A short video screencast to introduce main features of the Create Go App CLI:

<a align="center" href="https://youtu.be/5-DNZFU9TOQ" target="_blank">
    <img src="/assets/images/youtube-preview.jpg" alt="youtube preview"/><br/>
    🔗 https://youtu.be/5-DNZFU9TOQ
</a>

## Why another CLI?

When we started this project, we asked ourselves this question too and... came to the conclusion, that approximately 8 out of 10 routine operations at the start of a new project and/or the deployment of an existing one **can be automated**. And it would be better to have all the necessary functions inside one CLI. That's why we transferred all our experience to the Create Go App CLI, which we use ourselves! :wink:

For example, what do you usually do at the start of your projects?

Something like that, we think:

1. You create a new `go.mod` with the name of the package.
2. Install your favorite web framework and all its dependencies for backend.
3. Do exactly the same for the frontend UI library.
4. Copy from the private gist your dotfiles.
5. Configure your work environment.
6. Thinking about the process of deployment to the staging and/or production server.
7. Try to remember all the necessary settings for Docker containers.
8. Create or copy a `docker-compose.yml` file with needed configuration.
9. Drinking a cup of coffee or tea, take a deep breath.
10. ...and now, you start to write the business logic of your project!

What if I told you, that you could get straight to point **nine**? :thinking:

This isn't a joke. This CLI gives you the ability to prepare everything you need to **start a new project** (as `create-react-app` for the React ecosystem does) and **deploy an existing project** to a remote server in configured and fully isolated Docker containers.

Focus on **writing** code and **thinking** of business logic! The CLI will take care of the rest.