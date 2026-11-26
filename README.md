# Set up Claude Code for your developers on Amazon Bedrock

## A step-by-step guide for someone doing this for the first time

This guide takes you from an empty AWS account to a working system. In that system, developers use Claude Code through Amazon Bedrock, each developer has spending limits, and the cost of each team shows up separately in AWS.

You don't need to know Claude Code, Bedrock, Cognito or Docker beforehand. Each step tells you:
- what you're doing and why,
- where to type it,
- what to change,
- how to check it worked,
- what to do if it didn't.

Every file you need is written out in full inside the step that creates it. You never have to look anywhere else to set it up.

**How to read this guide**

1. Read **Part 1** once. It explains what you're building in plain words.
2. Do **Part 2** before you touch AWS. It lists what you need and has a form to fill in.
3. Follow **Part 3** in order, step by step. Don't skip steps or change their order.
4. Run the checks in **Part 4**.
5. Parts 5 to 10 are for later: going live, daily use, changes, tuning, upkeep and fixing problems.
6. The appendices explain *why* things are built this way, and hold reference tables. You don't need them to set things up.

**Notes in square brackets**

| Note | What it means for you |
|---|---|
| [verified] | Confirmed in official AWS or Anthropic documentation. You can rely on it |
| [assumed by ai] | Not confirmed. The step should work, but watch the result closely the first time |
| [mentioned by user] | A requirement the project owner set |
| [check V1] (and similar) | Depends on an open question listed in Part 2.6. The step tells you what to do if it fails |

---

## Contents

- [Part 1 — Understand what you are building](#part-1--understand-what-you-are-building)
- [Part 2 — Get ready](#part-2--get-ready)
- [Part 3 — Build it, step by step](#part-3--build-it-step-by-step)
  - [Stage 1 — Prepare AWS](#stage-1--prepare-aws)
  - [Stage 2 — Create the sign-in system](#stage-2--create-the-sign-in-system)
  - [Stage 3 — Create the server](#stage-3--create-the-server)
  - [Stage 4 — Create certificates and passwords](#stage-4--create-certificates-and-passwords)
  - [Stage 5 — Install and configure the software](#stage-5--install-and-configure-the-software)
  - [Stage 6 — Set spending limits and scheduled jobs](#stage-6--set-spending-limits-and-scheduled-jobs)
  - [Stage 7 — Connect the developers](#stage-7--connect-the-developers)
- [Part 4 — Check that everything works](#part-4--check-that-everything-works)
- [Part 5 — Go live](#part-5--go-live)
- [Part 6 — Everyday use](#part-6--everyday-use)
- [Part 7 — Making changes](#part-7--making-changes)
- [Part 8 — Tuning](#part-8--tuning)
- [Part 9 — Looking after the system](#part-9--looking-after-the-system)
- [Part 10 — When things go wrong](#part-10--when-things-go-wrong)
- [Appendix A — Why it is built this way](#appendix-a--why-it-is-built-this-way)
- [Appendix B — Every setting in one table](#appendix-b--every-setting-in-one-table)
- [Appendix C — Reference](#appendix-c--reference)
- [Appendix D — Practise in a sandbox first](#appendix-d--practise-in-a-sandbox-first)

---

## Part 1 — Understand what you are building

### 1.1 The problem

Your company has two teams of developers. Each developer works on their own Amazon EC2 virtual machine, using VS Code with the Claude Code extension. Claude Code needs an AI model to talk to. Here that model is Claude, running in **Amazon Bedrock**, which is AWS's AI model service.

If every developer connected to Bedrock directly, three things would go wrong:
- You couldn't stop a developer from spending too much.
- You couldn't easily see which team spent what.
- Every developer machine would need AWS keys.

### 1.2 The solution

You put a **gateway** in the middle: a small server that every request passes through. The gateway:
1. **Checks who the developer is.** The developer signs in once with a password and a 6-digit code from a phone app.
2. **Checks their spending limit.** If they're over their daily, weekly or monthly limit, it refuses the request.
3. **Sends the request to Bedrock in the developer's name**, so AWS records who made it.
4. **Sends each team's requests to that team's own Bedrock entry point**, so AWS can show the cost per team.
5. **Records how many tokens each session used**, and saves the counts to a file.

### 1.3 The pieces

| Piece | What it is, in plain words | Where it lives |
|---|---|---|
| **Claude Code** | The AI coding assistant developers use in VS Code or a terminal | Each developer's EC2 |
| **Amazon Bedrock** | The AWS service that runs the Claude models | AWS |
| **Inference profile** | A named entry point into a Bedrock model. You create one per team per model, and label each with the team's name, so AWS can split the bill | AWS Bedrock |
| **Amazon Cognito** | The AWS service that stores developer accounts, passwords and the phone-app codes | AWS |
| **Gateway server** | One small EC2 machine (t4g.small) that runs the five programs below | Your AWS network |
| **Claude apps gateway** | Anthropic's gateway program, the brain of the system | On the gateway server |
| **PostgreSQL** | A database where the gateway keeps limits and spending totals | On the gateway server |
| **Caddy** | The "front door". It handles HTTPS and passes requests to the right program | On the gateway server |
| **OpenTelemetry collector** | Receives usage numbers and writes them to a file | On the gateway server |
| **Admin console** | A web page where admins see spending and change limits | On the gateway server |
| **Docker** | Runs each of the five programs in its own sealed box, called a *container* | On the gateway server |
| **IAM roles** | AWS permission sets. They say what the gateway may do in AWS | AWS |
| **S3 bucket** | AWS file storage. Holds weekly database backups | AWS |

### 1.4 What happens when a developer types a prompt

1. Claude Code sends the prompt to the gateway server over HTTPS.
2. Caddy, the front door, receives it and passes it to the gateway program.
3. The gateway checks the developer's sign-in token and looks up their spending in PostgreSQL. If they're over a limit, it replies "spend limit reached" and stops. [verified]
4. The gateway works out which team the developer belongs to, and picks that team's Bedrock entry point.
5. The gateway gets temporary AWS permission *in the developer's name*. That permission lasts an hour and is then renewed. [verified]
6. Bedrock runs the model. It may run it in a data centre outside India, because the "global" entry points used here send work wherever there is capacity. [verified]
7. The answer streams back to the developer. The gateway adds the cost to the developer's running totals. [verified]
8. Every 5 minutes, Claude Code sends its token counts. The gateway passes them to the collector, which saves them to a file.

```
 Developer laptop ──office VPN──┐                                   ┌──► Cognito (sign-in)
                                ▼                                   │
 Developer EC2 (Claude Code) ──HTTPS──► Gateway server ─────────────┤
                                         ├ Caddy (front door)       │
                                         ├ Claude apps gateway ─────┴──► Bedrock (Claude models)
                                         ├ PostgreSQL (limits, totals)
                                         ├ Collector (usage file)
                                         └ Admin console (web page)
```

### 1.5 Words you will see

| Word | Meaning |
|---|---|
| **Token** | A small piece of text (part of a word). AI models charge per token |
| **Spend cap** | A spending limit, for example $60 a day for one developer |
| **TOTP / MFA** | The 6-digit code from a phone app such as Google Authenticator. MFA means "multi-factor authentication": a password plus a code |
| **OIDC** | The standard sign-in method that Cognito and the gateway use to talk to each other |
| **STS / assume role** | How the gateway borrows temporary AWS permission in a developer's name |
| **IMDS** | A service inside every EC2 machine that hands out the machine's AWS permissions. It's protected here so only the gateway can use it |
| **Container** | A sealed box that runs one program. You can't change it while it runs, only replace it |
| **Image** | The template a container is started from |
| **Digest** | A unique fingerprint of an image. Pinning by digest means you always run exactly the same image |
| **Heredoc** | A shell command such as `cat > file <<'EOF' ... EOF` that writes everything between the two `EOF` lines into a file. Most files in this guide are created this way |
| **Region ap-south-1** | AWS Mumbai. Everything here is created in this Region |

### 1.6 What it can and cannot do

**It can:**
- Let developers use Sonnet, Opus and Haiku through Bedrock, with no AWS keys on their machines.
- Require a password and a phone code at sign-in.
- Enforce per-developer limits: daily, weekly, monthly, or any combination. [verified]
- Show cost per team in AWS Cost Explorer. [verified]
- Record each Bedrock call under the developer's email in AWS CloudTrail. [verified]
- Let each team use only its own models.
- Save token usage per session to a file.
- Keep all logs and backups inside India, at almost no cost.

**It cannot:**

| It cannot | Why |
|---|---|
| Limit by number of tokens | Limits are in US dollars only [verified] |
| Give a team one shared budget | A team limit applies to each member separately [verified] |
| Limit spending per model | Not offered by the gateway [assumed by ai]. Instead, remove a model from a team |
| Match the AWS bill to the cent | The gateway estimates cost from list prices. Part 8 shows how to correct it [verified] |
| Keep model processing inside India | These three models only run through global routing from Mumbai [verified]. Appendix A explains the Haiku 4.5 exception |
| Keep working if the server fails | There is one server and no backup server [mentioned by user] |
| Offer web search or Remote Control in Claude Code | These don't work through the gateway [verified] |
| Sign in automated jobs | Sign-in always needs a person with a browser [verified] |

---

## Part 2 — Get ready

### 2.1 Skills you need

- Copying commands into a Linux terminal and running them.
- Basic AWS Console navigation.

You don't need to write code.

### 2.2 Access you need

| You need | Why | How to check |
|---|---|---|
| An AWS user or role with admin rights in the account | You'll create roles, sign-in pools, servers and storage | Run `aws sts get-caller-identity`. It should show your identity |
| AWS CLI version 2, or AWS CloudShell in ap-south-1 | All AWS commands use it | `aws --version` |
| A private network (subnet) in ap-south-1 with internet access through a NAT gateway | The gateway must reach Cognito and Bedrock | VPC console → Route tables. The subnet's route table has `0.0.0.0/0` pointing to `nat-...` |
| That subnet in the **same Availability Zone** as the developer EC2s | Avoids network transfer charges [assumed by ai] | EC2 console → instance details → Availability Zone |
| Office laptops that reach the AWS network over the site-to-site VPN | Developers open a sign-in page on their laptop | From a laptop, `ping` a private IP in the VPC |
| A phone with an authenticator app, for each developer | For the 6-digit code | — |

### 2.3 Fill in this form

Write down each value before you start. You'll use them in step 2.4.

| Name | Example | Where to find it |
|---|---|---|
| `VPC_ID` | `vpc-0abc1234` | VPC console → Your VPCs |
| `SUBNET_ID` | `subnet-0abc1234` | VPC console → Subnets. Pick the private subnet in the developers' Availability Zone |
| `ROUTE_TABLE_ID` | `rtb-0abc1234` | VPC console → Subnets → your subnet → Route table |
| `DEV_SG_ID` | `sg-0abc1234` | EC2 console → a developer instance → Security tab |
| `DEV_ROLE_NAME` | `dev-ec2-role` | EC2 console → a developer instance → IAM role |
| `OFFICE_CIDR` | `10.100.0.0/16` | Ask your network team for the office address range |
| `GW_PRIVATE_IP` | `10.0.1.50` | Pick an unused address inside `SUBNET_ID` |
| `CLAUDE_VERSION` | `2.1.300` | The Claude Code version you'll use everywhere. It must be 2.1.293 or later |
| Developer list | `dev1@company.com → team-a` | Your team list: email and team for each person, plus the admins |

### 2.4 Save the form as a file on your workstation

**What you're doing.** You're saving the values from 2.3 in a file, so every later command can use them. Later steps add more values to the same file automatically.

**Where.** Your admin workstation: your own terminal, or AWS CloudShell.

**Change before running.** Replace every `<...>` with your value from 2.3.

```bash
cat > ~/claude-gw.env <<'EOF'
export AWS_REGION=ap-south-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export VPC_ID=<VPC_ID>
export SUBNET_ID=<SUBNET_ID>
export ROUTE_TABLE_ID=<ROUTE_TABLE_ID>
export DEV_SG_ID=<DEV_SG_ID>
export DEV_ROLE_NAME=<DEV_ROLE_NAME>
export OFFICE_CIDR=<OFFICE_CIDR>
export GW_PRIVATE_IP=<GW_PRIVATE_IP>
export GW_URL=https://<GW_PRIVATE_IP>
export BACKUP_BUCKET=claude-gw-backup-${ACCOUNT_ID}
export CLAUDE_VERSION=<CLAUDE_VERSION>
export APP_NAME=claude-code
export SONNET_GLOBAL=global.anthropic.claude-sonnet-5-5
export OPUS_GLOBAL=global.anthropic.claude-opus-5-5
export HAIKU_GLOBAL=global.anthropic.claude-haiku-5-5
EOF
chmod 600 ~/claude-gw.env
source ~/claude-gw.env
```

**Check.** `echo $GW_URL $ACCOUNT_ID` prints your gateway address and your 12-digit account number.

> **Every time you open a new terminal**, run `source ~/claude-gw.env` first. Otherwise the commands won't know your values.

### 2.5 How long it takes

| Stage | What | Rough time [assumed by ai] |
|---|---|---|
| 1 | Prepare AWS | 30 min |
| 2 | Sign-in system | 20 min |
| 3 | Server | 30 min |
| 4 | Certificates and passwords | 15 min |
| 5 | Software | 1–2 hours, plus the admin console adaptation |
| 6 | Limits and jobs | 15 min |
| 7 | Developers | 15 min per developer |
| Part 4 | Checks | 1 hour, then wait 24–48 hours for the cost report |

### 2.6 Open questions this guide will answer as you go

Some facts couldn't be confirmed in advance. The step that depends on each one tells you what to do if it fails.

| ID | Question | Answered in | If the answer is "no" |
|---|---|---|---|
| V1 | Will Cognito and Claude Code accept a plain IP address (`https://10.0.1.50`) as the gateway address? | Step 2.3, test T1 | Use a name instead (Part 7, change C7) |
| V2 | Can the gateway read team groups from Cognito's sign-in token? | Test T3 | Part 10, "user has no models" |
| V3 | Is the Haiku 5.5 entry point called `global.anthropic.claude-haiku-5-5`? | Step 1.1 | Use the name AWS shows you |
| V4 | Do Bedrock calls appear in CloudTrail? | Test T4 | Nothing to fix |
| V5 | Is there an arm64 build of the chosen Claude Code version? | Step 5.1 | Use an x86 t3 server |
| V6 | Does the 5-minute reporting interval take effect? | Test T8 | Accept the default |
| V7 | Does the VS Code extension use the gateway sign-in? | Step 7.3 | Sign in from VS Code's terminal |
| V8 | Is Anthropic's model-access form submitted? | Step 1.1 | Submit it |
| V9 | Are Bedrock's usage limits high enough? | Step 1.1 | Request an increase |
| V10 | What does Bedrock charge in Mumbai? | Part 8 | Correct the estimate |
| V11 | Does usage data arrive from developers? | Test T8 | Part 10 |

---

## Part 3 — Build it, step by step

Work through the stages in order. Each step has the same parts:

> **What you're doing** · **Why** · **Where** · **Change before running** · the commands · **Check** · **If it fails**

Don't start a step until the previous step's **Check** has passed.

---

### Stage 1 — Prepare AWS

In this stage you create everything the gateway needs inside AWS:
- The team entry points into Bedrock.
- The permissions.
- A block so developers can't go around the gateway.
- Backup storage.
- A firewall.

All of it is done from your **admin workstation**.

#### Step 1.1 — Confirm Bedrock is ready

**What you're doing.** Checking that the three Claude models are available in Mumbai, and that your account is allowed to use them.

**Why.** Every later step depends on these models. Bedrock refuses requests (error 403) until Anthropic's short use-case form has been submitted for the account. [verified]

**Where.** Admin workstation, then the AWS Console.

**Change before running.** Nothing.

```bash
source ~/claude-gw.env
aws bedrock list-inference-profiles --region $AWS_REGION --type-equals SYSTEM_DEFINED \
  --query "inferenceProfileSummaries[?starts_with(inferenceProfileId,'global.anthropic')].[inferenceProfileId,status]" \
  --output table
```

Then, in the AWS Console:
1. Open **Amazon Bedrock → Model catalog**. Click any Anthropic model. If a use-case form appears, fill it in and submit it. [check V8]
2. Open **Service Quotas → Amazon Bedrock**. Search for each model and write down its "tokens per minute" and "requests per minute" limits. [check V9]

**Check.** The table lists `global.anthropic.claude-sonnet-5-5`, `global.anthropic.claude-opus-5-5` and a Haiku 5.5 entry, all `ACTIVE`.

**If it fails.**
- If the Haiku name is different, edit `HAIKU_GLOBAL` in `~/claude-gw.env` to match, then run `source ~/claude-gw.env`. [check V3]
- If a model is missing entirely, stop. That model isn't available to your account yet.

#### Step 1.2 — Create the team entry points (application inference profiles)

**What you're doing.** Creating six Bedrock entry points: Sonnet, Opus and Haiku for team A, and the same three for team B. Each is labelled with its team's name.

**Why.** AWS adds an entry point's label to the cost of every call made through it. That's how Cost Explorer can show cost per team. [verified]

**Where.** Admin workstation.

**Change before running.** If your teams aren't called `team-a` and `team-b`, change the names here, and use the same names in steps 2.4 and 5.4.

```bash
source ~/claude-gw.env
create_profile () {  # name, team, model
  aws bedrock create-inference-profile --region $AWS_REGION \
    --inference-profile-name "$1" --description "Claude Code - $2" \
    --model-source copyFrom="arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/$3" \
    --tags key=team,value="$2" key=app,value="$APP_NAME" \
    --query inferenceProfileArn --output text
}
{
  echo "export A_SONNET=$(create_profile team-a-sonnet team-a $SONNET_GLOBAL)"
  echo "export A_OPUS=$(create_profile   team-a-opus   team-a $OPUS_GLOBAL)"
  echo "export A_HAIKU=$(create_profile  team-a-haiku  team-a $HAIKU_GLOBAL)"
  echo "export B_SONNET=$(create_profile team-b-sonnet team-b $SONNET_GLOBAL)"
  echo "export B_OPUS=$(create_profile   team-b-opus   team-b $OPUS_GLOBAL)"
  echo "export B_HAIKU=$(create_profile  team-b-haiku  team-b $HAIKU_GLOBAL)"
} >> ~/claude-gw.env
source ~/claude-gw.env
```

The six resulting addresses (ARNs) are saved into your values file automatically.

**Check.**

```bash
aws bedrock list-inference-profiles --region $AWS_REGION --type-equals APPLICATION \
  --query "inferenceProfileSummaries[].[inferenceProfileName,status]" --output table
echo $A_SONNET
```

You should see six profiles marked `ACTIVE`, and an ARN starting with `arn:aws:bedrock:ap-south-1:`.

**If it fails.** If the CLI rejects `copyFrom=` [assumed by ai], create one profile in the Bedrock console under **Cross-Region inference → Application inference profiles** to see the accepted format. Then adjust the command.

#### Step 1.3 — Create the permissions (IAM roles)

**What you're doing.** Creating two permission sets.
- **`claude-gateway-host`** belongs to the gateway server. It may do only two things: borrow the second role, and save backups.
- **`claude-gateway-bedrock-user`** is the role the gateway borrows for each developer, once an hour. It may call only the six team entry points and the models behind them.

**Why.** Each part gets only the access it needs. Because the server role has no Bedrock access, even if the server is misused it can't call Bedrock outside these rules. [verified: the gateway doesn't need it]

**Where.** Admin workstation.

**Change before running.** Nothing. The commands use your saved values.

First, write the five permission files:

```bash
source ~/claude-gw.env
mkdir -p ~/claude-gw && cd ~/claude-gw

# Who may use the server role: the EC2 service
cat > trust-ec2.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" }] }
EOF

# What the server role may do: borrow the Bedrock role, write backups
cat > policy-host.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user" },
    { "Effect": "Allow", "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${BACKUP_BUCKET}/pgdump/*" } ] }
EOF

# Who may borrow the Bedrock role: only the server role
cat > trust-bedrock-user.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-host" },
    "Action": "sts:AssumeRole" }] }
EOF

# What the Bedrock role may do: call only the team entry points and their models
cat > policy-bedrock-user.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Sid": "InvokeThroughProfiles", "Effect": "Allow",
      "Action": ["bedrock:InvokeModel","bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "${A_SONNET}","${A_OPUS}","${A_HAIKU}","${B_SONNET}","${B_OPUS}","${B_HAIKU}",
        "arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/${SONNET_GLOBAL}",
        "arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/${OPUS_GLOBAL}",
        "arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/${HAIKU_GLOBAL}",
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
        "arn:aws:bedrock:::foundation-model/anthropic.claude-*" ] },
    { "Sid": "CountTokens", "Effect": "Allow", "Action": "bedrock:CountTokens",
      "Resource": ["arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
                   "arn:aws:bedrock:::foundation-model/anthropic.claude-*"] } ] }
EOF

# A block for developer machines (used in step 1.4)
cat > deny-bedrock.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Deny", "Action": "bedrock:*", "Resource": "*" }] }
EOF
```

Then create the roles:

```bash
aws iam create-role --role-name claude-gateway-host --assume-role-policy-document file://trust-ec2.json
aws iam put-role-policy --role-name claude-gateway-host --policy-name host --policy-document file://policy-host.json
aws iam attach-role-policy --role-name claude-gateway-host --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name claude-gateway-host
aws iam add-role-to-instance-profile --instance-profile-name claude-gateway-host --role-name claude-gateway-host
aws iam create-role --role-name claude-gateway-bedrock-user --assume-role-policy-document file://trust-bedrock-user.json
aws iam put-role-policy --role-name claude-gateway-bedrock-user --policy-name bedrock --policy-document file://policy-bedrock-user.json
```

`AmazonSSMManagedInstanceCore` lets you open a terminal on the server from AWS (Session Manager). The server never needs an open SSH port.

**Check.**

```bash
grep -c 'arn:aws:bedrock' policy-bedrock-user.json      # expect 10 or more
aws iam get-role --role-name claude-gateway-bedrock-user --query Role.Arn --output text
```

**If it fails.** "EntityAlreadyExists" means the role already exists. Skip that one command.
- Both kinds of model address are needed, plus `CountTokens`. [verified]
- The `arn:aws:bedrock:::` form is [assumed by ai]. If Bedrock later reports "AccessDenied", Part 10 shows how to find and add the exact address it needs.

#### Step 1.4 — Stop developers from going around the gateway

**What you're doing.** Adding a rule to the developer machines' AWS role that forbids any Bedrock call.

**Why.** The gateway can't stop someone with their own AWS keys from calling Bedrock directly. [verified] Without this block, a developer could skip the limits and the team cost split.

**Where.** Admin workstation.

**Change before running.** If developer machines use more than one role, repeat the command for each role.

```bash
source ~/claude-gw.env && cd ~/claude-gw
aws iam put-role-policy --role-name $DEV_ROLE_NAME --policy-name deny-bedrock --policy-document file://deny-bedrock.json
```

Also remove any other policy that gives developers Bedrock access, including on IAM users.

**Check.** You'll prove it in test T12.

#### Step 1.5 — Create backup storage

**What you're doing.** Creating a private S3 bucket in Mumbai for weekly database backups. Backups are deleted automatically after 8 weeks. You also add a free private route from the server to S3.

**Why.**
- If the server is lost, you can restore the limits and spending totals.
- The private route keeps backup traffic off the paid NAT gateway. [assumed by ai: S3 gateway endpoints are free]

**Where.** Admin workstation.

**Change before running.** `"Days":56` sets how long backups are kept.

```bash
source ~/claude-gw.env
aws s3api create-bucket --bucket $BACKUP_BUCKET --region $AWS_REGION \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --bucket $BACKUP_BUCKET \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-encryption --bucket $BACKUP_BUCKET \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-bucket-lifecycle-configuration --bucket $BACKUP_BUCKET --lifecycle-configuration \
  '{"Rules":[{"ID":"expire-8w","Status":"Enabled","Filter":{"Prefix":"pgdump/"},"Expiration":{"Days":56}}]}'
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.${AWS_REGION}.s3 --route-table-ids $ROUTE_TABLE_ID
```

**Check.** `aws s3api get-bucket-lifecycle-configuration --bucket $BACKUP_BUCKET` shows the 56-day rule.

**If it fails.** If the last command reports that a route for S3 already exists, an S3 endpoint is already in place. That's fine.

#### Step 1.6 — Create the server's firewall (security group)

**What you're doing.** Creating a firewall that lets in only HTTPS (port 443), and only from developer machines and the office network.

**Why.** Everything else on the server must stay unreachable from the network: the gateway's own port, the database and the collector.

**Where.** Admin workstation.

**Change before running.** If laptops also connect from other networks, add another `--cidr` line for each.

```bash
source ~/claude-gw.env
GW_SG_ID=$(aws ec2 create-security-group --group-name claude-gateway \
  --description "Claude apps gateway" --vpc-id $VPC_ID --query GroupId --output text)
echo "export GW_SG_ID=$GW_SG_ID" >> ~/claude-gw.env
aws ec2 authorize-security-group-ingress --group-id $GW_SG_ID --protocol tcp --port 443 --source-group $DEV_SG_ID
aws ec2 authorize-security-group-ingress --group-id $GW_SG_ID --protocol tcp --port 443 --cidr $OFFICE_CIDR
```

**Check.**

```bash
aws ec2 describe-security-groups --group-ids $GW_SG_ID --query 'SecurityGroups[].IpPermissions[].[FromPort,ToPort]' --output text
```

Only `443 443` should appear.

---

### Stage 2 — Create the sign-in system

In this stage you set up **Amazon Cognito**, where developer accounts live. The gateway trusts Cognito to confirm each developer's identity and their team.

#### Step 2.1 — Create the user pool, with phone codes required

**What you're doing.** Creating a "user pool", the list of accounts. You set it so that:
- Only admins can create accounts.
- Every user must set up an authenticator app.

**Why.** With MFA set to required, Cognito's sign-in page makes each user set up the phone app the first time they sign in. [verified]

**Where.** Admin workstation.

**Change before running.** Nothing.

```bash
source ~/claude-gw.env
POOL_ID=$(aws cognito-idp create-user-pool --region $AWS_REGION \
  --pool-name claude-gateway --user-pool-tier ESSENTIALS \
  --username-attributes email --auto-verified-attributes email \
  --admin-create-user-config AllowAdminCreateUserOnly=true \
  --schema Name=email,Required=true,Mutable=true \
  --query UserPool.Id --output text)
echo "export POOL_ID=$POOL_ID" >> ~/claude-gw.env
aws cognito-idp set-user-pool-mfa-config --user-pool-id $POOL_ID \
  --software-token-mfa-configuration Enabled=true --mfa-configuration ON
```

**Check.** `aws cognito-idp get-user-pool-mfa-config --user-pool-id $POOL_ID` shows `"MfaConfiguration": "ON"`.

#### Step 2.2 — Create the sign-in web page address

**What you're doing.** Giving Cognito a web address for its sign-in page.

**Why.** Developers are sent to this page when they sign in.

**Where.** Admin workstation.

**Change before running.** Nothing.

```bash
aws cognito-idp create-user-pool-domain --user-pool-id $POOL_ID --domain claude-gw-${ACCOUNT_ID} --managed-login-version 2
```

**If it fails.** If the CLI doesn't recognize `--managed-login-version` [assumed by ai], run the command again without it.

#### Step 2.3 — Register the gateway with Cognito (app client)

**What you're doing.** Telling Cognito that the gateway may use it, and where to send developers back to after sign-in. Cognito gives you a client ID and a client secret.

**Why.** Without this registration, Cognito won't send developers back to the gateway.

**Where.** Admin workstation.

**Change before running.** `--refresh-token-validity 1` means developers re-enter their password and code about once a day. Use `7` for once a week.

```bash
source ~/claude-gw.env
read CLIENT_ID CLIENT_SECRET < <(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID \
  --client-name claude-gateway --generate-secret \
  --allowed-o-auth-flows code --allowed-o-auth-flows-user-pool-client \
  --allowed-o-auth-scopes openid email profile --supported-identity-providers COGNITO \
  --callback-urls "${GW_URL}/oauth/callback" \
  --refresh-token-validity 1 --access-token-validity 60 --id-token-validity 60 \
  --token-validity-units RefreshToken=days,AccessToken=minutes,IdToken=minutes \
  --query 'UserPoolClient.[ClientId,ClientSecret]' --output text)
{ echo "export CLIENT_ID=$CLIENT_ID"; echo "export CLIENT_SECRET=$CLIENT_SECRET";
  echo "export OIDC_ISSUER=https://cognito-idp.${AWS_REGION}.amazonaws.com/${POOL_ID}"; } >> ~/claude-gw.env
source ~/claude-gw.env
```

**Check.**

```bash
curl -s ${OIDC_ISSUER}/.well-known/openid-configuration | jq '{issuer, token_endpoint}'
```

This should print two addresses. The gateway reads this page when it starts. [verified]

**If it fails.** If Cognito rejects the callback address because it's a plain IP [check V1], switch to a name first (Part 7, change C7), then repeat this step.

#### Step 2.4 — Create the teams and the users

**What you're doing.**
1. Creating three groups: `team-a`, `team-b` and `gateway-admins`.
2. Creating one account per person and adding each person to their group.

**Why.** The gateway uses the group to decide which models a person sees, and whether they're an admin. Each new user receives an email with a temporary password.

**Where.** Admin workstation.

**Change before running.** Replace the example emails with your real list from 2.3. Add or remove `add_user` lines as needed.

```bash
source ~/claude-gw.env
for g in team-a team-b gateway-admins; do aws cognito-idp create-group --user-pool-id $POOL_ID --group-name $g; done

add_user () {  # email, group
  aws cognito-idp admin-create-user --user-pool-id $POOL_ID --username "$1" \
    --user-attributes Name=email,Value="$1" Name=email_verified,Value=true --desired-delivery-mediums EMAIL
  aws cognito-idp admin-add-user-to-group --user-pool-id $POOL_ID --username "$1" --group-name "$2"
}
add_user dev1@example.com team-a
add_user dev2@example.com team-a
add_user dev3@example.com team-a
add_user dev4@example.com team-b
add_user dev5@example.com team-b
add_user dev6@example.com team-b
add_user admin1@example.com gateway-admins
```

`email_verified=true` must be set. The gateway always rejects accounts where it's false. [verified]

**Check.**

```bash
for g in team-a team-b gateway-admins; do echo "$g:"; aws cognito-idp list-users-in-group --user-pool-id $POOL_ID --group-name $g --query 'Users[].Username' --output text; done
```

---

### Stage 3 — Create the server

In this stage you launch the one EC2 machine that runs everything, open a terminal on it, and prepare it.

#### Step 3.1 — Launch the server

**What you're doing.** Starting a small Amazon Linux 2023 machine (t4g.small: 2 vCPU, 2 GB memory, 20 GB disk) at the private address you chose, with the server role and firewall from Stage 1.

**Why.** All five programs run on this one machine. [mentioned by user: one small server, no backup server]

**Where.** Admin workstation.

**Change before running.**
- `--instance-type`: use `t4g.medium` if you expect heavy use (see Part 8).
- `VolumeSize=20`: the disk size in GB.

```bash
source ~/claude-gw.env
AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --query Parameter.Value --output text)
GW_INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t4g.small \
  --subnet-id $SUBNET_ID --private-ip-address $GW_PRIVATE_IP --security-group-ids $GW_SG_ID \
  --iam-instance-profile Name=claude-gateway-host \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1 \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true}' \
  --credit-specification CpuCredits=standard \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=claude-gateway}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "export GW_INSTANCE_ID=$GW_INSTANCE_ID" >> ~/claude-gw.env
aws ec2 wait instance-status-ok --instance-ids $GW_INSTANCE_ID && echo "server ready"
```

Two settings matter later:
- **`HttpPutResponseHopLimit=1`** means only programs running directly on the machine can get its AWS permission. Programs inside ordinary containers can't. This is why the gateway program is set up to run "on the host network" in step 5.8. [verified: hop-limit behavior]
- **`CpuCredits=standard`** avoids surprise CPU charges. The machine slows down if it's overloaded for a long time.

**Check.** The command prints `server ready`. This can take a few minutes.

#### Step 3.2 — Open a terminal on the server and copy your values

**What you're doing.** Connecting to the server, becoming the administrator (root), and copying your values file onto it.

**Why.** Stages 3 to 6 run on the server, and need the same values.

**Where.** Admin workstation first, then the server.

**Change before running.** Nothing.

On your **workstation**, print the values file with the account number filled in:

```bash
source ~/claude-gw.env
grep -v '^export ACCOUNT_ID=\$(' ~/claude-gw.env; echo "export ACCOUNT_ID=$ACCOUNT_ID"
```

Copy everything it printed. Then open a terminal on the server:

```bash
aws ssm start-session --target $GW_INSTANCE_ID
```

On the **server**:
1. Become root: `sudo -i`.
2. Create the file: `vi /root/claude-gw.env`.
3. Paste the text you copied, save, and quit.
4. Protect and load it: `chmod 600 /root/claude-gw.env && source /root/claude-gw.env`.

**Check.** On the server, `echo $GW_URL $POOL_ID $A_SONNET` prints all three values.

> From here to the end of Stage 6, **every command runs on the server as root**. In every new session, first run `sudo -i`, then `source /root/claude-gw.env`.

**If it fails.** If `start-session` fails, check that the server role includes `AmazonSSMManagedInstanceCore` (step 1.3), and wait 5 more minutes.

#### Step 3.3 — Install Docker and the tools

**What you're doing.** Installing Docker (which runs the containers), Docker Compose (which starts all five together), and a few small tools.

**Why.** Every program runs in a container. [mentioned by user: everything in containers]

**Where.** Server, as root.

**Change before running.** Nothing.

```bash
dnf -y install docker iptables-services cronie jq gettext
systemctl enable --now docker cronie
mkdir -p /usr/local/lib/docker/cli-plugins
curl -fsSL -o /usr/local/lib/docker/cli-plugins/docker-compose \
  https://github.com/docker/compose/releases/latest/download/docker-compose-linux-aarch64
chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

**Check.** `docker compose version` prints a version number.

**If it fails.** The package names and the download address are [assumed by ai]. If a package isn't found, search for it with `dnf search <name>`.

#### Step 3.4 — Stop containers from reading the server's AWS permission

**What you're doing.** Adding a firewall rule on the server. It stops ordinary containers from reaching the address that hands out the server's AWS permission (`169.254.169.254`).

**Why.** Only the gateway program should use the server's permission. AWS recommends this block for containers. [verified] The gateway isn't affected by it, because it runs on the host network.

**Where.** Server, as root.

**Change before running.** Nothing.

```bash
iptables -I DOCKER-USER 1 -d 169.254.169.254/32 -j DROP
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables
```

**Check.** `iptables -S DOCKER-USER | grep 169.254` prints the rule. Test T7 proves it works.

#### Step 3.5 — Create the folders

**What you're doing.** Creating the folders that will hold configuration, secrets, certificates, the database and usage data. Each folder belongs to the program that uses it.

**Why.** Containers can't change their own files. Anything they need to save goes into one of these folders.

**Where.** Server, as root.

**Change before running.** Nothing.

```bash
mkdir -p /srv/claude/{config,secrets,certs,pgdata,telemetry,images/gateway,images/admin-console}
chmod 700 /srv/claude/secrets
chown 999:999 /srv/claude/pgdata          # database user inside the postgres container [assumed by ai]
chown 10001:10001 /srv/claude/telemetry   # user that the collector runs as
```

| Folder | Holds |
|---|---|
| `/srv/claude/config` | Configuration files and scripts |
| `/srv/claude/secrets` | Passwords and keys |
| `/srv/claude/certs` | HTTPS certificate files |
| `/srv/claude/pgdata` | The database |
| `/srv/claude/telemetry` | Usage data and daily summaries |
| `/srv/claude/images` | Files used to build the two custom containers |

**Check.** `ls -ld /srv/claude/*` lists six entries. `images` contains `gateway` and `admin-console`.

---

### Stage 4 — Create certificates and passwords

#### Step 4.1 — Create the HTTPS certificate

**What you're doing.** Creating your own small certificate authority (CA), then using it to issue an HTTPS certificate for the gateway's address.

**Why.** Claude Code and browsers only talk to the gateway over HTTPS. [verified] Because the gateway is private, a public certificate isn't possible for its IP address, so you create a private one. Laptops and developer machines will be told to trust your CA in Stage 7.

**Where.** Server, as root.

**Change before running.**
- `DNS:claude-gw.internal` is an optional name, used if you switch to a name later (Part 7, C7).
- `-days 825` is how long the certificate lasts.

```bash
source /root/claude-gw.env && cd /srv/claude/certs
openssl req -x509 -newkey rsa:3072 -nodes -days 1825 -keyout ca.key -out ca.crt -subj "/CN=Claude Gateway Internal CA"
openssl req -newkey rsa:2048 -nodes -keyout gw.key -out gw.csr -subj "/CN=claude-gateway"
printf "subjectAltName = IP:%s, DNS:claude-gw.internal\nextendedKeyUsage = serverAuth\n" "$GW_PRIVATE_IP" > san.ext
openssl x509 -req -in gw.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 825 -out gw.crt -extfile san.ext
chmod 644 gw.crt ca.crt && chmod 640 gw.key && chown root:10001 gw.key
openssl x509 -in gw.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':' | tr 'A-F' 'a-f' | tee fingerprint.txt
```

Then do three things:
1. **Copy `ca.key` to safe offline storage, then delete it from the server** (`rm ca.key`). Anyone with this file can create certificates that your machines trust.
2. **Keep a copy of `ca.crt`.** You'll install it on developer machines and laptops in Stage 7.
3. **Send developers the fingerprint** printed above. When they sign in, Claude Code shows the first 16 characters, and they check that it matches. [verified]

**Check.** `openssl verify -CAfile ca.crt gw.crt` prints `gw.crt: OK`.

#### Step 4.2 — Create the passwords and keys

**What you're doing.** Creating five secret files. The programs read them when they start.

**Why.** Secrets are kept as files with strict permissions. They're never written into configuration files or container images. The gateway reads them with `${file:...}` references. [verified]

**Where.** Server, as root.

**Change before running.** Nothing. The Cognito secret comes from step 2.3.

```bash
source /root/claude-gw.env && cd /srv/claude/secrets
openssl rand -base64 24 | tr -d '/+=\n' > pg_password
openssl rand -base64 32 > jwt_secret
printf '%s' "$CLIENT_SECRET" > oidc_client_secret
openssl rand -hex 32 > admin_write_key
openssl rand -hex 32 > admin_read_key
chown 10001:10001 jwt_secret oidc_client_secret
chown 10001:10002 admin_write_key admin_read_key
chown 10001:999 pg_password
chmod 440 *
```

| File | Used by | Purpose |
|---|---|---|
| `pg_password` | Database and gateway | Database password |
| `jwt_secret` | Gateway | Signs developers' session tokens |
| `oidc_client_secret` | Gateway | Proves the gateway's identity to Cognito |
| `admin_write_key` | Gateway, admin console, admins | Lets you change limits |
| `admin_read_key` | Gateway, admin console | Lets you read spending |

Each file is owned by the program that reads it. That's because the file's owner carries over into the container. [assumed by ai]

**Copy all five files to safe offline storage now.** The database backup doesn't include them, and you can't restore without them.

**Check.** `ls -l /srv/claude/secrets` shows five files, each with `-r--r-----`.

---

### Stage 5 — Install and configure the software

In this stage you:
1. Build two container images.
2. Choose exact versions of the other three.
3. Write the configuration files.
4. Start everything.

#### Step 5.1 — Build the gateway container

**What you're doing.** Downloading Anthropic's `claude` program, checking that it's genuine, and packing it into a container image.

**Why.** The gateway is part of the `claude` program. Running `claude gateway` starts it. [verified] Anthropic doesn't publish a ready-made container image, so you build one.

**Where.** Server, as root.

**Change before running.** Nothing. The version comes from `CLAUDE_VERSION`.

1. Download the **linux-arm64** build of `claude` at version `$CLAUDE_VERSION`, and save it as `/srv/claude/images/gateway/claude`. The download address is in the Claude Code setup documentation, under "Install a specific version". [check V5]
2. Verify the file against the release's signed `manifest.json`, following "Binary integrity and code signing" in the same documentation. **If verification fails, stop.** [verified: the documentation requires this check]
3. Write the build recipe and build the image:

```bash
source /root/claude-gw.env
cat > /srv/claude/images/gateway/Dockerfile <<'EOF'
FROM public.ecr.aws/docker/library/debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin gateway
COPY claude /usr/local/bin/claude
RUN chmod 0755 /usr/local/bin/claude
USER 10001
ENV CLAUDE_CONFIG_DIR=/tmp/.claude \
    CLAUDE_GATEWAY_LOG_FORMAT=json \
    AWS_REGION=ap-south-1
ENTRYPOINT ["/usr/local/bin/claude", "gateway", "--config", "/etc/claude/gateway.yaml"]
EOF
cd /srv/claude/images/gateway && docker build -t claude-gateway:${CLAUDE_VERSION} .
```

The recipe does three things. It starts from a small Debian image, because the program needs the standard Linux C library (glibc). It adds the `claude` program. It runs as an ordinary user (10001), not root. The program needs a folder it can write to, which is `CLAUDE_CONFIG_DIR`. [verified]

**Check.** `docker run --rm --entrypoint /usr/local/bin/claude claude-gateway:${CLAUDE_VERSION} --version` prints your version.

**If it fails.** If there's no arm64 build for your version, pick a version that has one. If none suits, rebuild the server as an x86 `t3.small` with the x86 build. [check V5]

#### Step 5.2 — Build the admin console container

**What you're doing.** Packing a small web app that shows spending per developer and lets admins change limits.

**Why.** This is the web page admins use to manage limits. [mentioned by user: a UI is required] The app starts from an AWS sample, which you adjust.

**Where.** Server, as root.

**Change before running.** The app's entry file name (`app.py`) and dependency file (`requirements.txt`), if the sample uses different names.

1. Copy the Streamlit admin app from [aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway) into `/srv/claude/images/admin-console`.
2. Adjust the app so that it:
   - Talks only to the gateway's admin addresses: `/v1/organizations/spend_limits`, `/v1/organizations/spend_limits/effective` and `/v1/organizations/spend_limits/audit`. [verified]
   - Reads the gateway address from the `GATEWAY_URL` environment setting.
   - Reads its keys from `/run/secrets/admin_write_key` and `/run/secrets/admin_read_key`.
   - Makes **no** AWS calls. Remove the sample's IAM Identity Center and RDS parts. The container can't reach AWS permissions anyway.
3. Write the build recipe and build:

```bash
cat > /srv/claude/images/admin-console/Dockerfile <<'EOF'
FROM public.ecr.aws/docker/library/python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
 && useradd --uid 10002 --no-create-home --shell /usr/sbin/nologin console
COPY . .
USER 10002
ENV STREAMLIT_SERVER_PORT=8501 \
    STREAMLIT_SERVER_ADDRESS=0.0.0.0 \
    STREAMLIT_SERVER_BASE_URL_PATH=admin \
    STREAMLIT_BROWSER_GATHER_USAGE_STATS=false \
    HOME=/tmp
ENTRYPOINT ["streamlit", "run", "app.py"]
EOF
cd /srv/claude/images/admin-console && docker build -t claude-admin-console:1 .
```

**Check.** `docker image ls | grep claude-admin-console` lists the image.

**If it fails, or the app isn't adjusted yet.** The sample's internal layout wasn't reviewed for this guide [assumed by ai], so this step may take some development work. You can carry on without the console:
- In step 5.8, put `#` in front of every line of the `admin-console` service, and remove `admin-console` from Caddy's `depends_on`.
- In step 5.5, remove the `handle /admin* { ... }` block.

Admins can still manage limits with the Claude Desktop app or the `caps.sh` script (Part 6).

#### Step 5.3 — Pick exact versions of the ready-made containers

**What you're doing.** Downloading the database, front door, collector and Python images, and writing down each one's unique fingerprint (digest).

**Why.** Running by digest means the system always uses exactly the same software until you deliberately change it. [mentioned by user: immutable]

**Where.** Server, as root.

**Change before running.** Nothing.

```bash
for i in postgres:16 caddy:2 otel/opentelemetry-collector-contrib:latest python:3.12-slim; do
  docker pull --platform linux/arm64 $i >/dev/null
  echo "$i -> $(docker inspect --format='{{index .RepoDigests 0}}' $i)"
done
```

**Check.** Four lines print, each ending in `@sha256:` followed by a long code. Keep this output. You need it in steps 5.7 and 6.3.

#### Step 5.4 — Write the gateway's configuration

**What you're doing.** Writing a template of the gateway's settings, then filling in your values to produce the real file, `gateway.yaml`.

**Why.** This file decides everything the gateway does:
- Who can sign in.
- Which models each team gets.
- How Bedrock is called.
- How limits behave.
- Where usage data goes.

The gateway reads it once, when it starts. [verified]

**Where.** Server, as root.

**Change before running.** Nothing for two teams named `team-a` and `team-b`. If you renamed the teams, change the names here.

First, the template. Values like `${GW_URL}` are filled in later. Values like `${file:/run/secrets/...}` stay as they are; the gateway reads those itself.

```bash
cat > /srv/claude/config/gateway.yaml.tmpl <<'EOF'
# --- Where the gateway listens. Caddy sits in front of it. ---
listen:
  host: 0.0.0.0                      # the firewall keeps port 8080 private
  port: 8080
  public_url: ${GW_URL}              # the address developers use
  trusted_proxies: [172.30.0.0/24]   # Caddy's internal network

# --- Sign-in through Cognito ---
oidc:
  issuer: ${OIDC_ISSUER}
  client_id: ${CLIENT_ID}
  client_secret: ${file:/run/secrets/oidc_client_secret}
  scopes: [openid, profile, email]   # Cognito doesn't need offline_access [verified]
  groups_claim: cognito:groups       # where Cognito puts the team name [check V2]
  allowed_groups: [team-a, team-b, gateway-admins]

# --- Developer session tokens ---
session:
  jwt_secret: ${file:/run/secrets/jwt_secret}
  ttl_hours: 1                       # renewed silently; also how quickly a disabled user loses access

# --- Database ---
store:
  postgres_url: postgres://gateway@127.0.0.1:5432/gateway
  password: ${file:/run/secrets/pg_password}
  max_connections: 15

# --- How the gateway calls Bedrock ---
upstreams:
  - name: bedrock-mumbai
    provider: bedrock
    region: ap-south-1
    auth: {}                         # uses the server's role
    assume_role:
      role_arn: arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user
      session_name: email            # each developer's calls carry their email

# --- Model names developers see, mapped to each team's entry point ---
# Keeping the model name in the id lets the gateway price it correctly [verified]
models:
  - { id: team-a-claude-sonnet-5-5, upstream_model: { bedrock-mumbai: "${A_SONNET}" } }
  - { id: team-a-claude-opus-5-5,   upstream_model: { bedrock-mumbai: "${A_OPUS}" } }
  - { id: team-a-claude-haiku-5-5,  upstream_model: { bedrock-mumbai: "${A_HAIKU}" } }
  - { id: team-b-claude-sonnet-5-5, upstream_model: { bedrock-mumbai: "${B_SONNET}" } }
  - { id: team-b-claude-opus-5-5,   upstream_model: { bedrock-mumbai: "${B_OPUS}" } }
  - { id: team-b-claude-haiku-5-5,  upstream_model: { bedrock-mumbai: "${B_HAIKU}" } }
auto_include_builtin_models: false

# --- Per-team rules pushed to Claude Code ---
managed:
  policies:
    - match: { groups: [team-a] }
      cli:
        availableModels: [team-a-claude-sonnet-5-5, team-a-claude-opus-5-5, team-a-claude-haiku-5-5]
        model: team-a-claude-sonnet-5-5               # default model
        env:
          ANTHROPIC_DEFAULT_SONNET_MODEL: team-a-claude-sonnet-5-5
          ANTHROPIC_DEFAULT_OPUS_MODEL: team-a-claude-opus-5-5
          ANTHROPIC_DEFAULT_HAIKU_MODEL: team-a-claude-haiku-5-5   # background tasks
          OTEL_METRIC_EXPORT_INTERVAL: "300000"                   # report usage every 5 minutes
          CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1"
    - match: { groups: [team-b] }
      cli:
        availableModels: [team-b-claude-sonnet-5-5, team-b-claude-opus-5-5, team-b-claude-haiku-5-5]
        model: team-b-claude-sonnet-5-5
        env:
          ANTHROPIC_DEFAULT_SONNET_MODEL: team-b-claude-sonnet-5-5
          ANTHROPIC_DEFAULT_OPUS_MODEL: team-b-claude-opus-5-5
          ANTHROPIC_DEFAULT_HAIKU_MODEL: team-b-claude-haiku-5-5
          OTEL_METRIC_EXPORT_INTERVAL: "300000"
          CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1"
    - match: { groups: [gateway-admins] }
      desktop: {}                    # lets admins use the Claude Desktop admin screen [verified]

# --- Admin access and limit messages ---
admin:
  write_keys: [ { id: ops, key: "${file:/run/secrets/admin_write_key}" } ]
  read_keys:  [ { id: reporting, key: "${file:/run/secrets/admin_read_key}" } ]
  admin_groups: [gateway-admins]
  blocked_message: "Spend limit reached. Contact the platform admin for an increase."

# --- If the database is down, block requests rather than allow unmetered spending ---
enforcement:
  fail_closed_on_error: true

# --- Where usage numbers are sent ---
telemetry:
  forward_to:
    - endpoint: http://${GW_PRIVATE_IP}:4318   # must be the private IP, not localhost [verified]
      metrics: true
      logs: false
      traces: false
EOF
```

Now fill in your values. Only the variables listed in the command are replaced. The `${file:...}` lines are left alone.

```bash
source /root/claude-gw.env && cd /srv/claude/config
envsubst '${GW_URL} ${OIDC_ISSUER} ${CLIENT_ID} ${ACCOUNT_ID} ${GW_PRIVATE_IP} ${A_SONNET} ${A_OPUS} ${A_HAIKU} ${B_SONNET} ${B_OPUS} ${B_HAIKU}' \
  < gateway.yaml.tmpl > gateway.yaml
chown root:10001 gateway.yaml && chmod 640 gateway.yaml
```

**Check.**

```bash
grep -c 'arn:aws:bedrock' gateway.yaml           # expect 6
grep -c '${file:/run/secrets' gateway.yaml       # expect 5
grep -E 'public_url|issuer|client_id' gateway.yaml
```

The last command should show your real address, issuer and client ID, with no `${...}` left in them.

**If it fails.** The settings under `models`, `managed` and `telemetry` follow Anthropic's documented patterns, but their exact spelling is [assumed by ai]. If the gateway refuses to start in step 5.9, its error message names the wrong setting. Compare it with the [configuration reference](https://code.claude.com/docs/en/claude-apps-gateway-config).

#### Step 5.5 — Write the front door's configuration (Caddy)

**What you're doing.** Telling Caddy to:
- Serve HTTPS with your certificate.
- Send `/admin` to the admin console, behind a password.
- Send everything else to the gateway.

**Why.** Caddy handles HTTPS so the gateway doesn't have to. It also keeps long AI responses flowing without cutting them off.

**Where.** Server, as root.

**Change before running.** Choose an admin console password. The first command turns it into a scrambled form (a hash), which goes into the file in place of `<bcrypt-hash>`.

```bash
docker run --rm caddy:2 caddy hash-password --plaintext 'choose-a-strong-console-password'
```

Copy the line it prints (it starts with `$2a$`). Then write the file, and replace `<bcrypt-hash>` with that line:

```bash
cat > /srv/claude/config/Caddyfile <<'EOF'
{
  auto_https off
  admin off
}
:443 {
  tls /certs/gw.crt /certs/gw.key
  handle /admin* {
    basic_auth {
      admin <bcrypt-hash>
    }
    reverse_proxy admin-console:8501
  }
  handle {
    reverse_proxy 172.30.0.1:8080 {
      flush_interval -1
      transport http {
        read_timeout 1h
      }
    }
  }
}
EOF
vi /srv/claude/config/Caddyfile    # replace <bcrypt-hash>
```

| Line | Meaning |
|---|---|
| `172.30.0.1:8080` | How Caddy, inside its container, reaches the gateway on the server |
| `flush_interval -1` | Pass each piece of the answer on immediately |
| `read_timeout 1h` | Don't cut off long, quiet answers. The gateway also sends a keep-alive every ~15 seconds [verified] |

Don't add redirects, for example from http to https. Claude Code's sign-in breaks if it's redirected. [verified]

**Check.** `grep -c bcrypt-hash /srv/claude/config/Caddyfile` prints `0`.

#### Step 5.6 — Write the usage collector's configuration

**What you're doing.** Telling the collector to receive usage numbers and save them to a file, starting a new file at 50 MB and keeping 30 days.

**Why.** This is the per-session token record. [mentioned by user: stored on EC2]

**Where.** Server, as root.

**Change before running.** The numbers under `rotation`, if you want to keep data longer or shorter.

```bash
cat > /srv/claude/config/otel.yaml <<'EOF'
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
processors:
  batch: {}
exporters:
  file:
    path: /data/metrics.jsonl
    rotation: { max_megabytes: 50, max_days: 30, max_backups: 10 }
service:
  pipelines:
    metrics: { receivers: [otlp], processors: [batch], exporters: [file] }
EOF
```

The file-saving options are [assumed by ai].

**Check.** `cat /srv/claude/config/otel.yaml` shows the file.

#### Step 5.7 — Record the exact versions to run

**What you're doing.** Writing a small file that lists the gateway version and the three digests from step 5.3.

**Why.** Docker Compose reads this file to know exactly which images to start.

**Where.** Server, as root.

**Change before running.** Replace the three `<digest>` values with the codes from step 5.3. Each is the part after `@sha256:`.

```bash
source /root/claude-gw.env && cd /srv/claude/config
cat > .env.tmpl <<'EOF'
CLAUDE_VERSION=${CLAUDE_VERSION}
GW_PRIVATE_IP=${GW_PRIVATE_IP}
POSTGRES_IMAGE=postgres@sha256:<digest>
CADDY_IMAGE=caddy@sha256:<digest>
OTEL_IMAGE=otel/opentelemetry-collector-contrib@sha256:<digest>
EOF
envsubst '${CLAUDE_VERSION} ${GW_PRIVATE_IP}' < .env.tmpl > .env
vi .env    # replace the three <digest> values
```

**Check.** `grep -c '<digest>' .env` prints `0`, and `cat .env` shows your version and IP.

#### Step 5.8 — Describe the five containers (Docker Compose)

**What you're doing.** Writing one file that describes all five containers: what each runs, which folders and secrets it may use, and its safety settings.

**Why.** Docker Compose uses this file to start, stop and recreate everything with one command. The safety settings make each container unchangeable while it runs. [mentioned by user: immutable]

**Where.** Server, as root.

**Change before running.** Nothing. If you skipped the admin console in step 5.2, put `#` in front of its lines, and remove `admin-console` from Caddy's `depends_on`.

```bash
cat > /srv/claude/config/docker-compose.yml <<'EOF'
name: claude

# Safety settings shared by every container
x-hardening: &hardening
  read_only: true                          # the container can't change its own files
  cap_drop: [ALL]                          # no special Linux powers
  security_opt: ["no-new-privileges:true"] # can't gain powers later
  restart: unless-stopped                  # restart automatically if it crashes
  logging:
    driver: json-file
    options: { max-size: "20m", max-file: "5" }   # log size cap, kept on this server

networks:
  internal:
    ipam:
      config: [ { subnet: 172.30.0.0/24, gateway: 172.30.0.1 } ]

secrets:
  pg_password:        { file: /srv/claude/secrets/pg_password }
  jwt_secret:         { file: /srv/claude/secrets/jwt_secret }
  oidc_client_secret: { file: /srv/claude/secrets/oidc_client_secret }
  admin_write_key:    { file: /srv/claude/secrets/admin_write_key }
  admin_read_key:     { file: /srv/claude/secrets/admin_read_key }

services:
  postgres:                                # the database
    <<: *hardening
    image: ${POSTGRES_IMAGE}
    cap_add: [CHOWN, SETUID, SETGID, FOWNER, DAC_OVERRIDE]   # needed by its start-up script [assumed by ai]
    environment:
      POSTGRES_USER: gateway
      POSTGRES_DB: gateway
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
    secrets: [pg_password]
    volumes: [ "/srv/claude/pgdata:/var/lib/postgresql/data" ]
    tmpfs: [ /tmp, /var/run/postgresql ]
    ports: [ "127.0.0.1:5432:5432" ]       # reachable only from this server
    networks: [internal]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U gateway -d gateway"]
      interval: 10s
      retries: 6

  gateway:                                 # Claude apps gateway
    <<: *hardening
    image: claude-gateway:${CLAUDE_VERSION}
    network_mode: host                     # so it can use the server's AWS permission (step 3.1)
    user: "10001:10001"
    secrets: [pg_password, jwt_secret, oidc_client_secret, admin_write_key, admin_read_key]
    volumes: [ "/srv/claude/config/gateway.yaml:/etc/claude/gateway.yaml:ro" ]
    tmpfs: [ /tmp ]
    depends_on:
      postgres: { condition: service_healthy }

  caddy:                                   # front door (HTTPS)
    <<: *hardening
    image: ${CADDY_IMAGE}
    cap_add: [NET_BIND_SERVICE]            # allowed to use port 443
    volumes:
      - /srv/claude/config/Caddyfile:/etc/caddy/Caddyfile:ro
      - /srv/claude/certs/gw.crt:/certs/gw.crt:ro
      - /srv/claude/certs/gw.key:/certs/gw.key:ro
    tmpfs: [ /tmp, /data, /config ]
    ports: [ "443:443" ]
    networks: [internal]
    depends_on: [gateway, admin-console]

  otel-collector:                          # usage collector
    <<: *hardening
    image: ${OTEL_IMAGE}
    user: "10001:10001"
    command: ["--config=/etc/otel.yaml"]
    volumes:
      - /srv/claude/config/otel.yaml:/etc/otel.yaml:ro
      - /srv/claude/telemetry:/data
    ports: [ "${GW_PRIVATE_IP}:4318:4318" ] # the firewall keeps 4318 private
    networks: [internal]

  admin-console:                           # admin web page
    <<: *hardening
    image: claude-admin-console:1
    user: "10002:10002"
    environment:
      GATEWAY_URL: http://172.30.0.1:8080
    secrets: [admin_write_key, admin_read_key]
    tmpfs: [ /tmp ]
    networks: [internal]
EOF
```

**Check.** `cd /srv/claude/config && docker compose --env-file .env config >/dev/null && echo ok` prints `ok`.

#### Step 5.9 — Start everything, and start it automatically at boot

**What you're doing.** Creating a small system service that starts the five containers when the server boots, then starting it now.

**Why.** If the server restarts, everything comes back without anyone stepping in.

**Where.** Server, as root.

**Change before running.** Nothing.

```bash
cat > /etc/systemd/system/claude-stack.service <<'EOF'
[Unit]
Description=Claude gateway stack
Requires=docker.service
After=docker.service network-online.target
[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/srv/claude/config
ExecStart=/usr/bin/docker compose --env-file .env up -d --remove-orphans
ExecStop=/usr/bin/docker compose --env-file .env down
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now claude-stack
```

**Check.**

```bash
source /root/claude-gw.env && cd /srv/claude/config
docker compose --env-file .env ps                # all running; postgres "healthy"
curl -sk https://127.0.0.1/healthz; echo          # the gateway is alive [verified]
curl -sk https://127.0.0.1/readyz;  echo          # the gateway can reach the database [verified]
curl -sk ${GW_URL}/ | head -c 300; echo           # the welcome page shows the version [verified]
```

**If it fails.**
1. Run `docker logs --tail 50 claude-gateway-1`. The gateway prints a clear reason, such as a wrong setting name, failure to reach Cognito, or failure to reach the database.
2. Look the message up in Part 10.

---

### Stage 6 — Set spending limits and scheduled jobs

#### Step 6.1 — Set the default spending limits

**What you're doing.** Creating a small script, `caps.sh`, then using it to set each developer's default limits: $60 a day, $225 a week and $825 a month.

**Why.** Until a limit exists, spending is unlimited.

How limits work [verified]:
- Each period is checked separately. Going over any one of them blocks the developer.
- A default or team limit applies to each person separately.
- If more than one limit applies, a personal limit wins. Otherwise the strictest team limit applies, and otherwise the default.
- Limits reset at 05:30 IST (00:00 UTC) daily, on Mondays weekly, and on the 1st monthly.

**Where.** Server, as root.

**Change before running.** The amounts. They're written in **US cents**, so `6000` means $60. Part 8 explains how to choose them.

```bash
cat > /srv/claude/config/caps.sh <<'EOF'
#!/usr/bin/env bash
# Set a limit:    caps.sh <daily|weekly|monthly> <cents> [user <cognito-sub> | group <group-name>]
# List limits:    caps.sh list
# Delete a limit: caps.sh delete <spl_id>
set -euo pipefail
source /root/claude-gw.env
KEY=$(cat /srv/claude/secrets/admin_write_key)
API="${GW_URL}/v1/organizations/spend_limits"
case "${1:-}" in
  list)   curl -sSk "$API?limit=100" -H "x-api-key: $KEY" | jq '.data[] | {id, scope, period, amount}'; exit ;;
  delete) curl -sSk -X DELETE "$API/$2" -H "x-api-key: $KEY"; echo; exit ;;
esac
case "${3:-org}" in
  user)  SCOPE="{\"type\":\"user\",\"user_id\":\"$4\"}" ;;
  group) SCOPE="{\"type\":\"rbac_group\",\"rbac_group_id\":\"$4\"}" ;;
  *)     SCOPE='{"type":"organization"}' ;;
esac
curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" \
  -d "{\"scope\":$SCOPE,\"amount\":\"$2\",\"period\":\"$1\"}"; echo
EOF
chmod 700 /srv/claude/config/caps.sh

/srv/claude/config/caps.sh daily   6000     # $60 per developer per day
/srv/claude/config/caps.sh weekly  22500    # $225 per developer per week
/srv/claude/config/caps.sh monthly 82500    # $825 per developer per month
```

The request format is [verified]. The field names that `list` prints are [assumed by ai].

**Check.** `/srv/claude/config/caps.sh list` shows three limits of type `organization`.

#### Step 6.2 — Back up the database every week

**What you're doing.** Creating a script that copies the database to the S3 bucket, and scheduling it for every Sunday.

**Why.** If the server is lost, you lose at most one week of spending totals and limit changes. AWS's own cost and call records aren't affected.

**Where.** Server, as root.

**Change before running.** The schedule: `30 1 * * 0` means Sunday at 01:30 UTC.

```bash
cat > /srv/claude/config/backup.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
source /root/claude-gw.env
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
docker exec claude-postgres-1 pg_dump -U gateway gateway | gzip -9 | \
  aws s3 cp - "s3://${BACKUP_BUCKET}/pgdump/gateway-${STAMP}.sql.gz" --region ap-south-1 --only-show-errors
echo "backup gateway-${STAMP}.sql.gz done"
EOF
chmod 700 /srv/claude/config/backup.sh
echo '30 1 * * 0 root /srv/claude/config/backup.sh >> /var/log/claude-backup.log 2>&1' > /etc/cron.d/claude-backup
chmod 644 /etc/cron.d/claude-backup
```

**Check.** Run one backup now and look for it in S3:

```bash
/srv/claude/config/backup.sh && aws s3 ls s3://${BACKUP_BUCKET}/pgdump/
```

#### Step 6.3 — Summarise usage per session every day

**What you're doing.** Creating a script that reads the raw usage file and writes one line per session (who, which model, what kind of token, how many), and scheduling it daily.

**Why.** The raw file is hard to read. The summary answers "how many tokens did each session use?" [mentioned by user]

**Where.** Server, as root.

**Change before running.** In the schedule line, replace `python:3.12-slim` with its pinned digest from step 5.3, for example `python@sha256:...`.

```bash
cat > /srv/claude/config/session_summary.py <<'EOF'
#!/usr/bin/env python3
"""One CSV row per session/user/model/token type from claude_code.token.usage."""
import csv, glob, json, sys
from collections import defaultdict
SRC, OUT = "/data/metrics*.jsonl", sys.argv[1]

def attrs(kv):
    return {a["key"]: next(iter(a.get("value", {}).values()), None) for a in kv or []}

delta, cumul, first, last = defaultdict(float), {}, {}, {}
for path in sorted(glob.glob(SRC)):
    for line in open(path):
        try:
            doc = json.loads(line)
        except json.JSONDecodeError:
            continue
        for rm in doc.get("resourceMetrics", []):
            res = attrs(rm.get("resource", {}).get("attributes"))
            for sm in rm.get("scopeMetrics", []):
                for m in sm.get("metrics", []):
                    if m.get("name") != "claude_code.token.usage":
                        continue
                    s = m.get("sum", {})
                    cumulative = s.get("aggregationTemporality") == 2
                    for dp in s.get("dataPoints", []):
                        a = {**res, **attrs(dp.get("attributes"))}
                        k = (a.get("session.id"), a.get("user.email") or a.get("user.id"), a.get("model"), a.get("type"))
                        v, t = float(dp.get("asDouble", dp.get("asInt", 0))), int(dp.get("timeUnixNano", 0))
                        first[k], last[k] = min(first.get(k, t), t), max(last.get(k, t), t)
                        if cumulative:
                            if k not in cumul or t >= cumul[k][0]:
                                cumul[k] = (t, v)
                        else:
                            delta[k] += v
totals = dict(delta)
for k, (_, v) in cumul.items():
    totals[k] = totals.get(k, 0) + v
with open(OUT, "w", newline="") as fh:
    w = csv.writer(fh)
    w.writerow(["session_id", "user", "model", "token_type", "tokens", "first_ns", "last_ns"])
    for k in sorted(totals, key=lambda x: tuple(map(str, x))):
        w.writerow([*k, int(totals[k]), first[k], last[k]])
print(f"{len(totals)} rows -> {OUT}")
EOF
cat > /etc/cron.d/claude-session-summary <<'EOF'
15 0 * * * root docker run --rm --read-only --network none --user 10001:10001 -v /srv/claude/telemetry:/data -v /srv/claude/config/session_summary.py:/s.py:ro python:3.12-slim python /s.py /data/session-summary-$(date +\%F).csv
EOF
chmod 644 /etc/cron.d/claude-session-summary
```

- The usage metric name and its fields (session, model, token type, user) are [verified].
- The layout of the collector's file is [assumed by ai]. After developers have used Claude Code for a while, run `head -n1 /srv/claude/telemetry/metrics.jsonl | jq .`. If the field names differ, adjust the script.

**Check.** `ls /etc/cron.d/claude-*` lists two files. The summary itself is tested in test T9.

---

### Stage 7 — Connect the developers

#### Step 7.1 — Set up each developer's EC2

**What you're doing.** On each developer machine:
1. Trust your certificate authority.
2. Tell Claude Code to sign in only through the gateway.
3. Remove any old keys.

**Why.** Without these, Claude Code either can't reach the gateway over HTTPS, or tries to use a different sign-in.

**Where.** Each developer EC2, as root, then as each developer.

**Change before running.** Copy `ca.crt` (from step 4.1) onto the machine. Replace `<GW_URL>` with your gateway address.

As **root**:

```bash
# 1. Trust the certificate authority (Amazon Linux / RHEL)
cp ca.crt /etc/pki/ca-trust/source/anchors/claude-gateway-ca.crt && update-ca-trust
# On Ubuntu/Debian instead: cp ca.crt /usr/local/share/ca-certificates/claude-gateway-ca.crt && update-ca-certificates

# 2. Make Claude Code sign in through the gateway only
install -d /etc/claude-code
cat > /etc/claude-code/managed-settings.json <<'EOF'
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "<GW_URL>",
  "parentSettingsBehavior": "merge"
}
EOF
```

- Claude Code trusts the machine's certificate store. [verified]
- The three settings are [verified]. The file location on Linux is [assumed by ai]; confirm it in the Claude Code managed-settings documentation.

Then, for **each developer**:
1. Install Claude Code at exactly `CLAUDE_VERSION`, the same version as the gateway.
2. Install or update the Claude Code extension in VS Code.
3. Remove any of these from shell profiles and `~/.claude/settings.json`: `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_USE_BEDROCK`, `apiKeyHelper`. If any remain, Claude Code refuses to start. [verified]

**Check.** As a developer, run `claude` and type `/status`. It should mention the gateway.

#### Step 7.2 — Set up each laptop

**What you're doing.** Making the laptop browser trust your certificate authority.

**Why.** During sign-in, the developer opens a page on the gateway in their laptop browser. [verified]

**Where.** Each laptop.

**Change before running.** Nothing.

1. Import `ca.crt` as a trusted root certificate, in the operating system or the browser.
2. Make sure the VPN is connected.
3. If the company uses a web proxy, add the gateway address to the proxy's bypass list.

**Check.** Open `<GW_URL>/` in the browser. The gateway's welcome page loads with no certificate warning.

#### Step 7.3 — First sign-in

**What you're doing.** Each developer signs in once.

**Where.** Developer EC2 and laptop.

1. In VS Code, start Claude Code, or run `claude` in a terminal. Then type `/login`.
2. Claude Code shows a link and a code. Open the link **in the laptop browser**.
3. Check that the fingerprint Claude Code shows matches the one you sent them in step 4.1.
4. Sign in with the email and the temporary password from Cognito's email, then choose a new password.
5. Scan the QR code with the authenticator app, and type the 6-digit code.
6. When Claude Code asks to apply settings from the organization, accept. [verified]

**Check.** Claude Code answers a simple prompt.

**If it fails.** If the VS Code extension doesn't pick up the sign-in, run `/login` once in VS Code's built-in terminal. [check V7] For other errors, see Part 10.1.

#### Step 7.4 — Turn on the team cost label in billing

**What you're doing.** Telling AWS Billing to use the `team` label in cost reports.

**Why.** Labels only appear in Cost Explorer after you switch them on. [verified]

**Where.** AWS Console → Billing and Cost Management → Cost allocation tags.

**Change before running.** Nothing.

1. Wait until each team has made at least one request (step 7.3).
2. Find `team` and `app` under user-defined tags. Select them and choose **Activate**.

Costs appear by team within 24 hours. Costs from before you switched the label on are never labelled. [verified]

**Check.** Test T10.

---

## Part 4 — Check that everything works

Run all of these tests after setup, and again after any upgrade or change. If a test fails, go to the part of Part 10 named in the last column.

| # | What you're checking | How | It passes when | If not, see |
|---|---|---|---|---|
| T1 | Sign-in works end to end [V1] | Step 7.3 | Claude Code is signed in and answers | 10.1 |
| T2 | Only people in a team or admin group can sign in | Create a Cognito user who isn't in any group, then try to sign in as that user | Sign-in is refused | 10.1 |
| T3 | Each team sees only its own models [V2] | As a team-a developer, type `/model team-b-claude-sonnet-5-5` | It's refused (error 400), and `/model` lists only team-a models [verified] | 10.2 |
| T4 | AWS records the developer's name [V4] | AWS Console → CloudTrail → Event history (Mumbai), filtered on event source `bedrock.amazonaws.com` | The user name reads `claude-gateway-bedrock-user/<email>` | 10.2 |
| T5 | Limits block requests | Commands below | The developer gets "spend limit reached" [verified] | 10.3 |
| T6 | Requests are blocked when the database is down | On the server: `docker stop claude-postgres-1`. A developer sends a prompt. Then `docker start claude-postgres-1` | The developer gets "spend limit unavailable" [verified] | 10.3 |
| T7 | Containers can't read the server's AWS permission | Commands below | Prints `blocked (pass)` | 10.5 |
| T8 | Usage data arrives [V6, V11] | After 10 minutes of use, on the server: `tail -n2 /srv/claude/telemetry/metrics.jsonl \| jq .` | You see `claude_code.token.usage` with a `session.id`. Timestamps are about 5 minutes apart | 10.4 |
| T9 | The daily summary works | Run the command from step 6.3 by hand (everything after `root`) | A CSV with one line per session, model and token type | 10.4 |
| T10 | Cost is split by team | 24–48 hours after step 7.4: Cost Explorer → Service: Amazon Bedrock → Group by: Tag → `team` | Separate amounts for `team-a` and `team-b` | 10.6 |
| T11 | Backups can be restored | Commands below | Tables named `spend` are listed | 10.5 |
| T12 | Developers can't call Bedrock directly | Commands below, on a developer EC2 | `AccessDenied` | Step 1.4 |
| T13 | The admin console works | In the laptop browser, open `<GW_URL>/admin` | A password prompt, then the spending page | 10.5 |
| T14 | Containers can't change their own files | On the server: `docker exec claude-gateway-1 touch /usr/local/bin/x` | `Read-only file system` | Step 5.8 |
| T15 | Everything comes back after a restart | On the server: `reboot`, wait, then the checks in step 5.9 | All containers running, `/readyz` OK | 10.5 |

**T5 — test a limit on one user, then remove it.** On the server:

```bash
source /root/claude-gw.env
SUB=$(aws cognito-idp admin-get-user --user-pool-id $POOL_ID --username <test-user-email> \
  --query "UserAttributes[?Name=='sub'].Value" --output text)
/srv/claude/config/caps.sh daily 0 user $SUB     # a $0 limit blocks everything
# ask the developer to send a prompt now: they should be blocked
/srv/claude/config/caps.sh list                   # find the id (spl_...) of this user limit
/srv/claude/config/caps.sh delete <spl_id>
```

**T7 — try to reach the AWS permission service from a container.** On the server:

```bash
docker run --rm --network claude_internal public.ecr.aws/docker/library/busybox \
  wget -q -T 3 -O- http://169.254.169.254/latest/meta-data/ && echo "REACHABLE (fail)" || echo "blocked (pass)"
```

**T11 — restore the latest backup into a throwaway database.** On the server:

```bash
source /root/claude-gw.env
LATEST=$(aws s3 ls s3://${BACKUP_BUCKET}/pgdump/ | sort | tail -n1 | awk '{print $4}')
aws s3 cp s3://${BACKUP_BUCKET}/pgdump/$LATEST /tmp/latest.sql.gz
docker run -d --name pg-scratch -e POSTGRES_PASSWORD=scratch postgres:16 && sleep 8
gunzip -c /tmp/latest.sql.gz | docker exec -i pg-scratch psql -U postgres -q
docker exec pg-scratch psql -U postgres -c '\dt' | grep spend
docker rm -f pg-scratch && rm /tmp/latest.sql.gz
```

This needs an S3 read permission. The server role can only write. Run T11 from your workstation instead, or temporarily add `s3:GetObject` and `s3:ListBucket` for the bucket to the server role. [assumed by ai]

**T12 — try to call Bedrock directly.** On a developer EC2:

```bash
aws bedrock-runtime converse --region ap-south-1 --model-id global.anthropic.claude-sonnet-5-5 \
  --messages '[{"role":"user","content":[{"text":"hi"}]}]'
```

**Record the results** in the table in Part 5.3.

---

## Part 5 — Go live

### 5.1 Ask these people to review

| Area | Who | What they confirm |
|---|---|---|
| Permissions | Security or cloud team | The two roles in step 1.3 allow only what's needed. Developers have the block from step 1.4, and no other route to Bedrock |
| Network | Network team | Only port 443 is open. The VPN reaches the gateway. The server is in the developers' Availability Zone |
| Data location | Compliance | Prompts may be processed outside India [verified]. Logs and backups stay in Mumbai [mentioned by user] |
| Database | Database team | The gateway creates and updates its own tables when it starts [verified]. Backup and restore work (T11). How long data is kept (Part 7, C10) |
| Sign-in | Security | Phone codes required. Only admins create accounts. How often people sign in again. The leaver process (Part 9.7) |
| Secrets | Security | Offline copies exist. A plan to change them (Part 9.5) |
| Cost | Finance or platform owner | The limit amounts (Part 8.1). The team label is active (step 7.4) |
| Admin console | Security | The adjusted app has been reviewed. A single shared password for the console is acceptable |

### 5.2 Go-live checklist

- [ ] All open questions V1–V11 answered (Part 2.6)
- [ ] Tests T1–T15 passed (Part 4)
- [ ] Every review in 5.1 signed off
- [ ] Secrets, `ca.key` and the certificate files stored offline
- [ ] Fingerprint sent to developers
- [ ] Limits set (step 6.1)
- [ ] First backup present in S3
- [ ] Developers given Part 6.1

### 5.3 Test record

| Date | Gateway version | Tester | Tests passed | Notes |
|---|---|---|---|---|
| | | | | |

---

## Part 6 — Everyday use

### 6.1 For developers

| You want to | Do this |
|---|---|
| Start working | Open Claude Code in VS Code. The default model is Sonnet 5.5 |
| Use Opus or Haiku | Type `/model` and pick one from your team's list |
| See how much you've spent | Type `/usage`. You'll also get a warning at 75% and at 95% of a limit [verified] |
| Know when a limit resets | The "limit reached" message shows the date. Daily limits reset at 05:30 IST [verified] |
| Sign in again | When asked (about once a day), type `/login` |

| If you see | It means | Do this |
|---|---|---|
| "Not signed in to the Cloud gateway — run /login" | Your session ended | Type `/login` |
| "Could not resolve gateway host" | You're not on the VPN | Connect to the VPN |
| "spend limit reached" | You've hit a limit | Wait for the reset, or ask an admin |
| "spend limit unavailable" | The gateway's database is down | Tell the admin |
| "Gateway hosts must be on your organization's private network" | The gateway address is wrong | Tell the admin |
| You lost your phone | You can't produce a code | Ask an admin to reset your phone setup |

### 6.2 For admins

Commands marked *server* run on the gateway server as root, after `source /root/claude-gw.env`. Commands marked *workstation* run on your admin workstation, after `source ~/claude-gw.env`.

| Task | Where | How |
|---|---|---|
| See spending per developer | Browser, or *server* | Open `<GW_URL>/admin`. Or: `curl -sSk "$GW_URL/v1/organizations/spend_limits/effective?period[]=daily&sort=spend_desc" -H "x-api-key: $(cat /srv/claude/secrets/admin_read_key)" \| jq .` |
| Change a limit | Browser, or *server* | Admin console, or `caps.sh` (Part 7, C3) |
| See who changed a limit | *server* | `curl -sSk "$GW_URL/v1/organizations/spend_limits/audit" -H "x-api-key: $(cat /srv/claude/secrets/admin_read_key)" \| jq .` [verified] |
| See cost per team | AWS Console | Cost Explorer → Service: Amazon Bedrock → Group by: Tag → `team`. Updated daily, up to 24 hours late [verified] |
| See tokens per session | *server* | `/srv/claude/telemetry/session-summary-YYYY-MM-DD.csv` |
| See who called Bedrock, and when | AWS Console | CloudTrail → Event history. The user name is `claude-gateway-bedrock-user/<email>` |
| Add a developer | *workstation* | `add_user <email> <team>` (define `add_user` from step 2.4 first). Then steps 7.1–7.3 for them |
| Move a developer to another team | *workstation* | `aws cognito-idp admin-remove-user-from-group --user-pool-id $POOL_ID --username <email> --group-name <old>`, then `admin-add-user-to-group ... --group-name <new>`. The developer types `/login` again [assumed by ai] |
| Remove a developer | *workstation* | `aws cognito-idp admin-disable-user --user-pool-id $POOL_ID --username <email>`. They lose access within 1 hour [verified]. Then Part 9.7 |
| Reset a lost phone | AWS Console | Cognito → User pool → the user → reset MFA. They set up a new phone at their next sign-in [assumed by ai] |
| Use the Claude Desktop admin screen | Admin's laptop | Point Claude Desktop's `bootstrapUrl` setting to `<GW_URL>/user/bootstrap`, and sign in as a member of `gateway-admins` [verified] |

### 6.3 Where to find each answer

| Question | Look here |
|---|---|
| What did Bedrock really cost each team? | **Cost Explorer**, grouped by `team` |
| Is a developer blocked, and how close are they to a limit? | **Admin console**, or the `effective` command in 6.2 |
| Who called Bedrock, and when? | **CloudTrail** Event history |
| How many tokens did a session use? | **Session summary CSV** on the server |
| Who changed a limit? | The **audit** command in 6.2 |
| Is the gateway healthy? | `curl -sk https://127.0.0.1/readyz` on the server |

Logs help you find problems, but none of these answers comes from them.

---

## Part 7 — Making changes

### How to apply a change to the gateway's configuration

Most changes in this part edit `gateway.yaml.tmpl` (step 5.4). Every time you edit it:
1. Change the template.
2. Run this block on the server. It keeps a dated copy of the current file, fills in the values again, and restarts the gateway.

```bash
source /root/claude-gw.env && cd /srv/claude/config
cp gateway.yaml gateway.yaml.$(date +%F-%H%M)
envsubst '${GW_URL} ${OIDC_ISSUER} ${CLIENT_ID} ${ACCOUNT_ID} ${GW_PRIVATE_IP} ${A_SONNET} ${A_OPUS} ${A_HAIKU} ${B_SONNET} ${B_OPUS} ${B_HAIKU}' \
  < gateway.yaml.tmpl > gateway.yaml
docker compose --env-file .env restart gateway && sleep 5 && docker logs --tail 20 claude-gateway-1
```

If you add new values to the template (such as `C_SONNET` for a third team), add them to the `envsubst` list too. The gateway only reads its configuration when it starts. [verified]

### C1. Add a team

**Why.** A new team gets its own models, its own line in Cost Explorer and its own rules.

| # | Where | What to do |
|---|---|---|
| 1 | Workstation | Create three entry points, as in step 1.2: `create_profile team-c-sonnet team-c $SONNET_GLOBAL`, and the same for opus and haiku. Save the results as `C_SONNET`, `C_OPUS` and `C_HAIKU` in both values files |
| 2 | Workstation | Add the three new addresses to `policy-bedrock-user.json` (step 1.3), then run the `put-role-policy` command for `claude-gateway-bedrock-user` again |
| 3 | Workstation | `aws cognito-idp create-group --user-pool-id $POOL_ID --group-name team-c`, then add users with `add_user` |
| 4 | Server, `gateway.yaml.tmpl` | Add `team-c` to `allowed_groups`. Add three `models` lines for team-c. Copy one team's `managed` block and change it to team-c |
| 5 | Server | Apply the change (block above), with `${C_SONNET} ${C_OPUS} ${C_HAIKU}` added to the list |
| 6 | Check | Tests T1 and T3 as a team-c developer. After 24 hours, `team-c` appears in Cost Explorer |

### C2. Add, move or remove a developer

See Part 6.2. You don't need to change the configuration.

### C3. Change a spending limit

Run these on the server. Limits take effect on the next request, with no restart. [verified]

| You want to | Command |
|---|---|
| Change everyone's default | `caps.sh daily 8000` (sets $80 a day) |
| Set a default for one team (applies to each member) | `caps.sh daily 4000 group team-b` |
| Set a limit for one developer | `caps.sh monthly 150000 user <sub>`. Find `<sub>` as in test T5 |
| Remove a limit | `caps.sh list`, then `caps.sh delete <spl_id>` |
| Block a developer completely | `caps.sh daily 0 user <sub>`. A `0` limit blocks everything and doesn't reset by itself [verified] |
| Raise a limit for a while | Set a personal limit, and delete it later yourself. There's no automatic end date [assumed by ai] |

### C4. Add a new model version

**Why.** Anthropic releases new model versions over time.

| # | Where | What to do |
|---|---|---|
| 1 | Workstation | Find the new global entry-point name (step 1.1 command). Create one entry point per team (step 1.2 pattern) |
| 2 | Workstation | Add the new team addresses, and the new global address, to `policy-bedrock-user.json`. Apply it again |
| 3 | Server, template | Add `models` lines whose ID includes the model name (for example `team-a-claude-sonnet-5-6`), so the gateway can price them [verified]. Add the IDs to each team's `availableModels` |
| 4 | Server, template (optional) | To make it the default, change `model` and the matching `ANTHROPIC_DEFAULT_..._MODEL` |
| 5 | Server | Apply the change |
| 6 | Later | Remove the old IDs and delete the old entry points |

If the gateway doesn't know the new model's price, add a `pricing.overrides` entry. [verified: the setting exists]

### C5. Take a model away from a team

In that team's block in the template, remove the model's ID from `availableModels`, then apply the change. Requests for that model are then refused. [verified] If it was the default, change `model` and `ANTHROPIC_DEFAULT_..._MODEL` too.

### C6. Change a team's default model

In that team's block in the template, set `model` to another ID from its `availableModels`, then apply the change. Developers can still pick the others. [verified]

### C7. Use a name instead of the IP address

**Why.** You need this if Cognito or Claude Code won't accept a plain IP [check V1]. It's also helpful if the IP might change.

| # | Where | What to do |
|---|---|---|
| 1 | Every laptop and developer EC2 | Add the line `<GW_PRIVATE_IP> claude-gw.internal` to the hosts file. This is free. Alternatively, ask the network team for a private DNS record, which may cost money |
| 2 | Server | The certificate from step 4.1 already includes `claude-gw.internal`. If you chose another name, issue a new certificate |
| 3 | Both values files | Set `GW_URL=https://claude-gw.internal` |
| 4 | Workstation | `aws cognito-idp update-user-pool-client` with the new `--callback-urls https://claude-gw.internal/oauth/callback`. Repeat **every** other option from step 2.3, because options you leave out are reset [assumed by ai] |
| 5 | Server | Apply the change |
| 6 | Developer EC2s | Change `forceLoginGatewayUrl` in `managed-settings.json` (step 7.1). Developers type `/login` again |

The name must point only to private addresses. [verified]

### C8. Keep Haiku processing inside India

Haiku 4.5, unlike Haiku 5.5, has an India-only entry point: `in.anthropic.claude-haiku-4-5-20251001-v1:0`. It keeps requests in Mumbai and Hyderabad. [verified] It costs about 10% more than global. [verified]

To switch:
1. Create the team Haiku entry points from that name.
2. Update the permissions file.
3. In the template, replace the Haiku IDs (for example with `team-a-claude-haiku-4-5`), and update `availableModels` and `ANTHROPIC_DEFAULT_HAIKU_MODEL` to match.

### C9. Change how usage is recorded

| You want to | Change |
|---|---|
| Report more or less often | `OTEL_METRIC_EXPORT_INTERVAL` in each team block, in milliseconds |
| Keep data longer | `rotation` in `otel.yaml`, then `docker compose --env-file .env restart otel-collector` |
| Record every single request | Set `logs: true` under `telemetry`, and add a `logs` pipeline in `otel.yaml`. This creates much more data |
| Copy summaries to S3 | Add an `aws s3 cp` line after the summary job, and allow `s3:PutObject` for that folder in the server role. Small cost |
| Stop recording | Remove the `telemetry` section |

### C10. Admin and safety settings

| You want to | Change |
|---|---|
| Change the "limit reached" message | `admin.blocked_message` in the template |
| Rename the admin group | `admin.admin_groups`, the Cognito group, and `allowed_groups` |
| Change the console password | Make a new hash (step 5.5), put it in the `Caddyfile`, then `docker compose --env-file .env restart caddy` |
| Change the admin keys | Replace the two key files (step 4.2), then restart `gateway` and `admin-console` |
| Allow use while the database is down | `enforcement.fail_closed_on_error: false`. Spending isn't counted while it's down [verified] |
| Keep data for longer or shorter | `admin.spend_retention_months`, `admin.audit_retention_days`, `admin.identity_retention_days` [verified] |

### C11. Make the server bigger

On your workstation:

```bash
source ~/claude-gw.env
aws ec2 stop-instances --instance-ids $GW_INSTANCE_ID && aws ec2 wait instance-stopped --instance-ids $GW_INSTANCE_ID
aws ec2 modify-instance-attribute --instance-id $GW_INSTANCE_ID --instance-type '{"Value":"t4g.medium"}'
aws ec2 start-instances --instance-ids $GW_INSTANCE_ID
```

The address stays the same, and everything starts again by itself.

---

## Part 8 — Tuning

### 8.1 Choose the right spending limits

**Goal.** Stop runaway spending without getting in the way of normal work.

**What to compare against.**
- Anthropic reports about $13 per developer per working day on average, and under $30 for 90% of developers. [verified]
- Past use here was about $300 per 5 days for 1–2 developers. [mentioned by user]

**How.**
1. Start with the defaults: $60 a day, $225 a week and $825 a month.
2. After two weeks, list what each developer spent. Run this on the server:

```bash
source /root/claude-gw.env
KEY=$(cat /srv/claude/secrets/admin_read_key)
for p in daily weekly monthly; do
  curl -sSk "${GW_URL}/v1/organizations/spend_limits/effective?period[]=$p&sort=spend_desc&limit=50" \
    -H "x-api-key: $KEY" | jq -r --arg p $p '.data[] | [$p, .actor.email_address, .spend, .limit] | @tsv'
done
```

   The field names are [assumed by ai]. If the output is empty, drop the `| jq ...` part and look at the raw response.

3. As a rule of thumb, set limits to about:
   - 2× a typical developer's daily spend
   - 1.5× their weekly spend
   - 1.25× their monthly spend

   [assumed by ai]
4. For one or two heavy users, give personal limits instead of raising everyone's.

### 8.2 Make the gateway's cost figures match the bill

**Why.** The gateway estimates cost from list prices, while the real bill can differ.

1. After two weeks, compare each team's total in Cost Explorer with the gateway's monthly spend for that team's members.
2. If the gateway is consistently higher or lower, add this line to the template, then apply the change:

   ```yaml
   pricing: { multiplier: <bill divided by gateway figure> }
   ```

   [verified: the setting exists] Global entry points cost about 10% less than regional ones [verified], so a value near `0.9` is likely. [assumed by ai]
3. For more precise per-model prices, use `pricing.overrides`. [verified]

### 8.3 How often developers sign in

| Setting | Where | Effect |
|---|---|---|
| Refresh-token validity | Cognito app client (step 2.3) | How often developers type their password and phone code. Default: 1 day |
| `session.ttl_hours` | Template | How long a session token lasts before silent renewal. It's also how quickly a disabled user loses access [verified] |

To change the refresh-token validity, run `aws cognito-idp update-user-pool-client` with the new value **and all the other options from step 2.3**. [assumed by ai: options you leave out are reset]

### 8.4 Reduce what Claude Code spends

| Setting | Where | Effect |
|---|---|---|
| Keep Sonnet as the default | `model` in each team block | Opus costs about twice as much as Sonnet per token [verified] |
| Use Haiku for background tasks | `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Background work is cheaper [verified] |
| Take Opus away from a team | `availableModels` | A hard rule |
| Don't turn on 1-hour caching | Leave `ENABLE_PROMPT_CACHING_1H` unset | 1-hour cache writes cost 2× the input price, against 1.25× for 5-minute writes [verified] |
| Keep caching on | Leave `DISABLE_PROMPT_CACHING` unset | Reading from the cache is much cheaper than sending fresh input [verified] |

### 8.5 Database connections

`max_connections` in the template sets how many connections the gateway opens to the database. The gateway's own default is 5; this guide uses 15. [verified] If the logs mention connection timeouts, raise it. Keep it well under the database's own limit of 100. [assumed by ai]

### 8.6 Is the server big enough?

Run this weekly on the server:

```bash
source /root/claude-gw.env
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
free -m; df -h /
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUCreditBalance \
  --dimensions Name=InstanceId,Value=$GW_INSTANCE_ID --statistics Minimum \
  --start-time $(date -u -d '-7 days' +%FT%TZ) --end-time $(date -u +%FT%TZ) --period 3600 \
  --query 'Datapoints[].Minimum' --output text
```

| If you see | Do this |
|---|---|
| Less than 200 MB of free memory, or containers restarting because they ran out of memory | Move to t4g.medium (C11) |
| The CPU credit numbers falling towards 0 | Move to t4g.medium |
| The disk more than 70% full | Lower the log and usage file sizes, or make the disk bigger |

### 8.7 Bedrock says "too many requests"

In CloudWatch, under `AWS/Bedrock`, check the `InvocationThrottles` metric [verified: it exists]. Compare it with the limits you noted in step 1.1, and ask AWS for an increase in Service Quotas.

---

## Part 9 — Looking after the system

### 9.1 Regular tasks

| How often | Task | How |
|---|---|---|
| Daily | Is it healthy? | On the server: `curl -sk https://127.0.0.1/readyz` |
| Weekly | Was a backup made? | `aws s3 ls s3://$BACKUP_BUCKET/pgdump/ \| tail -n2` |
| Weekly | Is the server big enough? | Part 8.6 |
| Weekly | Who spent the most? | Part 8.1 |
| Weekly | Is the container block still in place? | `iptables -S DOCKER-USER \| grep 169.254` |
| Monthly | Cost per team | Cost Explorer, grouped by `team` |
| Monthly | Update the ready-made containers | 9.3 |
| With each Claude Code release | Upgrade the gateway | 9.2 |
| Yearly | Change secrets and certificates | 9.5 |
| Before the certificate expires (825 days) | Issue a new certificate | 9.5 |

### 9.2 Upgrade the gateway

**Why.** New Claude Code versions add features that the gateway needs to pass through. [verified]

On the server:
1. Download and verify the new `claude` build. Build `claude-gateway:<new-version>` as in step 5.1.
2. Back up: `/srv/claude/config/backup.sh`.
3. Set `CLAUDE_VERSION=<new-version>` in both `/srv/claude/config/.env` and `/root/claude-gw.env`.
4. Run `cd /srv/claude/config && docker compose --env-file .env up -d gateway`. The gateway updates its database tables when it starts. [verified]
5. Run tests T1, T3, T5 and T8.
6. Upgrade Claude Code on every developer EC2 to the same version.

### 9.3 Update a ready-made container

1. Download the image and read its new digest (step 5.3).
2. Put the new digest in `.env`.
3. Run `docker compose --env-file .env up -d <service>`, where `<service>` is `postgres`, `caddy` or `otel-collector`.
4. Run the checks from step 5.9.

### 9.4 Undo a change

| What went wrong | Do this |
|---|---|
| A gateway upgrade | Restore the backup taken in 9.2 step 2 (see 9.6 steps 2–3). Set the old `CLAUDE_VERSION`, then run `docker compose --env-file .env up -d gateway`. Restore first, because the upgrade may have changed the database tables [assumed by ai] |
| A container update | Put the old digest back in `.env`, then recreate that container |
| A configuration change | Copy the dated copy (`gateway.yaml.<date>`) back to `gateway.yaml`, then restart the gateway |

### 9.5 Change secrets and certificates

| Item | How |
|---|---|
| Session signing secret | The setting accepts a list: the first secret signs, all of them are accepted. Add the new one first, restart, wait one `ttl_hours`, then remove the old one and restart again [verified]. With files, list two `${file:...}` entries [assumed by ai] |
| Cognito client secret | Create a new app client (step 2.3), update `oidc_client_secret` and `CLIENT_ID`, apply the change, then delete the old client |
| Admin keys | Replace the files, then restart `gateway` and `admin-console` |
| HTTPS certificate | Bring `ca.key` back from offline storage. Issue a new `gw.crt` (step 4.1), then run `docker compose --env-file .env restart caddy`. Send developers the new fingerprint |
| Database password | `docker exec -it claude-postgres-1 psql -U gateway -c "ALTER ROLE gateway PASSWORD '<new>'"`. Update `pg_password`, then restart `gateway` |

### 9.6 Rebuild after losing the server

1. Repeat Stage 3 (steps 3.1–3.5) and Stage 5 (steps 5.1–5.9) on a new server with the **same private IP**. Instead of creating new certificates and secrets in Stage 4, copy back the offline ones: the five secret files, plus `ca.crt`, `gw.crt` and `gw.key`. Use the same `CLAUDE_VERSION`.
2. Before the full start in step 5.9, start only the database: `docker compose --env-file .env up -d postgres`.
3. Restore the newest backup:

```bash
aws s3 cp s3://${BACKUP_BUCKET}/pgdump/<newest>.sql.gz /tmp/
gunzip -c /tmp/<newest>.sql.gz | docker exec -i claude-postgres-1 psql -U gateway gateway
```

4. Run `systemctl start claude-stack`, then tests T1 and T5. Developers may need to type `/login` again.

**What you lose:** spending totals and limit changes since the last weekly backup. Cost Explorer and CloudTrail don't lose anything.

### 9.7 When a developer leaves

1. Disable their Cognito account (Part 6.2).
2. Delete their personal limits (`caps.sh list`, then `caps.sh delete`).
3. Optionally, remove their stored name and email now instead of after 90 days [verified]:

```bash
docker exec claude-postgres-1 psql -U gateway gateway -c "DELETE FROM principal_emails WHERE principal = '<sub>'"
```

4. Remove their access to the developer EC2.

---

## Part 10 — When things go wrong

### 10.0 First, collect information

Run these on the server:

```bash
source /root/claude-gw.env && cd /srv/claude/config
docker compose --env-file .env ps                  # which containers are running
docker logs --tail 100 claude-gateway-1            # gateway messages (includes who did what)
docker logs --tail 50 claude-caddy-1               # HTTPS front door
docker logs --tail 50 claude-postgres-1            # database
docker logs --tail 50 claude-otel-collector-1      # usage collector
curl -sk https://127.0.0.1/healthz; echo; curl -sk https://127.0.0.1/readyz; echo
iptables -S DOCKER-USER | grep 169.254             # container block in place
aws sts get-caller-identity                        # the server role works
aws sts assume-role --role-arn arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user \
  --role-session-name diag --query Credentials.Expiration    # the Bedrock role can be borrowed
timedatectl | grep -i synchronized                 # the clock is correct
```

**To see more detail from the gateway:**
1. Add `CLAUDE_GATEWAY_LOG_LEVEL: debug` under a new `environment:` key in the `gateway` service in `docker-compose.yml`.
2. Run `docker compose --env-file .env up -d gateway`. The output now includes the fields Cognito sends at sign-in. [verified]
3. Remove the setting when you're done.

**On a developer machine:** run `claude --debug-file ./claude-debug.txt`, repeat the problem, and read the file. [verified]

### 10.1 Sign-in problems

| What the developer sees | Why | What to do |
|---|---|---|
| "Gateway hosts must be on your organization's private network" | The address points to a public IP | Use the private IP, or a name that points only to it [verified] |
| "Gateway login would go through proxy …" | A web proxy is set on the developer machine | Add the gateway address to `NO_PROXY` [verified] |
| "Could not resolve gateway host" | Not on the VPN, or a missing hosts-file entry (C7) | Connect to the VPN. Check the hosts file [verified] |
| Browser certificate warning | The laptop doesn't trust your CA | Step 7.2 |
| Cognito says "redirect_mismatch" | The callback address doesn't match the gateway address | It must be exactly `<GW_URL>/oauth/callback` (step 2.3) |
| "Sign-in could not be completed" | The account's email isn't marked verified, the user isn't in a group, or the gateway can't read the group | Set `email_verified=true`, check the user's groups, then see 10.2 for the group setting [verified] |
| "The gateway is limiting sign-in attempts" | Too many tries from one address | Wait 10 minutes [verified] |
| Claude Code exits: "Administrator policy requires a Cloud gateway sign-in" | An old API key setting remains | Remove it (step 7.1) [verified] |
| `/login` shows the normal account choice instead of the gateway | The managed settings file isn't found | Check its location and contents (step 7.1) [verified] |
| "token expired / not yet valid" right after sign-in | The server's clock is wrong | Fix the time sync [verified] |

### 10.2 Model request problems

| What you see | Why | What to do |
|---|---|---|
| A developer has no models, or every request is refused with 400 | The gateway can't read the team from Cognito [check V2] | Turn on debug (10.0) and look at the group field's name. If needed, add a small Cognito "pre token generation" function that copies `cognito:groups` into a field called `groups`, then set `groups_claim: groups` |
| "all upstreams failed" (502) | Bedrock refused the request | The gateway log shows Bedrock's exact reason [verified] |
| Log: "Could not load credentials from any providers" | The gateway can't get the server's AWS permission | Keep `network_mode: host` in step 5.8, and keep the hop limit at 1 in step 3.1 [verified] |
| Log: "AccessDenied" on `sts:AssumeRole` | The Bedrock role's trust setting or the server role is wrong | Recheck step 1.3. Try the `assume-role` command from 10.0 |
| Bedrock "AccessDenied" (403) | A model address is missing from the permissions, or the form in step 1.1 wasn't submitted | In CloudTrail, open the failed event, copy the address it mentions, add it to `policy-bedrock-user.json`, and apply it again [verified] |
| "on-demand throughput isn't supported" | A model is mapped to a bare model name | Map it to the team's entry-point address [verified] |
| "capability_rejected: prompt_too_long" | The conversation is too long | Claude Code shortens it automatically [verified] |
| Answers stop part-way after a quiet period | The front door timed out | Check `read_timeout` and `flush_interval` in step 5.5 |
| "too many requests" from Bedrock | A Bedrock usage limit was reached | Part 8.7 |

### 10.3 Spending limit problems

| What you see | Why | What to do |
|---|---|---|
| Every request says "spend limit unavailable" | The database isn't reachable, so requests are blocked by design | `docker start claude-postgres-1`, then read its log [verified] |
| A developer is blocked sooner than expected | A personal or team limit is lower than the default | `caps.sh list`. Personal limits win, then the strictest team limit, then the default [verified] |
| The gateway's figures are far from the bill | They're estimates from list prices | Part 8.2 |
| A new limit blocks someone at once | Spending already made in the period counts [verified] | This is expected. Wait for the reset or raise the limit |
| A model is costed at $5/$25 per million tokens | The gateway doesn't recognize the model ID | Keep the model name in the ID, or add `pricing.overrides` [verified] |

### 10.4 Usage data problems

| What you see | Why | What to do |
|---|---|---|
| No `metrics.jsonl` file | The collector receives nothing | Check the collector log. Make sure `telemetry` uses the private IP, not localhost [verified]. Make sure `/srv/claude/telemetry` belongs to user 10001 |
| The file has no `claude_code.token.usage` | The developer didn't accept the organization settings, or something on their machine blocks reporting [check V11] | Ask them to restart Claude Code and accept. Check their managed settings |
| Data arrives every minute instead of every 5 | The interval setting isn't applied [check V6] | Make sure it's in every team block. Restart the gateway, then ask developers to restart Claude Code |
| The summary CSV is empty | The file layout differs from what the script expects | `head -n1 /srv/claude/telemetry/metrics.jsonl \| jq .` and adjust the field names in step 6.3 |

### 10.5 Server and container problems

| What you see | Why | What to do |
|---|---|---|
| Gateway stops with a configuration error | A setting name is wrong | The message names it. Fix the template, then apply the change [verified] |
| Gateway stops with a "discovery" error | It can't reach Cognito | Check the NAT route, `OIDC_ISSUER`, and outbound access on port 443 [verified] |
| Gateway stops with "could not connect to Postgres" | The database isn't ready, or the password file is wrong | Read the database log. Check `pg_password` ownership (step 4.2) [verified] |
| The database reports permission errors | Folder ownership or a missing permission | `/srv/claude/pgdata` must belong to user 999. Adjust `cap_add` in step 5.8 |
| A container can't read a secret | The file owner or permissions are wrong | Compare with the table in step 4.2. `docker exec <container> ls -l /run/secrets` |
| Test T7 reaches the AWS permission service | The firewall rule is gone | Repeat step 3.4. Check again after Docker restarts |
| Caddy can't use port 443 | Missing permission | Check `cap_add: [NET_BIND_SERVICE]` in step 5.8 |
| Nothing runs after a reboot | The service isn't enabled | `systemctl enable --now claude-stack` |
| `/admin` shows an error (502) | The console isn't running, or isn't built yet | `docker logs claude-admin-console-1`. Leave it out until step 5.2 is finished |

### 10.6 Cost report problems

| What you see | Why | What to do |
|---|---|---|
| No `team` in Cost Explorer | The label isn't switched on, or less than 24 hours have passed | Step 7.4 [verified] |
| Cost listed under "No tag" | Some calls didn't go through the team entry points | Every `models` line must point to a team entry point. Run test T12 |
| Older costs have no team | Labels never apply to past costs [verified] | This is expected |

### 10.7 What the system does when a part fails

| If this fails | The system | Effect on developers | How you notice | How to recover | Typical time |
|---|---|---|---|---|---|
| Gateway program crashes | Restarts it automatically | A few seconds of errors | `docker compose ps` shows restarts | Automatic. If it keeps crashing, see 10.5 | Seconds |
| The server is lost | Stops completely | **Nobody can use Claude Code** | `/readyz` doesn't answer | Part 9.6 | 1–2 hours [assumed by ai] |
| The server restarts | Starts again by itself | Down while restarting | — | Automatic | Minutes |
| The database is down | Blocks all requests [verified] | Blocked | `/readyz` fails [verified] | `docker start claude-postgres-1` | Minutes |
| The disk is full | The database can't write, so requests are blocked | Blocked | `df -h /` | Free space, or make the disk bigger | Minutes |
| Cognito is down | New sign-ins fail. A gateway restarted during the outage can't start [verified] | New sessions fail. Current ones work until their token renews [assumed by ai] | Sign-in errors | Wait for AWS. **Don't restart the gateway meanwhile** | Depends on AWS |
| Borrowing the Bedrock role fails | Refuses the request. It never falls back to the server's own permission [verified] | Requests fail | STS errors in the gateway log | Check step 1.3 and the NAT route | Minutes |
| Bedrock is busy or failing | Passes the error back. Claude Code retries [verified] | Slow or failed answers | Messages in Claude Code | Part 8.7 | Varies |
| NAT gateway down | Can't reach Cognito, STS or Bedrock | Everything fails | Timeouts in the gateway log | Fix the NAT or the route | Varies |
| Certificate expired | HTTPS fails | Everything fails | Certificate errors | Part 9.5 | Minutes |
| Server CPU worn out | Slows down | Slow answers | CPU credit balance | Part 7, C11 | Minutes |
| Collector down | Usage data is lost for that time. The gateway doesn't store it [verified] | None | No new lines in the usage file | `docker compose --env-file .env restart otel-collector` | Minutes |
| Admin console down | Nothing else is affected | None | `/admin` error | Restart it. Use `caps.sh` meanwhile | Minutes |
| Container block lost | Containers could use the server's AWS permission | None visible, but a security gap | Test T7, weekly check | Repeat step 3.4 | Minutes |
| Admin key leaked | Anyone with it can change limits | Limits may change | Audit shows unexpected changes | Part 9.5, then review the audit | Minutes |

---

## Appendix A — Why it is built this way

You don't need this appendix to set the system up. It records the requirements, the choices made and the reasons for them, so anyone who takes over the system can see why it looks the way it does.

### A.1 Requirements

| # | Requirement | Source |
|---|---|---|
| R1 | AWS account in ap-south-1; Claude on Bedrock through inference profiles | [mentioned by user] |
| R2 | Models: Sonnet, Opus, Haiku | [mentioned by user] |
| R3 | Developers work on EC2 with VS Code and the Claude Code extension | [mentioned by user] |
| R4 | Two teams, three developers each, working at the same time | [mentioned by user] |
| R5 | Cost per team visible in Cost Explorer | [mentioned by user] |
| R6 | Bedrock is called in each user's name | [mentioned by user] |
| R7 | Enforced per-user limits: daily, weekly, monthly, alone or combined | [mentioned by user] |
| R8 | Token usage per session stored on EC2 or S3 | [mentioned by user] |
| R9 | A UI to track and manage limits | [mentioned by user] |
| R10 | Processing outside India is acceptable, provided logs stay in India | [mentioned by user] |
| R11 | No cost for logging; a few cents for backups is acceptable | [mentioned by user] |
| R12 | One small t4g server for everything, with no standby server | [mentioned by user] |
| R13 | One AWS account, no AWS Organizations | [mentioned by user] |
| R14 | Office reaches AWS over a site-to-site VPN; outbound traffic goes through the existing NAT gateway | [mentioned by user] |
| R15 | MFA with an authenticator app | [mentioned by user] |
| R16 | Everything runs in containers and can't be changed while running | [mentioned by user] |

### A.2 Choices and reasons

| Topic | Choice | Reason | Alternatives rejected |
|---|---|---|---|
| Gateway | Claude apps gateway | Anthropic builds and tests it with every Claude Code release, so new features pass through without extra work. It provides limits, per-user AWS sessions, per-team model lists and usage relay [verified] | **LiteLLM.** It has budgets and a web UI [verified], but must be kept compatible with Claude Code by hand [verified: Anthropic's gateway guidance], and its Bedrock entry-point routing wasn't verified. **No gateway.** No per-user limits are possible |
| Models | Sonnet 5.5, Opus 5.5, Haiku 5.5 on global entry points | From Mumbai, these models are offered only through global routing [verified: Bedrock model cards] | Haiku 4.5 India-only entry point (Part 7, C8) |
| Sign-in | Cognito, accounts created by admins | The gateway accepts OIDC only, not SAML [verified]. There's no corporate directory [mentioned by user] | **IAM Identity Center.** It would have to sit behind Cognito using SAML, and a standalone account's Identity Center supports only OIDC customer applications [verified]. That's doubtful without AWS Organizations. **Keycloak or Dex.** More software to run |
| MFA | Required, authenticator app only | R15. Available on every Cognito plan [verified] | SMS, which costs money, and passkeys |
| Team cost | Six labelled entry points | AWS's standard way to show cost by team in Cost Explorer [verified]. Works together with per-user sessions [verified] | Labelling the borrowed role per team, which needs more roles and is less proven |
| Per-user calls | One borrowed role, with the session named after each email | No per-person roles needed. Shows in CloudTrail [verified]. About 1 STS call per developer per hour [verified] | The server's own permission, which shows every call as one identity |
| Limits | Gateway limits in US dollars, blocking when the database is down | R7, enforced on each request [verified] | AWS Budgets, which is a day late and only alerts |
| Admin UI | Web console adapted from an AWS sample, plus the Claude Desktop admin screen | R9. The Desktop screen exists [verified] | Only the command line |
| How it runs | Docker Compose. Gateway on the host network; the others on an internal network blocked from the AWS permission service | R12 and R16. Same cost and speed as installing directly [assumed by ai] | **Direct install.** Simplest, but not containerized (R16). **ECS.** Same cost, but more parts, and AWS says containers on one EC2 aren't isolated from each other's credentials [verified] |
| Why the gateway uses the host network | Keeps the AWS permission service reachable with hop limit 1 | A container on Docker's normal network can't reach it at hop limit 1 [verified]. Raising the limit would expose it to every container. Blocking other containers follows AWS's advice [verified] | Hop limit 2, which Anthropic lists as a fallback with trade-offs [verified] |
| Database | PostgreSQL 16 container on the same server | Required by the gateway [verified]. R12 | RDS, which costs money |
| Usage data | Totals reported every 5 minutes, saved locally, summarised daily | R8 and R11. Totals produce far fewer records than one per request [verified: metrics include session ID] | Bedrock invocation logs, which cost money, store prompts and have no session ID |
| Backups | Weekly copy to S3 in Mumbai through a free private route | Cents a month [mentioned by user: option B] | Snapshots, which cost more, or no backup |
| Network | Existing NAT gateway; no private Bedrock route | A private Bedrock route costs about $7.35 a month against about $0.22 through the NAT at this usage. It only pays off above about 210 GB a month [assumed by ai: us-east-1 prices] | Bedrock VPC endpoint |
| Turned off | Bedrock invocation logs, detailed cost export, CloudWatch Logs, CloudTrail trails, ECR | R11 | — |

### A.3 What the system guarantees, and the small print

| It guarantees | Because | Small print |
|---|---|---|
| No request without a valid sign-in | Every request needs a gateway token from a Cognito sign-in | A disabled user keeps access until their token renews, within 1 hour [verified] |
| Limits are checked on every request | One database lookup per request [verified] | Cost is added after each answer, so one large request can go past the limit. The next request is blocked [assumed by ai] |
| No uncounted spending while the database is down | Blocking mode [verified] | Developers can't work during that time |
| Every Bedrock call is tied to a developer | STS session named after the email [verified] | A small background token-count call uses a shared session [verified] |
| A team only uses its own entry points | Per-team model lists and mapping [verified] | Depends on correct Cognito groups |
| No direct Bedrock access from developer machines | The block in step 1.4 | Any other credential with Bedrock access would get round it. Check IAM |
| Cost per team in Cost Explorer | Entry-point labels [verified] | Up to 24 hours late. Never applied to past costs [verified] |
| Containers can't change their software | Read-only containers with pinned versions | Data folders are writable by design |
| Containers can't use the server's AWS permission | The firewall block [verified: AWS advice] | The gateway can, on purpose. Its permission is limited to borrowing the Bedrock role and writing backups |

### A.4 Software versions

| Software | Version | Notes |
|---|---|---|
| Claude Code and gateway | Pinned `CLAUDE_VERSION`, 2.1.293 or later | Per-user sessions need 2.1.281 or later; Haiku long-prompt pricing needs 2.1.293 or later [verified] |
| Claude Desktop (admins, optional) | 4.23118.0 or later | Admin screen [verified] |
| Server OS | Amazon Linux 2023, arm64 | |
| Docker and Compose | Current releases | [assumed by ai] |
| PostgreSQL | 16, pinned digest | The gateway needs 11 or later [verified] |
| Caddy | 2, pinned digest | |
| OpenTelemetry Collector | contrib, pinned digest | |
| Python | 3.12-slim, pinned digest | Daily summary |
| Cognito | Essentials plan | Free under 10,000 monthly users [verified] |
| Server | t4g.small (2 vCPU, 2 GB), 20 GB disk | |

Always upgrade the gateway and every developer's Claude Code together, at least once a month. [verified: new features need gateway support]

### A.5 Expected spending

- Past use was about $300 per 5 days for 1–2 developers, on Haiku 4.5, Sonnet 5 and Opus 5. [mentioned by user]
- On the 5.5 models, at Anthropic's list prices, the same work would cost an estimated $44–46 a day. [assumed by ai: based on price, tokenizer and model-mix assumptions]
- Anthropic's published average is about $13 per developer per working day. [verified]

### A.6 What is stored, where, and what it costs

| Data | Where | Kept for | Extra cost |
|---|---|---|---|
| Gateway log (includes who did what) | Docker log on the server | 5 × 20 MB | $0 |
| Spending totals, limits, limit changes, names | Database on the server | 13 months, until deleted, 365 days, 90 days [verified] | $0 |
| Usage data and daily summaries | `/srv/claude/telemetry` | 30 days | $0 |
| Conversations | Each developer EC2, `~/.claude/` | Local | $0 |
| Bedrock calls per developer | CloudTrail Event history (Mumbai) | AWS default | $0 [assumed by ai] |
| Bedrock activity per model | CloudWatch | AWS default | $0 [assumed by ai] |
| Cost per team | Cost Explorer | AWS default | $0 [assumed by ai] |
| Database backups | S3, `pgdump/` | 56 days | Cents a month [assumed by ai] |

### A.7 Running cost outside Bedrock

| Item | Cost |
|---|---|
| t4g.small server and 20 GB disk | Standard AWS prices (Mumbai prices not checked) |
| Cognito, about 8 users | $0 [verified] |
| STS | Free [assumed by ai] |
| NAT traffic, about 5 GB a month | About $0.22 a month [assumed by ai: us-east-1 price] |
| S3 backups | Cents a month [assumed by ai] |

### A.8 Risks

| Risk | Effect | How it's handled |
|---|---|---|
| Only one server | If it fails, nobody can work | Accepted [mentioned by user]. Weekly backup and a rebuild procedure (Part 9.6) |
| IP address not accepted (V1) | Sign-in fails | Use a name (Part 7, C7) |
| Estimates differ from the bill | Limits too tight or too loose | Part 8.2 |
| Gateway and Claude Code versions differ | Features break | Upgrade together (Part 9.2) |
| Server CPU worn out | Slow answers | Part 8.6 |
| Emails stored in CloudTrail, the database and backups | Personal data | Private bucket, protected files, default retention |
| Prompts processed outside India | Data location | Accepted [mentioned by user]. C8 covers Haiku |
| Gateway can use the server's AWS permission | If the gateway were compromised | The permission only allows borrowing the Bedrock role and writing backups |

### A.9 Important details that are easy to get wrong

1. Don't move the gateway off the host network, and don't raise the hop limit. It would lose, or wrongly share, the server's AWS permission. [verified]
2. The usage destination must be the private IP, never `localhost`. [verified]
3. Don't add redirects in Caddy. [verified]
4. Every Cognito user needs `email_verified=true`. [verified]
5. Team limits apply to each person, not to the team as a whole. [verified]
6. Limits reset at 05:30 IST. [verified]
7. A new limit counts spending already made in the period. [verified]
8. The gateway changes its own database tables on upgrade, so back up first. [verified]
9. Restart the gateway after any configuration change. [verified]
10. Keep the developers' and the gateway's Claude Code versions identical.

---

## Appendix B — Every setting in one table

Settings are kept in different places, and each kind changes in a different way:

| Kind | Where | How you change it |
|---|---|---|
| Your values | `~/claude-gw.env` and `/root/claude-gw.env` | Edit, then `source` the file again |
| Configuration | `/srv/claude/config/` on the server | Edit the template, then apply the change (Part 7) |
| Secrets | `/srv/claude/secrets/`, with an offline copy | Replace the file, then restart |
| Limits | The database | `caps.sh`, the admin console or Claude Desktop. No restart |
| AWS resources | The AWS account | AWS CLI or Console |

Secrets never go into configuration files or images. Limits are never written into files.

| Setting | Where | Default | What it controls | After changing |
|---|---|---|---|---|
| Gateway address | Template `listen.public_url`, values `GW_URL` | `https://<private-ip>` | The address developers and Cognito use | Restart gateway, and update Cognito (C7) |
| Trusted proxy | Template `listen.trusted_proxies` | `172.30.0.0/24` | Lets the gateway see real client addresses behind Caddy | Restart gateway |
| Sign-in provider | Template `oidc.issuer`, `client_id` | Your Cognito pool | Who can sign in | Restart gateway |
| Allowed groups | Template `oidc.allowed_groups` | team-a, team-b, gateway-admins | Who may sign in | Restart gateway |
| Group field | Template `oidc.groups_claim` | `cognito:groups` | How teams are recognized | Restart gateway |
| Session length | Template `session.ttl_hours` | 1 | Renewal and leaver delay [verified] | Restart gateway |
| Re-sign-in frequency | Cognito app client | 1 day | Password and code prompts | Nothing to restart |
| Database connections | Template `store.max_connections` | 15 | Capacity [verified] | Restart gateway |
| Bedrock Region | Template `upstreams.region` | ap-south-1 | Where Bedrock is called | Restart gateway |
| Per-user role | Template `upstreams.assume_role` | claude-gateway-bedrock-user, by email | Developer identity in AWS [verified] | Restart gateway |
| Model list | Template `models` | Six team model IDs | Routing and pricing [verified] | Restart gateway |
| Team's models | Template `managed...availableModels` | The team's three IDs | What a team may use [verified] | Restart gateway |
| Default model | Template `managed...model` | The team's Sonnet ID | Starting model | Restart gateway |
| Background model | Template `ANTHROPIC_DEFAULT_HAIKU_MODEL` | The team's Haiku ID | Small tasks [verified] | Restart gateway |
| Usage reporting interval | Template `OTEL_METRIC_EXPORT_INTERVAL` | 300000 ms | How much usage data is produced | Restart gateway, then developers restart Claude Code |
| Optional traffic | Template `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 1 | Turns off optional client traffic [verified] | Restart gateway |
| Admin keys | Template `admin.*_keys`, secret files | Generated | Admin access [verified] | Restart gateway |
| Admin group | Template `admin.admin_groups` | gateway-admins | Admin access through sign-in [verified] | Restart gateway |
| Limit message | Template `admin.blocked_message` | Text | Shown when blocked [verified] | Restart gateway |
| Data retention | Template `admin.*_retention_*` | 13 months, 365 days, 90 days | Database contents [verified] | Restart gateway |
| Database-down behavior | Template `enforcement.fail_closed_on_error` | true | Block rather than allow [verified] | Restart gateway |
| Price correction | Template `pricing` | Not set | Accuracy of the estimates [verified] | Restart gateway |
| Usage destination | Template `telemetry.forward_to` | Collector, totals only | Where usage goes | Restart gateway |
| Spending limits | Database | $60 / $225 / $825 per person | Blocking [verified] | Nothing |
| Container versions | `.env` | Pinned digests | Exact software | Recreate that container |
| Log size | `docker-compose.yml` `logging` | 20 MB × 5 | Disk use | Recreate the container |
| Usage file retention | `otel.yaml` `rotation` | 50 MB, 30 days, 10 files | Disk use | Restart the collector |
| Console password | `Caddyfile` | Your hash | `/admin` access | Restart caddy |
| Proxy timeouts | `Caddyfile` | 1 hour | Long answers | Restart caddy |
| Backup schedule | `/etc/cron.d/claude-backup` | Sundays 01:30 UTC | At most one week of data lost | Nothing |
| Backup retention | S3 lifecycle rule | 56 days | How far back you can restore | Nothing |
| Summary schedule | `/etc/cron.d/claude-session-summary` | Daily 00:15 UTC | When the report is ready | Nothing |
| Server size | EC2 | t4g.small | Capacity | Stop and start (C11) |

---

## Appendix C — Reference

### C.1 Files on the server

| Path | What it is | Created in |
|---|---|---|
| `/root/claude-gw.env` | Your values | Step 3.2 |
| `/srv/claude/config/gateway.yaml.tmpl` and `gateway.yaml` | Gateway configuration | Step 5.4 |
| `/srv/claude/config/Caddyfile` | Front door configuration | Step 5.5 |
| `/srv/claude/config/otel.yaml` | Collector configuration | Step 5.6 |
| `/srv/claude/config/.env.tmpl` and `.env` | Container versions | Step 5.7 |
| `/srv/claude/config/docker-compose.yml` | Container descriptions | Step 5.8 |
| `/etc/systemd/system/claude-stack.service` | Start at boot | Step 5.9 |
| `/srv/claude/config/caps.sh` | Limits script | Step 6.1 |
| `/srv/claude/config/backup.sh` | Backup script | Step 6.2 |
| `/srv/claude/config/session_summary.py` | Summary script | Step 6.3 |
| `/etc/cron.d/claude-backup`, `/etc/cron.d/claude-session-summary` | Schedules | Steps 6.2 and 6.3 |
| `/srv/claude/images/gateway/` | Gateway build files | Step 5.1 |
| `/srv/claude/images/admin-console/` | Console build files | Step 5.2 |
| `/srv/claude/secrets/` | Secrets | Step 4.2 |
| `/srv/claude/certs/` | Certificates | Step 4.1 |
| `/srv/claude/pgdata/` | Database | Step 3.5 |
| `/srv/claude/telemetry/` | Usage data and summaries | Step 3.5 |

### C.2 Files on your workstation

| Path | What it is | Created in |
|---|---|---|
| `~/claude-gw.env` | Your values | Step 2.4 |
| `~/claude-gw/*.json` | Permission files | Step 1.3 |

### C.3 Files on each developer EC2

| Path | What it is | Created in |
|---|---|---|
| `/etc/claude-code/managed-settings.json` | Forces gateway sign-in | Step 7.1 |
| `/etc/pki/ca-trust/source/anchors/claude-gateway-ca.crt` | Your CA | Step 7.1 |

### C.4 Ports on the server

| Port | Program | Reachable from |
|---|---|---|
| 443 | Caddy | Developer EC2s and the office network |
| 8080 | Gateway | The server and Caddy only (the firewall blocks it) |
| 5432 | Database | The server only |
| 4318 | Collector | The server only (the firewall blocks it) |
| 8501 | Admin console | Caddy only |

### C.5 Gateway web addresses

| Address | Use |
|---|---|
| `/healthz` | Is the program alive? [verified] |
| `/readyz` | Is it ready, including the database? [verified] |
| `/` | Welcome page with version [verified] |
| `/v1/organizations/spend_limits` | List, create or replace limits [verified] |
| `/v1/organizations/spend_limits/{id}` | Read or delete one limit [verified] |
| `/v1/organizations/spend_limits/effective` | Spending against limits, per developer [verified] |
| `/v1/organizations/spend_limits/audit` | History of limit changes [verified] |
| `/user/bootstrap` | Claude Desktop setup [verified] |

### C.6 AWS resources created

| Resource | Name |
|---|---|
| Inference profiles | team-a-sonnet, team-a-opus, team-a-haiku, team-b-sonnet, team-b-opus, team-b-haiku |
| IAM roles | claude-gateway-host (server), claude-gateway-bedrock-user |
| IAM policy on developer roles | deny-bedrock |
| Security group | claude-gateway |
| Cognito | Pool `claude-gateway`, domain `claude-gw-<account>`, client `claude-gateway`, groups team-a, team-b, gateway-admins |
| EC2 | Server tagged `Name=claude-gateway` |
| S3 | `claude-gw-backup-<account>`, folder `pgdump/` |
| VPC endpoint | S3 gateway endpoint |

### C.7 Items not yet confirmed

| Item | Where it matters |
|---|---|
| V1–V11 | Part 2.6 |
| The `copyFrom=` form in the profile command | Step 1.2 |
| The `arn:aws:bedrock:::` form in the permissions | Step 1.3 |
| The container firewall block covers Compose's networks | Step 3.4, test T7 |
| Secret file owners carry into containers | Step 4.2, test T14 |
| The database container's permissions with a read-only filesystem | Step 5.8 |
| Gateway setting names for `models`, `managed`, `telemetry` | Step 5.4 |
| `envsubst` leaves `${file:...}` unchanged | Step 5.4 (its check confirms it) |
| The collector file layout | Step 6.3 |
| The admin console adjustments | Step 5.2 |
| The managed-settings location on Linux | Step 7.1 |
| Field names in the spending report | Part 8.1 |
| Mumbai prices for EC2, NAT, S3 and Bedrock | Appendix A, Part 8.2 |

### C.8 Sources

- Claude apps gateway: [overview](https://code.claude.com/docs/en/claude-apps-gateway), [configuration](https://code.claude.com/docs/en/claude-apps-gateway-config), [spend limits](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits), [deployment](https://code.claude.com/docs/en/claude-apps-gateway-deploy), [deploy on AWS](https://code.claude.com/docs/en/claude-apps-gateway-on-aws), [gateways](https://code.claude.com/docs/en/gateways)
- Claude Code: [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock), [monitoring](https://code.claude.com/docs/en/monitoring-usage), [network configuration](https://code.claude.com/docs/en/network-config), [costs](https://code.claude.com/docs/en/costs)
- Amazon Bedrock: [model cards](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards.html), [inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html), [application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html), [IAM principal attribution](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-iam-principal-tracking.html), [prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html), [CloudWatch metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-cw.html), [cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)
- Anthropic: [pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Amazon Cognito: [MFA](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html), [feature plans](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html), [token endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html), [ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html), [pricing](https://aws.amazon.com/cognito/pricing/)
- IAM Identity Center: [account instances](https://docs.aws.amazon.com/singlesignon/latest/userguide/account-instances-identity-center.html)
- Amazon ECS: [task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html), [role recommendations](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html)
- AWS Billing: [IAM principal cost allocation](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/iam-principal-cost-allocation.html)
- AWS PrivateLink: [pricing](https://aws.amazon.com/privatelink/pricing/)
- AWS samples: [usage governance with Claude apps gateway](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway), [Claude apps gateway on AWS](https://github.com/aws-samples/sample-claude-apps-gateway-on-aws)

---

## Appendix D — Practise in a sandbox first

**Why.** A full practice run answers the open questions (V1–V11) safely, before real developers depend on the system.

**Where.** Preferably a separate AWS account. If you use the same account, add `-sbx` to every name.

**What to change.**
- Copy the values file. Give it a different `GW_PRIVATE_IP`, and add `-sbx` to `BACKUP_BUCKET`.
- Add `-sbx` to every name you create:
  - The entry points, for example `team-a-sonnet-sbx`.
  - Both roles: `claude-gateway-host-sbx` and `claude-gateway-bedrock-user-sbx`. Also update these names inside the permission files.
  - The security group, the Cognito pool and the server's name tag.
- Use one team and one or two test users.
- Set a low limit, such as `caps.sh daily 500` ($5).

**Steps.**
1. Follow Stages 1–7 with these names.
2. Run Part 4, and write the answers to V1–V11 into Part 2.6.
3. Wherever a step needed changing, correct this guide.
4. Delete everything: the server, the Cognito pool, the entry points, the roles, the security group and the bucket.

**A quick check of the gateway configuration alone.** On any machine with Docker, start the gateway image once with your filled-in `gateway.yaml`. It stops immediately if a setting name is wrong. [verified] Errors about reaching the database or Cognito are expected here, so only setting-name errors matter.

```bash
docker run --rm -v /srv/claude/config/gateway.yaml:/etc/claude/gateway.yaml:ro claude-gateway:${CLAUDE_VERSION} 2>&1 | head -20
```
