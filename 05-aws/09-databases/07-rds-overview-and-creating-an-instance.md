# RDS overview and creating an instance

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

**This is the short version.** The full notes, with ECS connected to the database, are in [Amazon RDS](../rds.md).

## What it is

**Amazon RDS** runs a relational database for you. AWS does the server, the patches, the backups and the failover. You do the tables, the queries, the users and the network rules. You get no SSH access and no real superuser.

**Engines:** PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2, and [Aurora](06-amazon-aurora.md).

## The ideas in one table

| Idea | In one line | Full notes |
|---|---|---|
| **DB instance** | One database server with its own disk | [Building blocks](../rds.md#2-the-building-blocks) |
| **Endpoint** | The DNS name you connect to; never use the IP | same |
| **Subnet group** | Subnets in at least 2 AZs where RDS may place it | [Networking](../rds.md#4-networking) |
| **Security group** | Who can reach the port: only the app | same |
| **Parameter group** | Engine settings; the default group can't be edited | [Building blocks](../rds.md#2-the-building-blocks) |
| **Multi-AZ** | A synchronous standby for **failure** | [High availability](../rds.md#5-high-availability-multi-az) |
| **Read replica** | An asynchronous copy for **more reads** | [Read replicas](../rds.md#6-read-replicas) |
| **RDS Proxy** | Shares a few connections among many clients | [Connections](../rds.md#9-connections-and-rds-proxy) |
| **Blue/green deployment** | Test an upgrade on a synced copy, then switch in a short moment | [Upgrades](../rds.md#11-upgrades-and-changes) |

**Multi-AZ or read replica?** The most asked RDS question. Multi-AZ = availability, automatic failover, same endpoint. Read replica = performance, own endpoint, may be a little behind. Many production systems use both.

## Create an instance: console

1. RDS → **Create database** → full configuration, not "easy create", so that you see all the choices.
2. **Engine:** PostgreSQL, a current major version.
3. **Template:** Dev/Test. The *Production* template turns on Multi-AZ, which costs about double.
4. **Settings:** identifier `notes-quick`, master user `notesadmin`, credentials **managed in AWS Secrets Manager**.
5. **Instance and storage:** `db.t4g.micro`, gp3, 20 GiB.
6. **Connectivity:** your VPC, **Public access: No**, a security group that allows only the app.
7. **Additional configuration:** initial database name, backup retention 7 days, deletion protection for real data.
8. **Create**, then wait until the status is **Available**.

**Initial database name is easy to miss.** Without it, PostgreSQL has only the `postgres` database, and your app reports `database "notesdb" does not exist`.

## Create an instance: CLI

**Billable** (new accounts may have free-tier credits). Clean up at the end.

```bash
export AWS_REGION=ap-south-1
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[].SubnetId' --output text)

aws rds create-db-subnet-group --db-subnet-group-name notes-quick-subnets \
  --db-subnet-group-description "Notes quick" --subnet-ids $(echo $SUBNETS)

APP_SG=$(aws ec2 create-security-group --group-name notes-quick-app \
  --description "App servers" --vpc-id $VPC --query GroupId --output text)
DB_SG=$(aws ec2 create-security-group --group-name notes-quick-db \
  --description "Database" --vpc-id $VPC --query GroupId --output text)

# only members of the app security group may open the port
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $APP_SG

aws rds create-db-instance --db-instance-identifier notes-quick \
  --engine postgres --engine-version 17 \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 --storage-encrypted \
  --db-name notesdb \
  --master-username notesadmin --manage-master-user-password \
  --db-subnet-group-name notes-quick-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --backup-retention-period 7

aws rds wait db-instance-available --db-instance-identifier notes-quick
aws rds describe-db-instances --db-instance-identifier notes-quick \
  --query 'DBInstances[0].{endpoint:Endpoint.Address,port:Endpoint.Port,secret:MasterUserSecret.SecretArn}'
```

Creating it takes several minutes.

## Connect

The database is private, so connect from **inside the VPC**: from an EC2 instance or an ECS task that has the `notes-quick-app` security group. From a laptop, use [Session Manager port forwarding](../rds.md#4-networking).

```bash
# no-run  (interactive; run it inside the VPC)
curl -o global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
psql "host=<endpoint> port=5432 dbname=notesdb user=notesadmin sslmode=verify-full sslrootcert=global-bundle.pem"
```

If it hangs and then times out, the problem is the **network** (security group, subnets, VPC). If it answers with an error such as "password authentication failed", the network is fine.

## Clean up

```bash
aws rds delete-db-instance --db-instance-identifier notes-quick \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier notes-quick
aws rds delete-db-subnet-group --db-subnet-group-name notes-quick-subnets
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $APP_SG
```

Delete `DB_SG` first: its rule mentions `APP_SG`, and AWS refuses to delete a group that is still referenced.

**Stopping is not deleting.** A stopped instance still costs storage and backups, and RDS **starts it again after 7 days**.

## Common mistakes

- **Public access: Yes, with `0.0.0.0/0`**, because it was the fast way to connect. Bots find it within minutes.
- **The master user in the app.** Create a [limited user](../rds.md#step-5-make-a-limited-app-user).
- **No encryption at creation.** You can't simply switch it on later.
- **Believing that a Multi-AZ standby serves reads.** In the two-instance form it does not.

---

← [Amazon Aurora](06-amazon-aurora.md) | [Section overview](README.md) · [Quick view](notes.md) | [RDS backups](08-rds-backups.md) →
