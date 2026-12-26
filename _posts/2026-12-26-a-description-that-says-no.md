---
layout: post
title: "A Description That Says No: Placement as Configuration, Not Code"
excerpt: "Which application runs on which machine is usually decided once, by hand, and then remembered. What does it take to turn that decision into a line of configuration, and what does the description have to refuse before it is worth trusting?"
summary: "An environment description earns its keep by what it refuses."
author: ali
date: '2026-12-26 00:00:00'
category: ['systems','culture','scale']
thumbnail: /assets/img/blog/matrixlab/description-says-no-thumbnail.png
---

In [The Rules Have to Live Somewhere](/systems/culture/scale/2026/12/19/the-rules-have-to-live-somewhere/) I argued that the rules of an engineering organisation should be declared once, applied to each tool, and checked against what the tools actually do. That post was about the people: who may see a customer, who may approve a change. This one goes one layer down, to the machines those tools run on.

The same problem exists there, in a quieter form. Which application runs on which machine, how big each machine is, which machine may talk to which, which port each application listens on: these are decisions somebody made once, usually while building the servers, and then the servers themselves became the only record of them. If you want to know why the database accepts connections from one address and not another, you log in and look. If you want a second environment like the first, you repeat the work and hope you remember it the same way.

MatrixLab's environment layer tries to replace that with a description. Here I want to explain how it is arranged, what one change to it looks like, and the part I came to think matters most: a description of an environment is worth exactly as much as what it refuses.

![The MatrixLab map, with the environment layer highlighted. A topology and catalogue feed a renderer that validates them and generates input for the Ansible roles and the OpenTofu stacks, which produce a lab machine or cloud machines. The engineering platform layer above it is shown faded: the layers are independent, and the platform configures any installation of the applications, however it was built.](/assets/img/blog/matrixlab/map-environment.svg)

## The requirement

The requirement I gave myself was short. It should be possible to change the layout of the environment when rebuilding it, by editing configuration only: move one application to another machine, spread the applications over four machines instead of three, change a machine's size, and none of it should mean rewriting an Ansible role or an OpenTofu module [[1]](#ref-1).

That sentence rules out a lot of ordinary practice. A playbook that says "install the database on server 2" fails it, because moving the database means editing the playbook. A firewall rule written as "allow 10.0.0.11 to reach 10.0.0.12 on port 5432" fails it, because the addresses are a consequence of placement, not a fact about the database. Most of the work turned out to be finding the places where placement had leaked into code, and pulling it back out.

None of this is new as an aim. The case for defining infrastructure in code rather than assembling it by hand has been made for years, and Kief Morris's book is the clearest account of it I know [[2]](#ref-2). What I want to describe here is one particular way of splitting the description, and what the split made possible.

## Three files, three concerns

The environment is described by three files, each with a different responsibility. They refer to one another by stable names, but none of them repeats a decision that another one makes.

![Three files, three concerns, one renderer. The catalogue says what each application is (version, ports, dependencies, database, exposure) and never which machine it runs on. The topology, one per environment, says which machines exist, their addresses and sizes and which applications each runs, and never how to install anything. The sizing file says what small or large means as a machine type in each cloud, and never anything about applications. A renderer validates them and writes five outputs: machines and firewall flows for OpenTofu, an inventory for Ansible, per-host variables with endpoints, listen addresses and database rules, and two reports for people, one of firewall flows and one of placement and warnings. The outputs are generated each time, never edited by hand and never committed, and rendering touches nothing remote.](/assets/img/blog/matrixlab/three-files.svg)

The *catalogue* says what each application is. GitLab, for example, is a package of a pinned version, listening on 443, needing PostgreSQL over TLS, with a database of a given name:

```yaml
gitlab:
  kind: package
  version: 19.5.3-ce.0
  ports:
    https: 443
  requires:
  - app: postgresql
    port: postgres
    hba_type: hostssl
    client_tls: required
  database:
    name: gitlabhq_production
    role: gitlab
  exposure: private
```

Nothing in that entry says where GitLab runs. The *topology*, one per environment, says that: which machines exist, their addresses and logical sizes, which applications each one runs, and the environment's own network, routes and application settings. It never says how to install anything:

```yaml
nodes:
  vm03:
    hostname: matrix-dev2-vm-03
    private_ip: 10.30.0.12
    size: large
    disk_gb: 150
    applications: [caddy, openproject, nextcloud, mattermost]
  vm04:
    hostname: matrix-dev2-vm-04
    private_ip: 10.30.0.13
    size: medium
    disk_gb: 60
    applications: [sonarqube]
```

And the *sizing* file says what "medium" or "large" means in each cloud, so that a topology never mentions a machine type at all.

This is separation of concerns in the plainest sense of Dijkstra's phrase: studying one aspect of a problem in isolation, for the sake of its own consistency, while knowing that the other aspects exist [[3]](#ref-3). It sounds like tidiness. In practice it is what makes the next part possible, because when each file knows only one thing, the consequences of changing it have to be *worked out* rather than *written down*, and anything that is worked out can be worked out again.

## What one line changes

A small script, the renderer, reads the three files, checks them, and writes out everything the installation tools and the people reviewing them need: which machines exist, which machine must be allowed to reach which other machine on which port, what each application should listen on, where each one finds its dependencies, which address the database should accept each application from, and the order to install things in. It touches nothing remote. It only writes files, which are regenerated every time and never edited by hand.

The best way to see what that buys is to change one line. The GCP development topology in the repository runs SonarQube on a machine of its own. Move it onto the machine that already runs the other web applications, and remove the empty machine:

![One line moved: SonarQube from its own machine onto vm03. Before, four machines, four firewall flows between machines and no warnings. After, three machines, three flows and one warning. What the renderer works out from that one line: the machine and its flow to the database disappear, and vm03's flow to the database now also carries SonarQube; the database's access rule for SonarQube moves from vm04's address to vm03's; the kernel settings SonarQube needs move with it; the Ansible play still targets the sonarqube group, never a machine name, so no playbook changes; and a warning says SonarQube now shares a machine with the public proxy, which is allowed but worth measuring first. For the opposite move, onto a fourth machine, the tests check that GitLab's machine is untouched.](/assets/img/blog/matrixlab/one-move.svg)

Every item in that list is something a person would otherwise have to remember. The one I find most instructive is the database rule. PostgreSQL decides who may connect by address, so when SonarQube moves, a line in a file on a *different machine* has to change. Nobody moving SonarQube by hand thinks first about the database server's configuration. The renderer does not need to think about it at all: the rule is derived from where SonarQube is placed, so it moves when SonarQube does.

Two more consequences are easy to miss, and both caught me at some point. The first is listen addresses. An application that sits on the same machine as the proxy in front of it should listen only on the loopback address, because nothing else needs to reach it. Move the proxy to another machine and that application has to start listening on its private address too, or the proxy cannot reach it. The renderer gives every listener the loopback address and adds the private one only when something on another machine needs it. The second is the reverse: each application finds its dependencies from its own side, so a database on the same machine is reached at `127.0.0.1` and needs no firewall rule at all, while the same database on another machine is reached at that machine's private address and needs exactly one. No internal DNS is involved; the addresses are all known before anything exists.

The output for people matters as much as the output for tools. `connectivity.md` is a table of the flows between machines that the renderer derives from dependencies and routes, with the reason for each one. After the move, shortened slightly, it reads:

```markdown
| From | To   | TCP  | Why                                                    |
| vm01 | vm02 | 5432 | gitlab -> postgresql                                   |
| vm02 | vm01 | 443  | gitlab_runner -> gitlab                                |
| vm03 | vm02 | 5432 | openproject, nextcloud, mattermost, sonarqube -> postgresql |
```

That is something a network administrator can review and approve without opening a configuration file, and it is the same list the cloud stacks translate into each provider's inbound firewall rules, targeting the destination machines. The person and the tool see one fact, not two facts that might disagree.

## A description that says no

All of that is the pleasant half. The half I now think matters more is that the renderer refuses descriptions that cannot work, before anything is built.

Here is a topology with two mistakes in it. The proxy has been moved onto the GitLab machine, and Mattermost has been placed on a second machine as well as the first:

```text
Topology is invalid:
  - mattermost is placed on both vm02 and vm03; each application runs exactly once
  - node vm01: port 443 wanted by gitlab:https and caddy:https
```

Neither of those would have failed quietly. The port clash would have surfaced as an application that refused to start, on a machine somebody was in the middle of building. The duplicate would have produced two Mattermost installations, each with its own idea of the truth. The renderer reports both at once, in sentences that name the applications and the machine, and stops.

Among the things it refuses, each a mistake somebody would otherwise make by hand [[1]](#ref-1), are: an unknown application, or one placed twice; a required dependency that is not placed anywhere; settings for an application that is not placed; a public route to an application marked private, or routes with no proxy to serve them; two applications on one machine wanting the same port; conflicting host kernel settings (sysctls) on one machine; duplicate addresses or hostnames; where the network's range is given, an address outside it or one the cloud reserves for itself; and, for an environment OpenTofu will build, a machine size with no meaning in the target cloud.

Some things are not errors but are still worth saying. SonarQube sharing a machine with the proxy is allowed, so it produces a warning rather than a refusal. That distinction matters more than it looks. A description that refuses too much gets worked around; one that refuses nothing is a diagram. The useful position is in between: refuse what cannot work, warn about what might not, and say which is which.

I have come to think of the error messages as part of the design rather than a by-product of it. Each one names the thing, the place and the rule. That serves the person fixing the file, and it serves an AI agent asked to fix it, which will learn the rule from the message if the message states it.

## What the description does not know

The renderer can only refuse what the description names, and I learned the edges of that twice.

The port check did its job early on: it rejected two applications wanting the same port on the lab machine before anything ran. Later, a different application would not start at all, because its port was already taken by GitLab's own internal application server. That port is GitLab's private business; it is not in the catalogue, so the renderer had no way to know about it. The clash was found the old way, by a container failing. The lesson was not that the check was wrong. It was that a description is only as complete as what it names, and everything it does not name is still there.

The second time was subtler. Docker's default bridge normally uses `172.17.0.0/16`, and the networks Compose creates for each project are allocated automatically from Docker's default address pools, which include further `172.x` ranges [[4]](#ref-4). Docker tries to avoid ranges already in use on the machine, but it cannot see every network the machine will need to reach. Nobody in MatrixLab chose those ranges. Docker chose them, and that is fine until a machine sits on a network that uses the same addresses. Then a container that tries to reach an address in that range looks for it on Docker's own network and never finds it. One DNS server in the wrong range is enough to stop every pipeline job at its first download, while the machine itself resolves names perfectly well.

The fix was to bring the default into the description. An environment that needs to can now name Docker's ranges in its topology:

```yaml
docker_network:
  bridge: 10.251.0.1/24
  pools:
  - {base: 10.251.128.0/17, size: 24}
```

and once they are named, the renderer can refuse ranges that overlap the environment's own network, a machine's address or each other. An environment that does not name them keeps Docker's defaults and its machines are left alone. The general point is the one I would most like readers to take from this post: *a default you did not write down is still a decision.* It is just a decision nobody reviewed.

## The same description, different machines

The same three files describe very different environments. The local lab is one virtual machine on a laptop, described as a topology with a single node, Ansible running on the machine itself, and the applications using their own bundled databases instead of a shared PostgreSQL. A cloud environment is several machines, a shared database and a proxy, described by the same kind of file. The lab is not a special case with its own scripts. It is just another topology, which is why what works on the lab means something for the cloud.

The cloud-specific parts are kept as thin as I could make them:

![A shared core, and a thin edge for each cloud. Shared by every cloud: the topology, catalogue, renderer, Ansible roles, and one provider-free OpenTofu module that reads the rendered spec and refuses a spec for another cloud or one marked as built by hand. Per cloud, firewall rules select machines differently: GCP through network tags, from source tag to target tag; AWS through security groups, from group to group; Azure through application security groups, plus an explicit deny, because Azure allows traffic inside a virtual network by default. Machine sizes and admin access also differ per cloud. Rules select machines through each cloud's own tags or groups rather than listing their private addresses.](/assets/img/blog/matrixlab/provider-edge.svg)

What follows describes what the cloud configurations express, not a record of deployments; the repository's README says which have been run against a real provider. Everything that decides what exists and what may talk to what comes from the rendered description, through one OpenTofu module that knows nothing about any cloud. The cloud stacks only translate it into each provider's vocabulary, and the interesting differences are in how each cloud lets a firewall rule select its source and destination machines. GCP uses network tags as sources and targets of firewall rules [[5]](#ref-5); AWS lets a security group rule name another security group as its source [[6]](#ref-6); Azure uses application security groups. Azure needs one more thing: every network security group has a default inbound rule, `AllowVNetInBound`, at priority 65000, which allows traffic from anywhere in the virtual network. It cannot be deleted, only overridden by a rule with a higher priority [[7]](#ref-7). Left alone, it would quietly allow every flow the description does not. So the Azure stack adds an explicit inbound deny for the virtual network at priority 4000, below the specific allows the description produces. It is the same lesson as Docker's address ranges, in a different place: a default the description did not mention would have decided the outcome.

Two refusals in the shared module are worth naming. It refuses a rendered spec meant for a different cloud, so a GCP description cannot be applied to Azure by accident. And it refuses any environment marked as built by hand. An environment can be *described* by MatrixLab without being *owned* by it: the renderer still produces the inventory and the flow report for it, but OpenTofu will not touch its machines. That matters whenever MatrixLab meets an environment that already exists, because the safest thing a new tool can do with an existing environment is look at it without changing it.

## What describing does not do

A description that renders cleanly has not been run. The renderer's checks, and the tests around it, show that the configuration is consistent; moving an application between machines can be checked this way long before anyone moves a real machine. That is useful, and it is not the same as having done it. The repository says which parts have been exercised where, and I would rather point there than freeze a status in a post.

The design also has limits that are deliberate rather than unfinished. Changing the topology is meant for building a fresh environment. On one that already exists, moving an application installs it on its new machine but does not remove it from the old one; taking it off the old machine is a separate, explicit step. Moving the *data* an application holds is data migration, and MatrixLab does not do it: what it preserves is the description and the procedure, not the contents. Each application runs once, with no replicas. And machine addresses are fixed in the topology, so that every tool knows every address before anything exists.

The connectivity report is not a complete network policy either. It describes the inbound paths between machines that MatrixLab models, and the cloud stacks turn those into inbound rules on the destination machines. Outbound traffic is left open: the AWS stack allows all outbound traffic explicitly, GCP keeps its implied rule allowing any egress [[8]](#ref-8), and Azure's default rules allow outbound traffic to the virtual network and the internet [[7]](#ref-7). So the report says which inbound paths exist between the machines, not that every other destination is blocked.

Each of those is a place where a cleverer tool would do more. I have preferred a tool that does less and says so.

## What a description is for

I started this layer wanting to be able to rebuild an environment without remembering how. What I ended up valuing was different. The description lets me move an application by changing one line, and it works out the database rule on another machine that I would have forgotten. But its most useful property is that it says no: to two applications on one port, to an address the cloud has reserved, to Docker's ranges overlapping the network they sit on, to a spec meant for another cloud.

A description that cannot refuse anything is a diagram, and diagrams drift from the machines they describe for the same reason admin pages drift from the organisation. The description earns its place by being the thing that stops a mistake before a machine exists to make it on.

## Sources

<a id="ref-1"></a>[1] MatrixLab repository: [`documentation/topology-model.md`](https://github.com/aathawerani/MatrixLab/blob/b0da2f671e74ba54261aa92ca68b9d1e99fc0773/documentation/topology-model.md), [`scripts/render_environment.py`](https://github.com/aathawerani/MatrixLab/blob/b0da2f671e74ba54261aa92ca68b9d1e99fc0773/scripts/render_environment.py) and [`tests/test_render.py`](https://github.com/aathawerani/MatrixLab/blob/b0da2f671e74ba54261aa92ca68b9d1e99fc0773/tests/test_render.py).

<a id="ref-2"></a>[2] Kief Morris, *Infrastructure as Code*, 3rd edition, O'Reilly Media, 2025. [oreilly.com](https://www.oreilly.com/library/view/infrastructure-as-code/9781098150341/)

<a id="ref-3"></a>[3] Edsger W. Dijkstra, "On the role of scientific thought" (EWD 447), 1974; published in *Selected Writings on Computing: A Personal Perspective*, Springer-Verlag, 1982, pp. 60–66. [cs.utexas.edu](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD447.html)

<a id="ref-4"></a>[4] Docker documentation, "Networking overview": subnet allocation and `default-address-pools`. [docs.docker.com](https://docs.docker.com/engine/network/)

<a id="ref-5"></a>[5] Google Cloud documentation, "Add network tags": targets and sources for firewall rules. [docs.cloud.google.com](https://docs.cloud.google.com/vpc/docs/add-remove-network-tags)

<a id="ref-6"></a>[6] Amazon VPC User Guide, "Security group rules": security group referencing. [docs.aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)

<a id="ref-7"></a>[7] Microsoft Learn, "Network security groups": default security rules. [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

<a id="ref-8"></a>[8] Google Cloud documentation, "VPC firewall rules": implied rules. [cloud.google.com](https://cloud.google.com/firewall/docs/firewalls)
