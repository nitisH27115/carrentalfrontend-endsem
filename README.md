# Ansible deployment for carrentalfrontend-endsem

This playbook deploys the car rental management system frontend to one or more web servers using Ansible.

Quick start
1. Edit `inventory/hosts.ini` and replace the example host with your target host(s).
2. If you need a different git repository or branch, edit `deploy_frontend.yml` or pass extra vars.
3. Run:
   ansible-playbook -i inventory/hosts.ini deploy_frontend.yml -u <remote_user> --private-key /path/to/key

Default behavior
- Clones https://github.com/nitisH27115/carrentalfrontend-endsem.git into `/opt/carrental-frontend`.
- Builds with `npm ci` and `npm run build`.
- Serves the build directory from `/var/www/carrentalfrontend` via nginx.

Variables you can override
- repo_url: Git repo to clone (default is the user's repository).
- repo_version: branch or tag to checkout (default: `main`).
- app_root: where repo is cloned (default: `/opt/carrental-frontend`).
- web_root: nginx document root for the app (default: `/var/www/carrentalfrontend`).
- listen_port: nginx listen port (default: `80`).

Notes
- The playbook installs nodejs and npm from the distribution packages. If you prefer NodeSource or a specific Node version, adjust the role tasks to add the NodeSource repository before installing nodejs.
- The playbook uses `rsync` to copy the build directory; ensure `rsync` is allowed on the host or modify to use other copy methods.
