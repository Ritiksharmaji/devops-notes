# Ansible

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words. (my addition: the roadmap page names only Chef and Puppet, but Ansible is the one you will meet most)

## What it is

**Ansible** configures servers. You write a **playbook** in YAML ("nginx is installed, this file has this content, the service runs"), and Ansible connects over **SSH** and makes it true.

Its big idea is **agentless**: the servers need only SSH and Python. Nothing runs on them between your commands.

```text
 control node (your laptop or CI, Linux/macOS)         managed nodes
   playbook.yml + inventory  ---- SSH ---->  web1, web2, db1
                                              small Python program runs,
                                              returns JSON, is deleted
```

| Word | Meaning |
|---|---|
| **Control node** | Where Ansible is installed and runs. Not Windows itself; use WSL there |
| **Managed node** | A server that Ansible changes |
| **Inventory** | The list of servers, in groups |
| **Module** | One small tool: install a package, copy a file |
| **Task** | One call of a module |
| **Play** | "On these hosts, run these tasks" |
| **Playbook** | A file with one or more plays |
| **Role** | Reusable folder of tasks, templates and defaults |
| **Collection** | A package of roles and modules, from Ansible Galaxy |
| **Facts** | Things Ansible finds out about a host: OS, IPs, memory |

## Install

There are two packages. **`ansible-core`** is the engine with the built-in modules. **`ansible`** is the engine plus many community collections. In December 2026 the current pair is ansible 15 with ansible-core 2.22.

```bash
# no-run  (Ansible is not installed in my test container)
pipx install --include-deps ansible
ansible --version
```

## Inventory

```yaml
# file: inventory.yml
all:
  children:
    web:
      hosts:
        web1:
          ansible_host: 203.0.113.11
        web2:
          ansible_host: 203.0.113.12
    db:
      hosts:
        db1:
          ansible_host: 203.0.113.21
  vars:
    ansible_user: ubuntu
```

Test the connection:

```bash
# no-run  (needs Ansible and servers)
ansible -i inventory.yml all -m ansible.builtin.ping
ansible -i inventory.yml web -a "uptime"        # one command on a group, called "ad hoc"
```

`ping` here is not a network ping. It checks SSH login and Python.

For AWS, don't type IPs. The `amazon.aws.aws_ec2` inventory plugin asks AWS for your running instances and groups them by tag.

## A playbook

```yaml
# file: site.yml
- name: Web servers
  hosts: web
  become: true                    # use sudo
  vars:
    site_name: shop
    site_port: 80

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create the site folder
      ansible.builtin.file:
        path: "/var/www/{{ site_name }}"
        state: directory
        owner: www-data
        mode: "0755"

    - name: Write the page
      ansible.builtin.copy:
        dest: "/var/www/{{ site_name }}/index.html"
        content: "<h1>{{ site_name }} on {{ inventory_hostname }}</h1>\n"
        mode: "0644"

    - name: Write the nginx config
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: "0644"
      notify: Reload nginx

    - name: Remove the default site
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload nginx

    - name: Start nginx now and at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

The template uses **Jinja2**, a language with `{{ value }}` and `{% if %}`:

```nginx
# file: templates/site.conf.j2
server {
  listen {{ site_port }} default_server;
  root /var/www/{{ site_name }};

  location / {
    try_files $uri $uri/ =404;
  }
}
```

Run it:

```bash
# no-run  (needs Ansible and servers)
ansible-playbook -i inventory.yml site.yml --syntax-check
ansible-playbook -i inventory.yml site.yml --check --diff     # dry run, show changes
ansible-playbook -i inventory.yml site.yml --limit web1       # one host first
ansible-playbook -i inventory.yml site.yml
```

### What to notice

- `state: present` says **what should be true**, not "install". That is why a second run changes nothing.
- A **handler** runs only if a task that notifies it reported **changed**, only **once**, and at the **end of the play**. So nginx reloads only when its config really changed.
- `mode: "0644"` is in quotes. Without them YAML may read it as a number.
- Full names such as `ansible.builtin.copy` are the recommended style, instead of the short `copy`.

### Reading the result

At the end you get one line per host with counters:

| Counter | Meaning |
|---|---|
| `ok` | Tasks that succeeded, changed or not |
| `changed` | Tasks that had to change something |
| `unreachable` | SSH failed |
| `failed` | A task failed; the other tasks for that host are skipped |

**The test of a good playbook: run it twice. The second run must say `changed=0`.**

## Idempotence is not automatic

Modules like `apt`, `file` and `template` check first. `command` and `shell` don't: they run every time and always report "changed". Give them a condition:

```yaml
- name: Build the search index once
  ansible.builtin.command:
    cmd: /opt/shop/bin/build-index
    creates: /opt/shop/index.db        # skip when this file exists

- name: Read the app version
  ansible.builtin.command: /opt/shop/bin/shop --version
  register: shop_version
  changed_when: false                  # only reads, never a change
```

Useful task keywords: `when: ansible_facts['os_family'] == "Debian"`, `loop:`, `register:`, `failed_when:`, `tags:`.

## Roles

When a playbook grows, move the parts into roles.

```text
roles/
  nginx/
    defaults/main.yml     variables that users may override (weakest)
    vars/main.yml         internal variables (strong)
    tasks/main.yml        the task list
    handlers/main.yml
    templates/site.conf.j2
    files/
    meta/main.yml         dependencies
```

```yaml
- name: Web servers
  hosts: web
  become: true
  roles:
    - role: nginx
      vars:
        site_name: shop
```

`ansible-galaxy role init roles/nginx` creates the folders. Install other people's work with a `requirements.yml` that **pins versions**, and `ansible-galaxy install -r requirements.yml`. Read it first: it will run as root on your servers.

## Variables and secrets

The usual places: `group_vars/web.yml`, `host_vars/web1.yml`, role defaults, and `-e key=value` on the command line, which **always wins**.

**Ansible Vault** encrypts a variables file so that it may live in Git:

```bash
# no-run  (interactive, needs Ansible)
ansible-vault create group_vars/db/vault.yml
ansible-playbook -i inventory.yml site.yml --ask-vault-pass
```

Add `no_log: true` to tasks that handle a secret, or it may appear in the output. In a cloud setup, reading from AWS Secrets Manager is often better.

## Rolling updates

By default Ansible runs each task on all hosts (5 at a time) before the next task. So a bad config can hit every web server. Use `serial`:

```yaml
- name: Update web servers one by one
  hosts: web
  become: true
  serial: 1
  max_fail_percentage: 0
  tasks:
    - name: Upgrade nginx
      ansible.builtin.apt:
        name: nginx
        state: latest
        update_cache: true
```

## Ansible with Terraform

They do different jobs and work well together: **Terraform makes the servers, Ansible fills them**. Ansible has cloud modules too, but it has no state file, so it can't tell you "this object is no longer in the code, delete it".

## Common mistakes

- Using `shell` for everything. Then you have a bash script in YAML.
- Deleting a task and expecting the thing to disappear. Ansible forgets; you must write `state: absent`.
- `--check` as proof. Tasks that depend on an earlier real change can fail or be skipped in a dry run.
- Tabs or wrong indentation in YAML. Run `ansible-lint` in CI.
- Testing on all hosts at once. Use `--limit` and `serial`.

---

← [A small AWS project with Terraform](04-terraform-aws-project.md) | [Section overview](README.md) · [Quick view](notes.md) | [Chef vs Puppet](06-chef-vs-puppet.md) →
