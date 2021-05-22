CLI command for create a new project with the interactive console UI.

```console
cgapp create [OPTION]
```

| Option | Description                                              | Type   | Default | Required? |
| ------ | -------------------------------------------------------- | ------ | ------- | --------- |
| `-t`   | Enables to define custom backend and frontend templates. | `bool` | `false` | No        |

When starting with the `-t` option, you will be prompted to enter the repository addresses for the backend and frontend parts of the project. Any public `git` repositories are supported! 

> Note that you do not need to enter a protocol like `http://` or `https://`, only the address itself. For example, `github.com/user/my-backend` or `bitbucket.org/user/my-frontend` or else.

The structure of the created project will be as follows:

```bash
.
├── .editorconfig
├── .gitattributes
├── .gitignore
├── hosts.ini     # <-- file with Ansible inventory variables
├── playbook.yml  # <-- file with Ansible playbook
├── Makefile
├── backend       # <-- folder with Go backend
│   └── ...
├── frontend      # <-- folder with JS/TS frontend (if you choose)
│   └── ...
└── roles         # <-- folder with Ansible roles
    ├── backend
    │   └── ...
    ├── docker
    │   └── ...
    ├── postgres
    │   └── ...
    ├── redis
    │   └── ...
    └── traefik   # or nginx (if you choose)
        └── ...
```

## 📺 Live preview

<a href="https://recordit.co/OQAwkZBrjN" target="_blank"><img src="https://user-images.githubusercontent.com/11155743/116787503-0d0dbb80-aaad-11eb-9ef1-dce2df6f606c.jpg" alt="cgapp create" /></a>

Link: https://recordit.co/OQAwkZBrjN