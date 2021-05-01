CLI command for deploy Docker containers with your project via Ansible to the remote server.

> 🔔 Make sure that you have [Python 3.8+](https://www.python.org/downloads/) and [Ansible 2.9+](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-ansible-on-specific-operating-systems) installed on your computer.

```bash
cgapp deploy [OPTION]
```

| Option | Description                                                                                            | Type      | Default | Required? |
| ------ | ------------------------------------------------------------------------------------------------------ | --------- | ------- | --------- |
| `-K`   | Prompt you to provide the remote user sudo password (_a standard Ansible `--ask-become-pass` option_). | `boolean` | `false` | No        |

## 📺 Live preview

<a href="https://recordit.co/ishTf0Au1x" target="_blank"><img src="https://user-images.githubusercontent.com/11155743/116787504-0e3ee880-aaad-11eb-8268-35493e5608c5.jpg" alt="cgapp deploy" /></a>

Link: https://recordit.co/ishTf0Au1x