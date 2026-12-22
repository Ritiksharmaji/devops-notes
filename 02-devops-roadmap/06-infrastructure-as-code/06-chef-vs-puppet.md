# Chef vs Puppet

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Where they come from

Puppet (2005) and Chef (2009) made configuration management popular. The problem then: a company has 2,000 long-lived servers, and all must have the same users, packages and settings, **all the time**.

Both solve it with an **agent** on every server. The agent asks a central server for its instructions, compares, and repairs, by default every **30 minutes**. This is the **pull** model.

```text
 Pull (Chef, Puppet)                     Push (Ansible)
 +---------+   "what should I be?"       +---------+   SSH, now
 | server  | <------ agent on web1       | control | ------> web1
 | (rules) | <------ agent on web2       |  node   | ------> web2
 +---------+   every 30 minutes          +---------+   only when you run it
```

Pull repairs drift by itself and works for thousands of servers. The price: a central server, agents and certificates to look after.

## The words

| Idea | Chef | Puppet |
|---|---|---|
| Unit of work | **Resource** | **Resource** |
| File with resources | **Recipe** | **Manifest** (`.pp`) |
| Package of files | **Cookbook** | **Module** |
| Central server | Chef Infra Server | Puppet Server |
| Agent | Chef Infra Client | Puppet agent |
| Facts about the machine | Ohai | Facter |
| Command-line tool | `knife` | `puppet` |
| Shared content | Chef Supermarket | Puppet Forge |
| Which servers get what | Run list / Policyfile | Node definitions, Hiera data |
| Testing | Test Kitchen, InSpec, Cookstyle | PDK, rspec-puppet, puppet-lint |

## The same task in both

"nginx is installed, has our config, and runs."

**Chef** is a Ruby DSL, so all of Ruby is available. Resources run **in the order you write them**:

```ruby
# cookbooks/web/recipes/default.rb
package 'nginx'

template '/etc/nginx/conf.d/site.conf' do
  source 'site.conf.erb'
  mode '0644'
  variables(port: node['web']['port'])
  notifies :reload, 'service[nginx]'
end

service 'nginx' do
  action [:enable, :start]
end
```

**Puppet** has its own declarative language. You state the **relations** between resources (`require`, `notify`, or arrows `->` and `~>`):

```puppet
# modules/web/manifests/init.pp
class web (
  Integer $port = 80,
) {
  package { 'nginx':
    ensure => installed,
  }

  file { '/etc/nginx/conf.d/site.conf':
    ensure  => file,
    mode    => '0644',
    content => epp('web/site.conf.epp', { 'port' => $port }),
    require => Package['nginx'],
    notify  => Service['nginx'],
  }

  service { 'nginx':
    ensure => running,
    enable => true,
  }
}
```

Compare with the [Ansible](05-ansible.md) version: the idea is equal, only the spelling differs. I did not run these two; the tools are not in my test setup.

## Side by side

| | Chef | Puppet | Ansible |
|---|---|---|---|
| Language | Ruby | Puppet language | YAML + Jinja2 |
| Feels like | Programming | Describing a model | A to-do list |
| Order | As written | By dependencies (then as written) | As written |
| Agent | Yes | Yes | **No**, SSH |
| Model | Pull | Pull | Push |
| Repairs drift by itself | Yes | Yes | Only if you schedule it |
| Start-up effort | High | High | Low |
| Try it alone | `chef-client --local-mode` | `puppet apply` | Any laptop |
| Best fit | Teams who like Ruby and need logic | Large fleets, strict compliance | Most teams, ad hoc work, network devices |

## Where they stand today

GeeksforGeeks presents Chef and Puppet as the two main choices. That is a picture of about 2015. What changed:

- **Containers and immutable images** removed much of the work. You rebuild instead of repairing.
- **Terraform** took over "create the infrastructure".
- **Ansible** became the common choice for what is left.

And the companies and licences changed:

| | Chef | Puppet |
|---|---|---|
| Owner now | **Progress** (bought 2020) | **Perforce** (bought 2022) |
| Current major version (Dec 2026) | Chef Infra Client 19; version 18 ends in August 2027 | Puppet 8; version 7 is out of support |
| Licence of official builds | You must accept Chef's EULA, and downloads from the vendor need a licence key | Since early 2025 new official builds go to a private place under a EULA (**Puppet Core**) |
| Free community build | **Cinc** | **OpenVox**, from the Vox Pupuli community, first release January 2025 |

Both are still in use in banks, telecoms, universities and other places with many long-lived servers.

**What to do with this:** learn Ansible well. For Chef and Puppet, know the table above, and be able to read a recipe or a manifest. Learn one of them deeper only when a job needs it.

## Common mistakes

- Saying "Chef is push". The normal mode is pull.
- Thinking agentless is always better. With 5,000 servers that must stay correct without anyone pressing a button, an agent is a good design.
- Fixing a file by hand on a managed server. Within half an hour the agent puts the old content back.
- Starting a new small project with either of them in a container world.

---

← [Ansible](05-ansible.md) | [Section overview](README.md) · [Quick view](notes.md) | [Choosing a tool](07-choosing-a-tool.md) →
