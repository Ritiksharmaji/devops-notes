# Scaling EC2: how Auto Scaling works

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

## Two ways to grow

| | **Vertical** (scale up) | **Horizontal** (scale out) |
|---|---|---|
| Meaning | A bigger server | More servers |
| Downtime | Yes: stop, change the type, start | No |
| Limit | The biggest instance type | Practically none |
| Survives a broken server | No | Yes |
| Needs from your app | Nothing | It must be **stateless** |
| Typical for | Databases, old software | Web apps, APIs, workers |

**Stateless** means any server can answer any request. So nothing important stays on the server's disk or memory: sessions go to Redis or a signed cookie, uploads to S3, data to the database.

**Amazon EC2 Auto Scaling** does horizontal scaling for you. It has two jobs, and the second is used even by people who never scale:

1. **Change the number** of servers with the load.
2. **Keep the number**: replace a broken server without waking anybody.

The service itself has no extra charge. You pay for the instances, load balancer and CloudWatch alarms.

## The three parts

```text
Launch template  ──►  Auto Scaling group  ◄──  Scaling policy
"what a server        "how many, in which       "when to change
 looks like"           subnets, healthy?"        the number"
```

### 1. Launch template

The recipe for a server: AMI, instance type, security groups, IAM role, disk, user data. It has **versions**, so you can go forward and back.

> **Launch configurations are the old way.** They can't use newer instance types, and accounts created since 1 October 2024 can't create them at all. If a tutorial uses one, use a launch template instead.

### 2. Auto Scaling group (ASG)

| Setting | Meaning |
|---|---|
| **Min** | Never fewer than this |
| **Max** | Never more than this: your protection against a huge bill |
| **Desired** | How many should run now. Policies move it between min and max |
| **Subnets** | Give at least two AZs; the group spreads servers evenly |
| **Health check** | How it knows that a server is broken |

If a whole AZ fails, the group starts the missing servers in the others.

### 3. Scaling policies

| Policy | How it decides | Use it for |
|---|---|---|
| **Target tracking** | "Keep average CPU at 50 %", like a thermostat | **The default choice** |
| **Step scaling** | "+1 at 60 %, +3 at 80 %" from your own CloudWatch alarm | Special reactions |
| **Simple scaling** | One alarm, one action, then wait (cooldown) | Old; avoid |
| **Scheduled** | At a fixed time: "10 servers at 9:00" | Known peaks, office hours |
| **Predictive** | Learns daily and weekly patterns and starts servers **before** the peak | Regular traffic, slow-starting apps |

You can combine them. If several target tracking policies disagree, the group grows when **any** wants more and shrinks only when **all** agree. Availability goes first.

**Which metric?**

| App | Metric |
|---|---|
| Web app that uses the CPU | `ASGAverageCPUUtilization` |
| Web app behind an ALB that mostly waits | `ALBRequestCountPerTarget` |
| Queue worker | Messages waiting per server (custom metric) |

The metric must go **down when you add servers**. Total requests of the site is a bad one: it stays the same however many servers you have.

EC2 sends metrics every 5 minutes by default. Turn on **detailed monitoring** (1 minute, charged) so that scaling reacts faster.

## Life of an instance in a group

```text
Pending ──► InService ──► Terminating ──► Terminated
   │                          │
   └─ launch hook             └─ termination hook
```

- **Default instance warmup:** how many seconds a new server needs before its metrics count. Without it, a starting server with high CPU can trigger even more servers. Set it.
- **Lifecycle hooks** pause a server at the start or end, for example to copy logs away before it disappears. The default waiting time is one hour, so your script should report when it's done.
- **Warm pool:** servers that are prepared and then stopped, for apps that take long to start.
- **Scale-in protection:** "don't remove this server", for a long job.
- **Suspend processes:** for example stop `Terminate` while you investigate a server.

## Health checks

| Type | Notices |
|---|---|
| **EC2** (default) | The machine or its hardware is broken |
| **ELB** | The load balancer says the app doesn't answer |
| **EBS** | A volume is not reachable |

With only the EC2 check, a server whose app has crashed looks **healthy**. Behind a load balancer always turn on the **ELB** type.

The **grace period** is the time a new server has before a failed check counts. In the console the default is 300 seconds, but with the CLI it is **0**. If it's too short, the group kills servers that are still booting, again and again.

## Saving money: mixed instances

One group can use several instance types, and mix On-Demand with **Spot** (spare capacity at a discount; AWS can take it back with a 2-minute warning). A usual setup: a small On-Demand base, everything above it on Spot, and many instance types allowed so there is nearly always capacity. The `price-capacity-optimized` strategy picks pools that are cheap and unlikely to be interrupted.

## Releasing a new version: instance refresh

Changing the launch template does nothing to running servers. An **instance refresh** replaces them in small batches:

| Setting | Meaning | Default (no maintenance policy) |
|---|---|---|
| Min healthy percentage | How much must stay in service | 90 % |
| Max healthy percentage | How far it may go above the normal number | 100 % |
| Instance warmup | Wait after each new server | The group's default warmup |
| Skip matching | Leave servers that are already right | Off in the CLI, on in the console |
| Auto rollback | Go back if it fails or an alarm fires | Off |

For **rollback** you need numbered launch template versions (not `$Latest` or `$Default`) and a real AMI id, not an SSM parameter alias. The [lab](08-create-an-auto-scaling-group.md) does it this way.

## Not only EC2

ECS services, DynamoDB, Aurora replicas and others scale with **Application Auto Scaling**, a sister service with the same ideas. For containers see [ECS](../ecs.md).

## Common mistakes

- **State on the server.** Users get logged out when it is removed.
- **Min = 1.** Then there is no high availability, only automatic repair with a gap.
- **Installing everything in user data.** Start takes ten minutes, and it fails when a package site is down. Bake an AMI instead, and keep user data short.
- **Scaling the app but not the database.** 20 servers × 20 connections can be more than the database accepts. See RDS Proxy in [RDS](../rds.md).
- **Changing servers by hand.** The change is gone with the next replacement.

---

← [Bastion hosts and reaching a private EC2 instance](06-bastion-and-private-access.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating an Auto Scaling group](08-create-an-auto-scaling-group.md) →
