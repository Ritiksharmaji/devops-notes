# Scenario questions

> Part of **AWS interview questions and certification** (GeeksforGeeks AWS tutorial, section 14). Notes are in my own words.

Scenario questions have no single right answer. The interviewer wants to hear **how you think**.

## A method for design questions

1. **Ask first**: how many users, which Regions, how much data, how long may it be down, what budget, what does the team know?
2. **Draw the simple version**: DNS → CDN → load balancer → app in 2+ AZs → database Multi-AZ.
3. **Walk one request** through it.
4. **Break it**: "what if this AZ, this instance, this queue fails?"
5. **Secure it**: private subnets, roles, encryption.
6. **Say the trade-off**: "I choose X because …; it costs …; with more traffic I would change …"

## A method for "it is broken" questions

```text
What changed?  →  How big is it (all users or some)?  →  Reduce the damage first (roll back)
→  Go along the path: DNS, CDN, LB, app, database  →  Fix  →  Make sure it can't return
```

Say "I would first roll back" early. It shows that you have worked in production.

## Design

**1. Design a highly available web application for one country.**

<details><summary>Answer</summary>

```text
Route 53 → CloudFront + WAF → ALB (public subnets, 3 AZs)
                                 → ECS Fargate or an Auto Scaling group (private subnets, 3 AZs)
                                      → ElastiCache
                                      → Aurora or RDS Multi-AZ (isolated subnets)
          static files: S3 behind CloudFront
```

- App is stateless: sessions in Redis, uploads in S3.
- Security groups chained: ALB → app → database.
- Secrets from Secrets Manager, roles instead of keys.
- Backups with a tested restore; alarms on 5xx, latency and database connections.
- **Trade-off:** one Region is enough for most systems. A second one costs much more; add it only if the RTO demands it.

</details>

**2. Design a photo-sharing service for users worldwide.**

<details><summary>Answer</summary>

- The client asks the API for a **presigned URL** and uploads **directly to S3**. Large files do not go through the servers.
- The S3 event goes to **SQS**, and Lambda or Fargate makes thumbnails. The queue takes peaks; failures go to a DLQ.
- Metadata in **DynamoDB**, with the key designed from the queries: `PK=USER#id`, `SK=PHOTO#time`.
- **CloudFront** serves the images. Private ones with signed URLs or cookies.
- Lifecycle rule to Intelligent-Tiering for old originals.
- **Traps to name:** the function must be idempotent, and writing thumbnails to the same bucket and prefix can start an endless loop.

</details>

**3. Design a CI/CD pipeline for a containerized app.**

<details><summary>Answer</summary>

1. Push to Git → tests, lint, dependency scan.
2. Build the image **once**, tag it with the commit id, scan it, push to **ECR** (immutable tags).
3. The pipeline gets AWS access through **OIDC and a role**, no stored keys.
4. Deploy to staging, run smoke tests.
5. Approval, then production with **blue/green or canary** on ECS, with alarms that roll back automatically.
6. Same image in all stages; only the configuration differs. Database changes are backward compatible.

GitHub Actions, GitLab or CodePipeline + CodeBuild can all do this.

</details>

**4. How would you move a 10 TB on-premises Oracle database to AWS with little downtime?**

<details><summary>Answer</summary>

- First decide: **same engine** (RDS for Oracle; faster, licence stays) or **change engine** (Aurora PostgreSQL; more work, cheaper later). For a change use the **Schema Conversion** tools, and plan time for PL/SQL.
- Network: VPN or Direct Connect. Calculate the copy time: 10 TB at 1 Gbit/s is about a day in theory, more in practice.
- **AWS DMS**: full load, then **CDC** (ongoing changes) keeps the target up to date while the old system still works.
- Validate counts and samples, test the app on the copy, rehearse.
- Cutover: stop writes, wait until the lag is zero, switch the connection string, check. Keep a way back.

</details>

**5. Traffic is quiet all day and 50 times higher for ten minutes at 8 pm. What do you do?**

<details><summary>Answer</summary>

Auto Scaling alone reacts too late for such a jump. So: **scheduled scaling** before 8 pm; CloudFront and a cache to take reads; a **queue** in front of slow writes; check database connections (RDS Proxy); check quotas such as Lambda concurrency; ask what may degrade, for example recommendations switched off. Then a load test, because the first real event should not be the test.

</details>

## Troubleshooting

**6. Users sometimes get 502 from the load balancer. Where do you look?**

<details><summary>Answer</summary>

502 from an ALB means the **target gave no valid answer**.

1. ALB access logs: `elb_status_code` 502 with `target_status_code` `-` means the target closed the connection.
2. Classic cause for "sometimes": the app's **keep-alive timeout is shorter** than the ALB's idle timeout (60 s by default). Node.js servers often need `keepAliveTimeout` raised above it.
3. App crashes or out-of-memory restarts at the same times?
4. Only during deployments? Then graceful shutdown (`SIGTERM`) or the deregistration delay is missing.

Compare: **503** = no healthy target, **504** = target too slow.

</details>

**7. A Lambda function in a VPC times out when it talks to RDS. Steps?**

<details><summary>Answer</summary>

1. Is it the **connection** or a slow **query**? Look at the logs with timings.
2. Connection: the security group of the database must allow the function's security group on the port; subnets and routes; right endpoint.
3. Works, then fails under load: **too many connections**, since each parallel execution opens its own. Use **RDS Proxy**, and create the client outside the handler.
4. Does it also call the internet or another AWS API? A function in a VPC has no internet without NAT or endpoints, so perhaps not the database but the call to Secrets Manager hangs.

</details>

**8. You can't SSH to an EC2 instance. What do you check?**

<details><summary>Answer</summary>

"**Timed out**" is the network: public IP? route to the internet gateway? security group allows port 22 from **my** IP? NACL? instance status checks? "**Permission denied**" is the login: right key, right user (`ec2-user`, `ubuntu`), key file mode 400. Better answer: use **Session Manager**, with no open port, no keys, and a log of the sessions.

</details>

**9. The bill doubled this month. What do you do?**

<details><summary>Answer</summary>

Cost Explorer: daily, group by service → find the day and service → group by usage type and Region → find the resource (CUR or tags) → CloudTrail: who created it? Usual suspects: NAT gateway traffic, forgotten test environment, logs at debug level, snapshots, cross-AZ traffic. If nobody knows the resources, treat it as a security incident. Then add a budget, anomaly detection and an owner tag, so it is seen on day one next time.

</details>

**10. An access key was pushed to a public GitHub repository. Your first ten minutes?**

<details><summary>Answer</summary>

1. **Deactivate the key** now. Deleting the commit does not help: bots read new commits within minutes.
2. If the key could assume roles or create sessions, revoke those as well.
3. **CloudTrail**: all calls by this key. Look for new users, roles, keys, instances and Lambda functions, in **every Region**.
4. Remove what the attacker made, rotate secrets the key could read, open an AWS Support case.
5. Afterwards: replace the key with a **role / OIDC**, add secret scanning and push protection, write a short review without blame.

</details>

**11. An S3 upload by an application fails with `AccessDenied`, although the role allows `s3:PutObject`. Why?**

<details><summary>Answer</summary>

Check in this order: is it really that role (`sts get-caller-identity`)? Resource ARN with `/*`? An explicit Deny in the bucket policy, for example "HTTPS only" or "only from this VPC endpoint"? The **KMS key**: writing needs `kms:GenerateDataKey`. The VPC endpoint policy? An SCP? For a bucket in another account, its bucket policy must allow the role too.

</details>

**12. A queue keeps growing and customers wait. What now?**

<details><summary>Answer</summary>

Are consumers working at all? Look at errors and at the DLQ. If they fail: a bad deployment (roll back) or one poison message (DLQ with a sensible receive count). If they are just too slow: scale out on **queue depth per worker** or on the age of the oldest message, check that the database behind them can take it, increase the batch size. Alarm on **ApproximateAgeOfOldestMessage**, because it shows what customers feel.

</details>

## Behaviour questions

Prepare three short true stories in the **STAR** form: **S**ituation, **T**ask, **A**ction, **R**esult.

- An outage or bug you worked on, and what you changed afterwards.
- Something you automated, with a number ("40 minutes by hand → 5 minutes").
- A disagreement about a technical choice.

Your own projects count. "I deployed my app on AWS, it failed because …, I found it by …" is better than a perfect definition.

"I don't know, but I would look at …" is a good answer. A guess sold as a fact is not.

## Common mistakes

- Naming ten services without saying **why**.
- A multi-Region Kubernetes design for a shop with 100 users.
- Forgetting security, cost and monitoring until asked.
- Fixing before asking **what changed**.

---

← [50 AWS interview questions](01-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Certification path](03-certification-path.md) →
