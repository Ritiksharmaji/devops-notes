# EC2 instance types

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## What it is

The **instance type** decides the hardware: vCPUs, memory, network speed, and sometimes local disks or GPUs. Picking a type that fits is the easiest way to save money.

## Reading a name

```
   m  8  g  d . 2xlarge
   │  │  │  │      └── size
   │  │  └──┴───────── options: g = Graviton (Arm) CPU, d = local NVMe disk
   │  └─────────────── generation (higher = newer)
   └────────────────── family (series): general purpose
```

**Options after the number:**

| Letter | Meaning |
|---|---|
| `a` | AMD processor |
| `i` | Intel processor |
| `g` | AWS **Graviton** processor (Arm) |
| `d` | Has instance store disks |
| `n` | More network and EBS speed |
| `b` | More block storage (EBS) speed |
| `e` | Extra memory, storage or GPU memory, depending on the family |
| `z` | High CPU frequency |
| `flex` | Cheaper version for apps that don't use the full CPU all the time |

The meaning depends on the **position**: `i4g` is the *I* family (storage), generation 4, Graviton. `m7i` is the *M* family, generation 7, Intel.

**Sizes** go `nano, micro, small, medium, large, xlarge, 2xlarge ...`. In most families, each step up doubles the CPU and memory. `metal` gives you the whole server without a hypervisor.

## Families

| Group | Families | Good for |
|---|---|---|
| **General purpose** | T, M, Mac | Web apps, APIs, small databases, dev machines |
| **Compute optimised** | C | Batch jobs, video encoding, game servers, busy APIs |
| **Memory optimised** | R, X, U, z | Big databases, caches, in-memory analytics |
| **Storage optimised** | I, D, Im, Is | NoSQL, search, data warehouses that need fast or large local disks |
| **Accelerated computing** | P, G, Trn, Inf, F, VT | GPU training, inference, graphics, FPGA |
| **HPC** | Hpc | Large scientific simulations |

**A quick rule from CPU and memory:** C has about 2 GiB per vCPU, M about 4 GiB, R about 8 GiB. If memory is full and the CPU is idle, move from M to R. If the CPU is full and memory is free, move to C.

## T instances and CPU credits

T types (`t3`, `t3a`, `t4g`, `t8i`, `t9g`) are **burstable**. They have a low **baseline** CPU level. Below the baseline they earn **CPU credits**; above it they spend them.

```
CPU % ▲      ┌──┐ burst: spends credits
      │      │  │
 base │──────┼──┼──────────────  baseline
      │ earns│  │ earns credits
      └──────┴──┴──────────────► time
```

| Credit mode | When credits run out |
|---|---|
| **standard** | The CPU is held down to the baseline. The app feels slow for "no reason" |
| **unlimited** | It keeps bursting, and long bursts above the baseline are **charged extra** |

T3, T3a, T4g, T8i and T9g start in **unlimited** mode by default; the older T2 starts in standard mode. Watch `CPUCreditBalance` in CloudWatch. If the CPU is busy all day, an M or C type is the better choice.

## Graviton (Arm)

Types with `g` usually give more work for the same money. The condition is that your software runs on **arm64**. Node, Java, Python and most Docker images do; build your own images for `linux/arm64`. You can't change an existing instance from x86 to Arm, because its disk holds x86 programs: launch a new one from an arm64 AMI.

## Which type should I pick?

1. Start with a **new generation**: usually faster for similar money. (GfG and older guides use `t2.micro`; T2 is a previous generation.)
2. Small app or test: a T type. Steady production app: M.
3. Measure CPU, memory, disk and network for a week or two. **Memory is not in the default CloudWatch metrics**: install the CloudWatch agent.
4. Resize. **AWS Compute Optimizer** looks at your usage and suggests a type.

```bash
# free-tier eligible types in your Region
aws ec2 describe-instance-types --region ap-south-1 \
  --filters Name=free-tier-eligible,Values=true \
  --query "InstanceTypes[].InstanceType" --output text

# compare a few
aws ec2 describe-instance-types --region ap-south-1 \
  --instance-types t3.micro m7i.large c7g.large r7g.large \
  --query "InstanceTypes[].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB,ProcessorInfo.SupportedArchitectures[0]]" \
  --output table

# find types by need: 2 vCPUs, 4-8 GiB, Arm
aws ec2 get-instance-types-from-instance-requirements --region ap-south-1 \
  --architecture-types arm64 --virtualization-types hvm \
  --instance-requirements 'VCpuCount={Min=2,Max=2},MemoryMiB={Min=4096,Max=8192}' \
  --query "InstanceTypes[].InstanceType" --output text

# is a type sold in my AZs?
aws ec2 describe-instance-type-offerings --region ap-south-1 \
  --location-type availability-zone \
  --filters Name=instance-type,Values=m7i.large \
  --query "InstanceTypeOfferings[].Location" --output text
```

All of these only read data and are free. **Console:** EC2 > Instance Types has the same filters and a compare view.

## Common mistakes

- **One big server instead of two small ones.** Two small ones survive an AZ problem and cost about the same.
- **A T type for constant heavy CPU.** Slow in standard mode, surprise cost in unlimited mode.
- **An x86 AMI on a Graviton type** (or the other way round): the launch fails because the architecture does not match.
- **Assuming the newest type is everywhere.** Not every Region or AZ sells every type.
- **Ignoring EBS limits.** Small sizes also have a small disk throughput, so a slow database may need a bigger size, not a faster volume.

---

← [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 pricing](04-pricing.md) →

---

← [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 pricing](04-pricing.md) →

---

← [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 pricing](04-pricing.md) →
