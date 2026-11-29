# Set up Claude Code on Amazon Bedrock with per-developer spending limits

This guide sets up one gateway server in AWS (region ap-south-1, Mumbai). It lets two teams of developers use Claude Code through Amazon Bedrock, with:

- A spending limit for each developer: daily, weekly and monthly.
- Every Bedrock call recorded in AWS under the developer who made it.
- Cost per team in AWS Cost Explorer.
- Token usage per session saved on the server.

**How to use this guide**

- Sections 1 to 4 are the setup. Run them **in order, top to bottom**. Every step tells you where to run it, what to type, what you should see, and what to do if you see something else. You never need to search elsewhere in the document to finish a step.
- Sections 5 to 8 are for later: everyday tasks, problems, tuning and settings.
- Section 9 explains why the system is built this way. You don't need it to set up the system. Each step links to the part of section 9 that explains it, for readers who want the reasoning.

Labels in square brackets show how sure a statement is:

| Label | Meaning |
|---|---|
| [verified] | Checked against official documentation (sources in [9.14](#914-sources)) |
| [assumed by ai] | A reasoned assumption that wasn't checked against documentation |
| [speculation by ai] | An estimate with no source |
| [mentioned by user] | A requirement or fact given by the system owner |

## Contents

1. [What you will have at the end](#1-what-you-will-have-at-the-end)
2. [Before you start](#2-before-you-start)
3. [Setup, step by step](#3-setup-step-by-step)
4. [Test everything](#4-test-everything)
5. [Everyday tasks](#5-everyday-tasks)
6. [When something goes wrong](#6-when-something-goes-wrong)
7. [Tuning](#7-tuning)
8. [Settings](#8-settings)
9. [Why it is built this way](#9-why-it-is-built-this-way)

---

## 1. What you will have at the end

```text
 Office laptop (browser, over VPN)          Developer EC2 (VS Code + Claude Code)
              |  sign-in page                          |  every Claude request
              v                                        v
 +---------------------------------------------------------------------------+
 | Gateway EC2 (one small server, private IP, ports 443 and 9443 only)       |
 |                                                                            |
 |   caddy (HTTPS) --> gateway (claude gateway) --> postgres (limits, totals) |
 |   admin-console (/admin)      |            \--> otel-collector (usage)     |
 +-------------------------------|--------------------------------------------+
                                 | borrows an AWS role per developer (STS)
                                 v
               Amazon Bedrock, through per-team inference profiles
                                 |
          CloudTrail (who called)   Cost Explorer (cost per team)
```

What each part does:

| Part | What it does |
|---|---|
| **Claude apps gateway** | Anthropic's gateway, built into the `claude` program and started with `claude gateway`. It signs developers in, checks their spending limits, and sends their requests to Bedrock [verified] |
| **Amazon Cognito** | Holds the developer accounts: username, password, an authenticator-app code, and a work email used only for password resets. It also holds team membership, as groups |
| **PostgreSQL** | Stores the spending limits and each developer's running totals |
| **Caddy** | Serves HTTPS on port 443 for the gateway, and on port 9443 for the admin console (behind Cognito sign-in) |
| **OpenTelemetry collector** | Receives token-usage numbers from Claude Code and saves them to a file |
| **Admin console** | A web page at `/admin` for viewing spending and changing limits |
| **Team inference profiles** | One Bedrock entry point per team and model, tagged with the team name. This tag is what gives cost per team |

**Who needs AWS permissions.** Developers don't. A developer only signs in to the gateway with their Cognito username, password and authenticator code. They have no IAM user and no access keys, and Claude Code on their machine never calls AWS.

The gateway server has an IAM role attached, its *instance role*. With that role, the gateway borrows a second role for each developer, `claude-gateway-bedrock-user`, and names the session after that developer. Bedrock is called with the borrowed credentials, so AWS records each call under the developer's name [verified]. The gateway signs each Bedrock call itself, and developers hold only a gateway token [verified: Claude apps gateway, "Connect developers" and "What's enforced on developers"].

The full reasoning is in [9.3](#93-calling-bedrock-in-each-developers-name).

---

## 2. Before you start

### 2.1 Checklist

Tick each line before you go to section 3.

| # | You need | How to check |
|---|---|---|
| 1 | An AWS user or role with administrator rights in the account | Step 1 checks it |
| 2 | A private subnet in ap-south-1 whose route table sends `0.0.0.0/0` to a NAT gateway | VPC console → Subnets → your subnet → **Route table** tab. A route `0.0.0.0/0` with target `nat-...` is present |
| 3 | Office laptops that reach the VPC over the site-to-site VPN | From a laptop, `ping` the private IP of any EC2 in that VPC |
| 4 | The developer EC2s already running (Amazon Linux 2023, RHEL or Ubuntu) | EC2 console → Instances |
| 5 | An authenticator app on each developer's phone (Google Authenticator, Microsoft Authenticator or similar) | Ask each developer |
| 6 | The developer list: a username, a team and a work email for each person, plus the admins. The email is used only for password-reset codes | Write it down. Use lowercase letters, digits, `.`, `-` or `_`, such as `dev1` or `asha.k`. Cognito accepts more (letters, numbers and punctuation, 1–128 characters, no spaces) [verified: Cognito API, AdminCreateUser `Username`]; this guide keeps to a simple subset |

### 2.2 Three decisions

Make these three choices now. None of them is a setting you type into a variable. Steps 2, 5, 12 and 13 show an **Option A** and an **Option B** where the choice matters, and step 21 says how to apply decision 3.

**Decision 1: new or existing gateway EC2.**

| Choice | Pick it when |
|---|---|
| **Option A: new** | You want this guide to launch the gateway server for you |
| **Option B: existing** | You already have an EC2 instance reserved for this gateway, with nothing else running on it [mentioned by user: a dedicated instance]. It must run Amazon Linux 2023, have at least 2 GB of memory and 10 GB of free disk, and sit in the subnet from checklist line 2 |

**Decision 2: processor type (only for a new server).**

| Choice | Instance type | Pick it when |
|---|---|---|
| `arm64` (Graviton) | `t4g.small` | Default. $0.0112 an hour in Mumbai, half the price of `t3.small` [verified: AWS price list, ap-south-1, Linux on-demand] |
| `x86_64` (Intel or AMD) | `t3.small` | Your organization standardizes on x86, or you want the same type as other servers |

For an existing server you don't choose: the server steps detect its processor type. Both types run the same commands. Step 12, Option A, has one line for each type. The comparison is in [9.6](#96-choosing-the-gateway-server).

**Decision 3: how a developer appears in AWS CloudTrail.**

| Choice | CloudTrail shows | Status |
|---|---|---|
| `uuid` (default) | `claude-gateway-bedrock-user/3f2a9c1e-...`, the developer's Cognito ID | Works [verified]. You look up the username from the ID with one command (section 5.2) |
| `username` | `claude-gateway-bedrock-user/dev1` | Not yet confirmed. Test T4 checks it, and step 21 names the two lines to change, and how to switch back if it fails [speculation by ai] |

You can change this decision later (section 5.9). The reasoning is in [9.3](#93-calling-bedrock-in-each-developers-name).

### 2.3 Time needed

About half a day for sections 3 and 4, plus a 24–48 hour wait before team costs show in Cost Explorer [assumed by ai]. Step 20, the admin console, may take longer, because it needs app changes. You can skip it at first.

---

## 3. Setup, step by step

Work through the steps in order. Each step ends with a link to the next one, so you can stop after any step and continue later.

**How the steps are built**

- Every step is a few small commands. Each command does one thing and is followed by a check. If a check doesn't match, fix it there before you go on.
- A step has **Run on** (where to type), the numbered commands, **You should see** (the check), **If it fails** (fixes) and **Next**.
- Where the work depends on your situation, the step shows **Option A** and **Option B**. Do the one that fits. This covers a new or an existing gateway server, and things you may already have, such as a profile, a role or an S3 endpoint. There is no mode setting. Each option writes the few values it produces into `~/claude-gw.env`, and later steps read them from there.
- A command that can't be repeated safely is marked, and a check before it tells you whether you need it.
- *Workstation* means AWS CloudShell in ap-south-1, or your own terminal with AWS CLI v2. *Gateway server* means a root terminal on the gateway EC2. *Developer EC2* and *Laptop* mean what they say.

**At the start of every new terminal.** The command blocks below don't repeat these lines.

| Where | Run first |
|---|---|
| Workstation (from step 2) | `source ~/claude-gw.env` |
| Gateway server (from step 13) | `sudo -i`, then `source /root/claude-gw.env` |

**To fix a wrong value** in the values file, append a corrected line, such as `echo 'export VPC_ID=vpc-0abc' >> ~/claude-gw.env`, then `source` the file again. The last line for a name wins. Use `vi` only when you want to tidy the file.

**Where you are going**

| Part | Steps | Run on | When it's done |
|---|---|---|---|
| [A. Workstation and AWS account](#part-a--workstation-and-aws-account) | 1–8 | Workstation | The values file, the six team profiles, the IAM roles, the backup bucket and the firewall exist |
| [B. Sign-in](#part-b--sign-in-amazon-cognito) | 9–11 | Workstation | The Cognito pool, the app client, the groups and the accounts exist |
| [C. The gateway server](#part-c--the-gateway-server) | 12–17 | Workstation, then gateway server | A prepared server with Docker, the HTTPS certificate and the secrets |
| [D. The software](#part-d--the-software) | 18–25 | Gateway server | The five containers run, and start at every boot |
| [E. Limits and scheduled jobs](#part-e--limits-and-scheduled-jobs) | 26–28 | Gateway server | Default limits are set, and the backup and the daily summary are scheduled |
| [F. Developers](#part-f--developers) | 29–32 | Developer EC2, laptop, Billing console | Developers are signed in, and team cost tags are on |

### Part A — Workstation and AWS account

#### Step 1 — Prepare your workstation

**Purpose.** Confirm you have the tools and the AWS access that the later steps use.

**Run on.** Workstation. The simplest choice is **AWS CloudShell**: sign in to the AWS Console, switch the region (top right) to **Asia Pacific (Mumbai) ap-south-1**, and click the terminal icon in the top bar. CloudShell comes with AWS CLI v2 and `jq` [verified: CloudShell pre-installed software]. AWS doesn't list `openssl`, so the check below confirms it.

```bash
aws --version
jq --version
openssl version
aws sts get-caller-identity
```

**You should see.** Four results, similar to:

```text
aws-cli/2.<x>.<y> Python/3.<x> Linux/<...>
jq-1.<x>
OpenSSL 3.<x>.<y> <date>
{
    "UserId": "<...>",
    "Account": "<12-digit account number>",
    "Arn": "arn:aws:iam::<account>:<your user or role>"
}
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `aws-cli/1.x` | Install AWS CLI v2, or use CloudShell |
| `jq: command not found` | `sudo dnf -y install jq` (CloudShell, Amazon Linux) or `sudo apt-get install -y jq` (Ubuntu) |
| `Unable to locate credentials` | Sign in again, or run `aws configure` with your admin credentials |

**Next:** [Step 2 — Create your values file](#step-2--create-your-values-file).

#### Step 2 — Create your values file

**Purpose.** Keep the settings that later steps share in one file, `~/claude-gw.env`. You build it in small pieces, and every piece has a check. Later steps add lines to it. Step 13 copies it to the gateway server.

**Run on.** Workstation.

**2.1 — Find the two software versions.** The gateway and every developer must use the same Claude Code version. The first command prints the newest Claude Code version, such as `2.1.330` [verified: this is the address Anthropic's installer reads]. The second prints a Docker Compose version, such as `v2.<x>.<y>`. Write both down.

```bash
curl -fsSL https://downloads.claude.ai/claude-code-releases/latest; echo
curl -s https://api.github.com/repos/docker/compose/releases/latest | jq -r .tag_name
```

**2.2 — Create the file with the fixed settings.** Nothing to edit. The two derived values (`ACCOUNT_ID`, `BACKUP_BUCKET`) are worked out each time the file is read.

```bash
cat > ~/claude-gw.env <<'EOF'
export AWS_REGION=ap-south-1
export AWS_DEFAULT_REGION=ap-south-1
# Label for the Bedrock upstream. The template uses this same value, so the two can't disagree.
export UPSTREAM=bedrock-mumbai
export TEAMS="team-a team-b"
export MODELS="sonnet-5-5=global.anthropic.claude-sonnet-5-5 opus-5-5=global.anthropic.claude-opus-5-5 haiku-5-5=global.anthropic.claude-haiku-5-5"
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BACKUP_BUCKET=claude-gw-backup-${ACCOUNT_ID}
EOF
chmod 600 ~/claude-gw.env
source ~/claude-gw.env
echo "account=$ACCOUNT_ID bucket=$BACKUP_BUCKET"
```

You should see your 12-digit account number and the bucket name. If `account=` is empty, step 1's `aws sts get-caller-identity` isn't working yet.

**2.3 — Record the two versions.** Replace the values after `=` with the ones from 2.1.

```bash
echo 'export CLAUDE_VERSION=2.1.330' >> ~/claude-gw.env
echo 'export COMPOSE_VERSION=v2.29.7' >> ~/claude-gw.env
```

**2.4 — Find and record your network values.** You need six values.

| Value | What it is |
|---|---|
| `VPC_ID` | The VPC with the developers and the NAT gateway, such as `vpc-0abc...` |
| `SUBNET_ID` | The private subnet from checklist line 2. Use the same Availability Zone as the developer EC2s |
| `ROUTE_TABLE_ID` | That subnet's route table, such as `rtb-0abc...` |
| `DEV_SG_ID` | The security group of the developer EC2s, such as `sg-0abc...` |
| `DEV_ROLE_NAMES` | The IAM role names on the developer EC2s, separated by spaces. Use an empty value (`""`) if they have none |
| `OFFICE_CIDR` | The office network range that reaches AWS over the VPN, such as `10.100.0.0/16`. Ask your network team |
| `ADMIN_CIDR` | The address range of the admins' machines. Only these can open the admin console (port 9443). If admins share the office range, use each admin's own address with `/32`, such as `10.100.8.21/32`, and add one rule per address in step 8. Ask your network team |

*Option A: read them from a developer EC2.* Use this when the gateway will sit in the same subnet as the developer EC2s. Replace `i-0abc...` with any developer instance ID.

```bash
DEV_INSTANCE=i-0abc...
aws ec2 describe-instances --instance-ids $DEV_INSTANCE --query 'Reservations[0].Instances[0].{vpc:VpcId,subnet:SubnetId,sg:SecurityGroups[].GroupId,profile:IamInstanceProfile.Arn}'
```

The output gives `VPC_ID`, `SUBNET_ID` and `DEV_SG_ID`. If there are several groups, use the one that holds the developers' rules. Then find the route table and the role names:

```bash
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<SUBNET_ID> --query 'RouteTables[].RouteTableId' --output text
aws iam get-instance-profile --instance-profile-name <name after "instance-profile/" in the profile ARN> --query 'InstanceProfile.Roles[].RoleName' --output text
```

If the first command prints nothing, the subnet uses the VPC's main route table. Find it with `--filters Name=vpc-id,Values=<VPC_ID> Name=association.main,Values=true`.

*Option B: read them from the console.* Use this when the gateway will sit in a different subnet, or you prefer the console. VPC console → Subnets → your subnet shows the VPC, the subnet ID and, on the **Route table** tab, the route table. EC2 console → a developer instance → **Security** tab shows the security group and the IAM role.

Record the values. Replace each value after `=` with yours:

```bash
echo 'export VPC_ID=vpc-0abc' >> ~/claude-gw.env
echo 'export SUBNET_ID=subnet-0abc' >> ~/claude-gw.env
echo 'export ROUTE_TABLE_ID=rtb-0abc' >> ~/claude-gw.env
echo 'export DEV_SG_ID=sg-0abc' >> ~/claude-gw.env
echo 'export DEV_ROLE_NAMES="role-one role-two"' >> ~/claude-gw.env
echo 'export OFFICE_CIDR=10.100.0.0/16' >> ~/claude-gw.env
echo 'export ADMIN_CIDR=10.100.8.0/24' >> ~/claude-gw.env
```

Check them. The first command must print your `VPC_ID`. The second must print a `nat-...` ID, which is checklist line 2.

```bash
source ~/claude-gw.env
aws ec2 describe-subnets --subnet-ids $SUBNET_ID --query 'Subnets[0].[VpcId,AvailabilityZone]' --output text
aws ec2 describe-route-tables --route-table-ids $ROUTE_TABLE_ID --query 'RouteTables[0].Routes[?DestinationCidrBlock==`0.0.0.0/0`].NatGatewayId' --output text
```

**2.5 — Record the gateway server's address.** The address goes into the Cognito callback (step 10) and the certificate (step 16), so decide it now.

*Option A: a new server.* Pick an unused IP address in the subnet. The first command lists the addresses in use, and the second shows the range. Don't pick the first four or the last address of the range, which AWS reserves.

```bash
aws ec2 describe-network-interfaces --filters Name=subnet-id,Values=$SUBNET_ID --query 'NetworkInterfaces[].PrivateIpAddress' --output text
aws ec2 describe-subnets --subnet-ids $SUBNET_ID --query 'Subnets[0].CidrBlock' --output text
echo 'export GW_PRIVATE_IP=10.0.1.50' >> ~/claude-gw.env
```

*Option B: an existing server.* Record its ID, then read its private IP. The subnet it prints must equal `SUBNET_ID`. The processor type (`arm64` or `x86_64`) needs no choice. The server steps detect it.

```bash
echo 'export GW_INSTANCE_ID=i-0abc...' >> ~/claude-gw.env
source ~/claude-gw.env
aws ec2 describe-instances --instance-ids $GW_INSTANCE_ID --query 'Reservations[0].Instances[0].[PrivateIpAddress,SubnetId,Architecture]' --output text
echo 'export GW_PRIVATE_IP=<the IP printed above>' >> ~/claude-gw.env
```

Both options end with the address the developers use:

```bash
echo 'export GW_URL=https://${GW_PRIVATE_IP}' >> ~/claude-gw.env
echo 'export ADMIN_URL=https://${GW_PRIVATE_IP}:9443/admin' >> ~/claude-gw.env
```

**2.6 — Check the whole file.** Run this whenever something later looks wrong. Every line must have a value. For Option A, `GW_INSTANCE_ID` is filled in at step 12.

```bash
source ~/claude-gw.env
for v in AWS_REGION ACCOUNT_ID VPC_ID SUBNET_ID ROUTE_TABLE_ID DEV_SG_ID OFFICE_CIDR ADMIN_CIDR GW_PRIVATE_IP GW_URL ADMIN_URL UPSTREAM CLAUDE_VERSION COMPOSE_VERSION; do
  printf '%-16s %s\n' $v "${!v}"
done
```

**If it fails.**

| Symptom | Fix |
|---|---|
| A line has no value | Append a corrected `echo 'export NAME=value' >> ~/claude-gw.env`, then `source ~/claude-gw.env` |
| The subnet check prints a different VPC | `SUBNET_ID` or `VPC_ID` is wrong. Correct whichever is wrong |
| The route check prints nothing or `None` | The subnet has no NAT route. Choose another subnet (checklist line 2) |

**Why.** The team and model lists in `TEAMS` and `MODELS` drive steps 4 and 5, so adding a team or a model later means editing one line ([5.5](#55-onboard-a-new-team), [5.6](#56-onboard-a-new-model)).

**Next:** [Step 3 — Confirm the models are available](#step-3--confirm-the-models-are-available).

#### Step 3 — Confirm the models are available

**Purpose.** Check that the three Claude models are offered in Mumbai and that your account may use them.

**Run on.** Workstation, then the AWS Console.

```bash
aws bedrock list-inference-profiles --type-equals SYSTEM_DEFINED \
  --query "inferenceProfileSummaries[?starts_with(inferenceProfileId,'global.anthropic')].[inferenceProfileId,status]" \
  --output table
```

**You should see.** A table that includes these three lines:

```text
|  global.anthropic.claude-haiku-5-5   |  ACTIVE |
|  global.anthropic.claude-opus-5-5    |  ACTIVE |
|  global.anthropic.claude-sonnet-5-5  |  ACTIVE |
```

Then, in the AWS Console (region Mumbai):

1. Open **Amazon Bedrock → Model catalog** and click any Anthropic model. If a use-case form appears, fill it in and submit it. Bedrock refuses Anthropic models until someone in the account has submitted this form [verified].
2. Open **Service Quotas → AWS services → Amazon Bedrock**. Search for `global` together with each model name, and note the "tokens per minute" value. You'll need it if developers later see "too many requests" (section 6).

**If it fails.**

| Symptom | Fix |
|---|---|
| The Haiku line has a different name, such as one ending in `-v1:0` | Copy the exact name into `MODELS` in `~/claude-gw.env`, replacing `global.anthropic.claude-haiku-5-5` |
| A model is missing | Your account doesn't have it in this region. Remove it from `MODELS`, or ask AWS Support |
| `AccessDeniedException` | Your workstation identity lacks Bedrock permissions. Use an administrator |

**Why.** From Mumbai, the 5.5 models are offered only through Global routing [verified]. See [9.4](#94-team-cost-and-models).

**Next:** [Step 4 — Find or create the team inference profiles](#step-4--find-or-create-the-team-inference-profiles).

#### Step 4 — Find or create the team inference profiles

**Purpose.** Each team needs one Bedrock entry point (an *application inference profile*) for each model: 2 teams × 3 models = 6 profiles. Each one must carry the tag `team=<team>`. AWS adds the tag to the cost of every call made through the profile [verified: Bedrock, "Inference profiles", tags for cost tracking]. Cost Explorer shows cost per team once the `team` tag is activated as a cost allocation tag in step 32 [verified: AWS Billing]. You reuse profiles your account already has, and create only the missing ones.

**Run on.** Workstation.

**4.1 — See which profiles already exist.**

```bash
for arn in $(aws bedrock list-inference-profiles --type-equals APPLICATION \
             --query 'inferenceProfileSummaries[].inferenceProfileArn' --output text); do
  aws bedrock get-inference-profile --inference-profile-identifier "$arn" \
    --query '[inferenceProfileName, status, models[0].modelArn]' --output text
  echo "    arn:  $arn"
  echo "    team tag: $(aws bedrock list-tags-for-resource --resource-arn "$arn" --query "tags[?key=='team'].value" --output text)"
done
```

You should see nothing if the account has no application inference profiles yet. Go to 4.3. Otherwise you see one block per profile:

```text
sonnet-team-a   ACTIVE   arn:aws:bedrock:<region>::foundation-model/anthropic.claude-sonnet-5-5...
    arn:  arn:aws:bedrock:ap-south-1:<account>:application-inference-profile/<id>
    team tag: team-a          <- empty if the profile has no team tag
```

**4.2 — Reuse an existing profile (Option A), or skip to 4.3 and create all of them (Option B).** A profile can be reused for a team and model only if all of these hold:
- Its model (the third column) is the same model as in `MODELS`. For example, a Sonnet 5 profile must not be reused for `sonnet-5-5`. The gateway prices requests by the model name in its own IDs [verified], so a mismatch gives wrong cost figures.
- No other team or application uses it. Its whole cost goes under the team you assign.
- Its `team` tag is empty or already that team's name.

For each profile you reuse, run these three commands. The variable name follows `P_<TEAM>_<MODEL>`: uppercase, with `_` in place of `-`.

```bash
ARN=arn:aws:bedrock:ap-south-1:<account>:application-inference-profile/<id>
aws bedrock list-tags-for-resource --resource-arn $ARN --query "tags[?key=='team'].value" --output text
```

If the tag prints `None` or nothing, add the tags. If it prints the right team, skip this command. If it prints another team, stop: choose another profile.

```bash
aws bedrock tag-resource --resource-arn $ARN --tags key=team,value=team-a key=app,value=claude-code
echo "export P_TEAM_A_SONNET_5_5=$ARN" >> ~/claude-gw.env
```

**4.3 — Create the missing profiles.** Create one profile first, to see that it works (Option A), or create all of them in one loop (Option B).

*Option A: one profile.* Change the first line for each profile you create.

```bash
TEAM=team-a; KEY=sonnet-5-5; SRC=global.anthropic.claude-sonnet-5-5
ARN=$(aws bedrock create-inference-profile --inference-profile-name cc-$TEAM-$KEY \
  --description "Claude Code $TEAM $KEY" \
  --model-source copyFrom="arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/${SRC}" \
  --tags key=team,value=$TEAM key=app,value=claude-code \
  --query inferenceProfileArn --output text)
echo "$ARN"
echo "export P_TEAM_A_SONNET_5_5=$ARN" >> ~/claude-gw.env
```

The variable name on the last line must match the first line (`P_<TEAM>_<MODEL>`).

*Option B: every missing profile.* The loop skips any `P_` name that is already recorded, and stops at the first failure. It starts by reading the values file, so run it again after a failure without any other step.

```bash
source ~/claude-gw.env
for team in $TEAMS; do for pair in $MODELS; do
  key=${pair%%=*}; src=${pair#*=}
  var="P_$(echo "${team}_${key}" | tr 'a-z-' 'A-Z_')"
  [ -n "${!var:-}" ] && { echo "skip    $var (already recorded)"; continue; }
  arn=$(aws bedrock create-inference-profile --inference-profile-name "cc-${team}-${key}" \
    --description "Claude Code ${team} ${key}" \
    --model-source copyFrom="arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/${src}" \
    --tags key=team,value="${team}" key=app,value=claude-code \
    --query inferenceProfileArn --output text) || { echo "FAILED  cc-${team}-${key}"; break 2; }
  echo "export ${var}=${arn}" >> ~/claude-gw.env; echo "created cc-${team}-${key}"
done; done
```

**4.4 — Check.**

```bash
source ~/claude-gw.env
grep '^export P_' ~/claude-gw.env | cut -d= -f1
aws bedrock list-inference-profiles --type-equals APPLICATION \
  --query "inferenceProfileSummaries[].[inferenceProfileName,status]" --output table
```

**You should see.** Six `export P_...` names, one for each team and model, with no name twice. In the table, every profile you use shows `ACTIVE`.

**If it fails.**

| Symptom | Fix |
|---|---|
| `ValidationException` that mentions `copyFrom` or the model source | `copyFrom` takes the ARN of a foundation model or a system-defined inference profile [verified: CLI reference, `create-inference-profile`]. Check that the `global.` name in `MODELS` exists (step 3) |
| `ResourceNotFoundException` | A name in `MODELS`, or a reused ARN, is wrong. Recheck step 3 or 4.1 |
| `ConflictException`, or the name already exists | An earlier run created it, but its line wasn't recorded. Find its ARN with `aws bedrock list-inference-profiles --type-equals APPLICATION --query "inferenceProfileSummaries[?inferenceProfileName=='cc-team-a-sonnet-5-5'].inferenceProfileArn" --output text`, then add the `export P_...=<arn>` line yourself |
| A `P_` name appears twice | Keep one line per name. The last line wins when the file is read, so the earlier one is only clutter |
| `list-tags-for-resource` or `tag-resource` not recognized | Update the AWS CLI. These commands are in the AWS CLI reference for Bedrock [verified] |

A reused profile keeps its own name. Only the `team` and `app` tags are added, and only where they're missing.

**Why.** See [9.4](#94-team-cost-and-models).

**Next:** [Step 5 — Create the IAM roles](#step-5--create-the-iam-roles).

#### Step 5 — Create the IAM roles

**Purpose.** Set up two roles:

| Role | Used by | Allowed to |
|---|---|---|
| The *host role* (`claude-gateway-host`, or your own role) | The gateway server, as its instance role | Borrow `claude-gateway-bedrock-user`, write backups to S3, and connect through Session Manager |
| `claude-gateway-bedrock-user` | The gateway, once per developer | Call only the team inference profiles and the models behind them |

**Run on.** Workstation.

**5.1 — Choose the host role.** An instance can carry only one role [verified]. Pick the option that fits your gateway server.

*Option A: a new role.* Use this for a new server, or for an existing server you want to give a clean role.

```bash
mkdir -p ~/claude-gw && cd ~/claude-gw
cat > trust-ec2.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name claude-gateway-host --assume-role-policy-document file://trust-ec2.json --query Role.Arn --output text
aws iam create-instance-profile --instance-profile-name claude-gateway-host
aws iam add-role-to-instance-profile --instance-profile-name claude-gateway-host --role-name claude-gateway-host
echo 'export HOST_ROLE_NAME=claude-gateway-host' >> ~/claude-gw.env
```

*Option B: keep the role an existing server already has.* The server is dedicated to the gateway, so nothing else depends on that role [mentioned by user]. Find the role name from the server's instance profile, then add the permissions to it in 5.2.

```bash
aws ec2 describe-instances --instance-ids $GW_INSTANCE_ID --query 'Reservations[0].Instances[0].IamInstanceProfile.Arn' --output text
aws iam get-instance-profile --instance-profile-name <name after "instance-profile/"> --query 'InstanceProfile.Roles[].RoleName' --output text
echo 'export HOST_ROLE_NAME=<the role name printed above>' >> ~/claude-gw.env
```

Check, for either option:

```bash
source ~/claude-gw.env
aws iam get-role --role-name $HOST_ROLE_NAME --query Role.Arn --output text
```

You should see `arn:aws:iam::<account>:role/<role name>`.

**5.2 — Give the host role its permissions.** Both options run this. It lets the host role borrow the Bedrock role, write backups under `pgdump/`, and use Session Manager.

```bash
cd ~/claude-gw
cat > policy-host.json <<EOF
{"Version":"2012-10-17","Statement":[
 {"Effect":"Allow","Action":"sts:AssumeRole","Resource":"arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user"},
 {"Effect":"Allow","Action":"s3:PutObject","Resource":"arn:aws:s3:::${BACKUP_BUCKET}/pgdump/*"}]}
EOF
aws iam put-role-policy --role-name $HOST_ROLE_NAME --policy-name claude-gateway --policy-document file://policy-host.json
aws iam attach-role-policy --role-name $HOST_ROLE_NAME --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam get-role-policy --role-name $HOST_ROLE_NAME --policy-name claude-gateway --query 'PolicyDocument.Statement[].Action' --output text
```

You should see `sts:AssumeRole` and `s3:PutObject`.

**5.3 — Create the Bedrock role.** Only the host role may borrow it.

```bash
cat > trust-bedrock-user.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
 "Principal":{"AWS":"arn:aws:iam::${ACCOUNT_ID}:role/${HOST_ROLE_NAME}"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name claude-gateway-bedrock-user --assume-role-policy-document file://trust-bedrock-user.json --query Role.Arn --output text
```

If it says the role already exists (`EntityAlreadyExists`), update its trust instead:

```bash
aws iam update-assume-role-policy --role-name claude-gateway-bedrock-user --policy-document file://trust-bedrock-user.json
```

**5.4 — Give the Bedrock role its permissions.** The policy is built from every `export P_...` line in `~/claude-gw.env`, so it covers every team and model that step 4 has recorded. Run this block again after any change to teams or models, and it picks the change up. It needs `jq`, which step 1 installs.

```bash
source ~/claude-gw.env
cd ~/claude-gw
PROFILE_ARNS=$(grep '^export P_' ~/claude-gw.env | cut -d= -f2- | jq -R . | jq -s -c .)
jq -n --argjson p "$PROFILE_ARNS" --arg r "$AWS_REGION" --arg a "$ACCOUNT_ID" '{
  Version: "2012-10-17",
  Statement: [
    { Sid: "Invoke", Effect: "Allow",
      Action: ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      Resource: ($p + [
        "arn:aws:bedrock:\($r):\($a):inference-profile/global.anthropic.claude-*",
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
        "arn:aws:bedrock:::foundation-model/anthropic.claude-*"]) },
    { Sid: "CountTokens", Effect: "Allow", Action: "bedrock:CountTokens",
      Resource: ["arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
                 "arn:aws:bedrock:::foundation-model/anthropic.claude-*"] } ] }' > policy-bedrock-user.json
jq . policy-bedrock-user.json > /dev/null && echo "json ok"
echo "profiles in the policy: $(echo "$PROFILE_ARNS" | jq length)"
echo "P_ lines in the values file: $(grep -c '^export P_' ~/claude-gw.env)"
aws iam put-role-policy --role-name claude-gateway-bedrock-user --policy-name bedrock --policy-document file://policy-bedrock-user.json
```

**You should see.** `json ok`, then two equal counts. Both equal the number of teams times the number of models in `MODELS`. For two teams and three models that is `6`.

**If it fails.**

| Symptom | Fix |
|---|---|
| The two counts differ, or are `0` | Some `P_` lines are missing or damaged. Check `grep -n '^export P_' ~/claude-gw.env`, then run step 4 for any missing profile and repeat this block |
| `jq: parse error` | A line in `~/claude-gw.env` is damaged. Remove the broken `P_` line, then run step 4 for it |
| `403 upstream denied the request` in the app, later | The policy is out of date. Run this block again, then retry the prompt |

**Why.** The host role itself has no Bedrock permission. Only the borrowed role does, and the gateway borrows it in each developer's name [verified]. See [9.3](#93-calling-bedrock-in-each-developers-name).

**Next:** [Step 6 — Stop developer EC2s from calling Bedrock directly](#step-6--stop-developer-ec2s-from-calling-bedrock-directly).

#### Step 6 — Stop developer EC2s from calling Bedrock directly

**Purpose.** Add an explicit deny on Bedrock to every IAM role on the developer EC2s. Without it, a developer with an instance role that allows Bedrock could set `CLAUDE_CODE_USE_BEDROCK=1` and skip the gateway, and with it the limits and the team cost split. The gateway doesn't block this route by itself [verified].

**Run on.** Workstation.

**Before you run.** If `DEV_ROLE_NAMES` is empty because the developer EC2s have no role, skip this step. They have no AWS access to block.

```bash
cat > ~/claude-gw/deny-bedrock.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Action":"bedrock:*","Resource":"*"}]}
EOF
for r in $DEV_ROLE_NAMES; do
  aws iam put-role-policy --role-name "$r" --policy-name deny-bedrock \
    --policy-document file://$HOME/claude-gw/deny-bedrock.json && echo "deny added to $r"
done
```

**You should see.** One `deny added to <role>` line per role.

**If it fails.** `NoSuchEntity` means a role name is wrong. Check it in the EC2 console. Test T12 proves the block works.

**Why.** See [9.3](#93-calling-bedrock-in-each-developers-name).

**Next:** [Step 7 — Create the backup bucket and the free S3 route](#step-7--create-the-backup-bucket-and-the-free-s3-route).

#### Step 7 — Create the backup bucket and the free S3 route

**Purpose.** Create a private S3 bucket in Mumbai for the weekly database backup, deleted after 56 days. Also make sure the subnet has an S3 *gateway endpoint*, so backup traffic doesn't pass through the NAT gateway. Gateway endpoints have no charge [verified: VPC User Guide, gateway endpoints for Amazon S3].

**Run on.** Workstation.

**7.1 — Create the bucket and lock it down.**

```bash
aws s3api create-bucket --bucket $BACKUP_BUCKET --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --bucket $BACKUP_BUCKET --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-lifecycle-configuration --bucket $BACKUP_BUCKET --lifecycle-configuration \
  '{"Rules":[{"ID":"expire-56d","Status":"Enabled","Filter":{"Prefix":"pgdump/"},"Expiration":{"Days":56}}]}'
aws s3api get-bucket-lifecycle-configuration --bucket $BACKUP_BUCKET --query 'Rules[0].Expiration.Days'
```

You should see `56`. If the first command says `BucketAlreadyOwnedByYou`, the bucket is yours from an earlier run. Go on with the next two commands.

**7.2 — Check whether the VPC already has an S3 gateway endpoint.**

```bash
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=$VPC_ID \
  Name=service-name,Values=com.amazonaws.${AWS_REGION}.s3 Name=vpc-endpoint-type,Values=Gateway \
  --query 'VpcEndpoints[0].VpcEndpointId' --output text
```

*Option A: it prints `vpce-...`.* Add this subnet's route table to it:

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id <vpce-id printed above> --add-route-table-ids $ROUTE_TABLE_ID
```

*Option B: it prints `None`.* Create one:

```bash
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.${AWS_REGION}.s3 --route-table-ids $ROUTE_TABLE_ID \
  --query VpcEndpoint.VpcEndpointId --output text
```

**7.3 — Check.** The route table must have a route to the endpoint.

```bash
aws ec2 describe-route-tables --route-table-ids $ROUTE_TABLE_ID --query 'RouteTables[0].Routes[?starts_with(GatewayId,`vpce-`)].GatewayId' --output text
```

You should see `vpce-...`.

**If it fails.**

| Symptom | Fix |
|---|---|
| `BucketAlreadyExists` | The name is taken globally. Append `export BACKUP_BUCKET=claude-gw-backup-${ACCOUNT_ID}-2` to the values file, then redo 7.1 and step 5.2 |
| `RouteAlreadyExists` or the route is already there | The route table already reaches S3. That's fine |

**Next:** [Step 8 — Create the gateway's firewall (security group)](#step-8--create-the-gateways-firewall-security-group).

#### Step 8 — Create the gateway's firewall (security group)

**Purpose.** Create a security group that lets in HTTPS on port 443 from the developer EC2s and the office network, and the admin console on port 9443 from `ADMIN_CIDR` only. Developer machines can't reach the console, because they're outside `ADMIN_CIDR`. Everything else on the gateway stays unreachable from the network: the gateway's own port 8080, the database on 5432 and the collector on 4318.

**Run on.** Workstation.

**8.1 — Check whether the group already exists.**

```bash
aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC_ID Name=group-name,Values=claude-gateway \
  --query 'SecurityGroups[0].GroupId' --output text
```

*Option A: it prints `None`.* Create it and record its ID:

```bash
GW_SG_ID=$(aws ec2 create-security-group --group-name claude-gateway --description "Claude apps gateway" \
  --vpc-id $VPC_ID --query GroupId --output text)
echo "export GW_SG_ID=$GW_SG_ID" >> ~/claude-gw.env
echo $GW_SG_ID
```

*Option B: it prints `sg-...`.* Record that ID:

```bash
echo 'export GW_SG_ID=<the sg- ID printed above>' >> ~/claude-gw.env
```

**8.2 — Allow the gateway to the developers and the office, and the console to the admins only.** Run each command once. If a laptop range is missing, run the second command again with each extra range. If `ADMIN_CIDR` lists several addresses, run the third command once for each.

```bash
source ~/claude-gw.env
aws ec2 authorize-security-group-ingress --group-id $GW_SG_ID --protocol tcp --port 443 --source-group $DEV_SG_ID
aws ec2 authorize-security-group-ingress --group-id $GW_SG_ID --protocol tcp --port 443 --cidr $OFFICE_CIDR
aws ec2 authorize-security-group-ingress --group-id $GW_SG_ID --protocol tcp --port 9443 --cidr $ADMIN_CIDR
```

**8.3 — Check.**

```bash
aws ec2 describe-security-groups --group-ids $GW_SG_ID \
  --query 'SecurityGroups[0].IpPermissions[].[FromPort,ToPort,UserIdGroupPairs[0].GroupId,IpRanges[0].CidrIp]' --output text
```

**You should see.** `443  443` with your `DEV_SG_ID`, `443  443` with your `OFFICE_CIDR`, and `9443  9443` with your `ADMIN_CIDR`. No other port. Port 9443 must not list `DEV_SG_ID` or `OFFICE_CIDR`.

**If it fails.** `InvalidPermission.Duplicate` means that rule already exists. That's fine.

**Next:** [Step 9 — Create the user pool](#step-9--create-the-user-pool).

---

### Part B — Sign-in (Amazon Cognito)

#### Step 9 — Create the user pool

**Purpose.** Create the Cognito *user pool*, the list of developer accounts. It's set up so that:
- People sign in with a **username**. Their email address can't be used to sign in.
- Every account must have a work **email address**, used only to send password-reset codes.
- Only admins can create accounts.
- Every user must set up an **authenticator app** (TOTP) the first time they sign in.
- A user who forgets their password resets it themselves with **Forgot your password?** on the sign-in page. An admin can also reset it.
- A lost phone is reset by an admin. The admin deletes the user's authenticator registration (`AdminDeleteSoftwareToken`), the operation Cognito's docs name for a lost or reset phone, and the user registers a new app at their next sign-in [verified: Cognito TOTP MFA, "Remove the TOTP token"].

**Run on.** Workstation.

Reset codes go out through Cognito's built-in email sender, so you don't need to set up email. It can send **50 emails a day** for the whole AWS account, and that limit can't be raised [verified: Cognito quotas]. That is plenty for a few developers.

**9.1 — Check whether the pool already exists.** Creating the pool twice gives two pools, so look first.

```bash
aws cognito-idp list-user-pools --max-results 20 --query "UserPools[?Name=='claude-gateway'].[Id,Name]" --output text
```

*Option A: it prints nothing.* Create the pool and record its ID:

```bash
POOL_ID=$(aws cognito-idp create-user-pool --pool-name claude-gateway --user-pool-tier ESSENTIALS \
  --username-configuration CaseSensitive=false \
  --schema Name=email,AttributeDataType=String,Required=true,Mutable=true \
  --admin-create-user-config AllowAdminCreateUserOnly=true,UnusedAccountValidityDays=7 \
  --account-recovery-setting 'RecoveryMechanisms=[{Priority=1,Name=verified_email}]' \
  --query UserPool.Id --output text)
echo "export POOL_ID=$POOL_ID" >> ~/claude-gw.env
echo "export OIDC_ISSUER=https://cognito-idp.${AWS_REGION}.amazonaws.com/${POOL_ID}" >> ~/claude-gw.env
echo $POOL_ID
```

*Option B: it prints `ap-south-1_<id> claude-gateway`.* The pool exists from an earlier run. Record it, and check in 9.2 that its settings are right:

```bash
echo 'export POOL_ID=ap-south-1_<id>' >> ~/claude-gw.env
echo 'export OIDC_ISSUER=https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_<id>' >> ~/claude-gw.env
```

**9.2 — Make the authenticator app mandatory.**

```bash
source ~/claude-gw.env
aws cognito-idp set-user-pool-mfa-config --user-pool-id $POOL_ID --software-token-mfa-configuration Enabled=true --mfa-configuration ON >/dev/null
aws cognito-idp get-user-pool-mfa-config --user-pool-id $POOL_ID --query '[MfaConfiguration,SoftwareTokenMfaConfiguration.Enabled]' --output text
```

**You should see.** `ON	True`

**If it fails.**

| Symptom | Fix |
|---|---|
| `Unknown options: --user-pool-tier` | Your AWS CLI is old. Update it, or use CloudShell |
| You created two pools | Delete the extra one: `aws cognito-idp delete-user-pool --user-pool-id <id>`. Then keep one `POOL_ID` and one `OIDC_ISSUER` line, the right one last, in the values file |

**Why.**
- With MFA set to `ON` and TOTP enabled, Cognito's sign-in page makes each user register an authenticator app [verified].
- `verified_email` sends **Forgot your password?** codes to the account's verified email address. Self-service reset needs a verified email or a verified phone [verified].
- The pool doesn't use the email as a sign-in name, because neither `--username-attributes` nor `--alias-attributes` is set. Users sign in with their username [verified: Cognito, "Customizing sign-in attributes"].
- See [9.2](#92-sign-in-with-cognito-usernames).

**Next:** [Step 10 — Create the sign-in page and register the gateway](#step-10--create-the-sign-in-page-and-register-the-gateway).

#### Step 10 — Create the sign-in page and register the gateway

**Purpose.**
1. Give Cognito a web address for its sign-in page.
2. Register the gateway as an *app client*, which gives you a client ID and a client secret.
3. Tell Cognito the one address it may send developers back to after sign-in: `<GW_URL>/oauth/callback`.

**Run on.** Workstation.

**10.1 — Create the sign-in page address.**

```bash
aws cognito-idp create-user-pool-domain --user-pool-id $POOL_ID --domain claude-gw-${ACCOUNT_ID} --managed-login-version 2
```

You should see a short JSON reply and no error. If the domain already exists from an earlier run, go on.

**10.2 — Register the gateway and record its ID and secret.** `--refresh-token-validity 1` makes developers enter their password and code again about once a day. Use `7` for once a week. Run this once. A second run creates a second client.

```bash
read CLIENT_ID CLIENT_SECRET < <(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID \
  --client-name claude-gateway --generate-secret \
  --allowed-o-auth-flows code --allowed-o-auth-flows-user-pool-client \
  --allowed-o-auth-scopes openid profile --supported-identity-providers COGNITO \
  --callback-urls "${GW_URL}/oauth/callback" \
  --refresh-token-validity 1 --access-token-validity 60 --id-token-validity 60 \
  --token-validity-units RefreshToken=days,AccessToken=minutes,IdToken=minutes \
  --query 'UserPoolClient.[ClientId,ClientSecret]' --output text)
echo "export CLIENT_ID=$CLIENT_ID" >> ~/claude-gw.env
echo "export CLIENT_SECRET=$CLIENT_SECRET" >> ~/claude-gw.env
echo "client id: $CLIENT_ID"
```

You should see a client ID. The secret is in the values file only.

**10.3 — Give the sign-in page its default look.**

```bash
aws cognito-idp create-managed-login-branding --user-pool-id $POOL_ID --client-id $CLIENT_ID --use-cognito-provided-values >/dev/null && echo "sign-in page style created"
```

**10.4 — Check that Cognito answers.**

```bash
curl -s ${OIDC_ISSUER}/.well-known/openid-configuration | jq -r '.issuer, .token_endpoint'
```

**You should see.**

```text
https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_<id>
https://claude-gw-<account>.auth.ap-south-1.amazoncognito.com/oauth2/token
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `Unknown options: --managed-login-version` | Update the AWS CLI. Version `2` (managed login) needs the Essentials plan, which step 9 sets [verified: CLI reference, `create-user-pool-domain`] |
| Cognito rejects the callback address because it's an IP address | This is open question V1 ([9.13](#913-open-questions)). Use a name instead: add `<GW_PRIVATE_IP> claude-gw.internal` to the hosts file on every laptop and developer EC2. Append `export GW_URL=https://claude-gw.internal` to the values file, then follow the Cognito part of section 5.9 |
| 10.4 prints `null` | `POOL_ID` or `OIDC_ISSUER` is wrong. Check them with `aws cognito-idp list-user-pools --max-results 10` |
| You created two clients | Delete the extra: `aws cognito-idp delete-user-pool-client --user-pool-id $POOL_ID --client-id <id>`. Keep the `CLIENT_ID` and `CLIENT_SECRET` lines of the one you keep, last in the file |

**Why.** The gateway reads this discovery page each time it starts [verified].

**Next:** [Step 11 — Create the teams and the accounts](#step-11--create-the-teams-and-the-accounts).

#### Step 11 — Create the teams and the accounts

**Purpose.**
1. Create one Cognito group for each team, plus `gateway-admins`.
2. Create one account per person, with a random temporary password and their work email. Mark the email as verified, so reset codes can reach it. Put each person in their group.

Cognito sends no invitation (`SUPPRESS`). You give each person their username and temporary password yourself.

**Run on.** Workstation.

**11.1 — Create the groups.**

```bash
for g in $TEAMS gateway-admins; do
  aws cognito-idp create-group --user-pool-id $POOL_ID --group-name $g >/dev/null && echo "group $g created"
done
```

You should see one `created` line for each group. `GroupExistsException` means it exists already. That's fine.

**11.2 — Create one account.** Use your developer list from checklist line 6. The group must be one of the names in `TEAMS`, or `gateway-admins`. Change the first line for each person and run the block again. The temporary password prints once. Give each person their own line privately.

```bash
U=dev1; G=team-a; E=dev1@example.com
TMP="Tmp-$(openssl rand -hex 6)-A1!"
aws cognito-idp admin-create-user --user-pool-id $POOL_ID --username "$U" \
  --user-attributes Name=email,Value="$E" Name=email_verified,Value=true \
  --temporary-password "$TMP" --message-action SUPPRESS --query User.Username --output text
aws cognito-idp admin-add-user-to-group --user-pool-id $POOL_ID --username "$U" --group-name "$G"
echo "$U  $G  $TMP"
```

You should see the username, then `dev1  team-a  Tmp-3f9a1c2b7d4e-A1!`. The temporary password works once, for 7 days. At first sign-in, the person picks a new password and registers their authenticator app [verified].

**11.3 — Check every group.**

```bash
for g in $TEAMS gateway-admins; do echo "$g: $(aws cognito-idp list-users-in-group --user-pool-id $POOL_ID --group-name $g --query 'Users[].Username' --output text)"; done
```

You should see each group with its members.

**If it fails.**

| Symptom | Fix |
|---|---|
| `UsernameExistsException` | That user already exists. Skip them, or use section 5.2 to reset their password. The `admin-add-user-to-group` command can still be run |
| `InvalidPasswordException` | The pool's password policy was changed from the default. Edit the `TMP=` line so the password meets it |
| `ResourceNotFoundException` for the group | The group name is misspelled. It must match `TEAMS` exactly |
| `InvalidParameterException` mentioning `email` | The email is missing or malformed. Every account needs one, because the pool requires it |

**Why.** The gateway uses the group to decide which models a person sees, and whether they're an admin. See [9.2](#92-sign-in-with-cognito-usernames).

**Part B checkpoint.** `echo $POOL_ID $CLIENT_ID` prints both, and 11.3 lists your people.

**Next:** [Step 12 — Get the gateway EC2 ready](#step-12--get-the-gateway-ec2-ready).

---

### Part C — The gateway server

#### Step 12 — Get the gateway EC2 ready

**Purpose.** Prepare the gateway EC2:
- Attach the host role.
- Attach the `claude-gateway` security group.
- Require IMDSv2 with a **hop limit of 1** for the instance metadata service, the address on the server that hands out the instance role's credentials. Programs running directly on the server can then reach it, but programs inside ordinary containers can't [verified]. Only the gateway, which step 24 runs on the host network, can use the instance role.

Do **Option A** for a new server or **Option B** for an existing one. Both end at the check in 12.5.

**Run on.** Workstation.

##### Option A — Launch a new instance

**A1 — Choose the processor type.** Both types have 2 vCPUs and 2 GB of memory. Section 9.6 compares them. Run one of the two lines.

```bash
TYPE=t4g.small; ARCH=arm64      # Graviton: $0.0112 an hour in Mumbai, the default
TYPE=t3.small;  ARCH=x86_64     # Intel or AMD: use it if your organization standardizes on x86
```

**A2 — Find the current Amazon Linux 2023 image.**

```bash
AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-${ARCH} \
  --query Parameter.Value --output text)
echo $AMI_ID
```

You should see `ami-...`.

**A3 — Launch it.** The instance profile `claude-gateway-host` comes from step 5.1, Option A. If you chose Option B there, use your role's instance profile name instead.

```bash
GW_INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type $TYPE \
  --subnet-id $SUBNET_ID --private-ip-address $GW_PRIVATE_IP --security-group-ids $GW_SG_ID \
  --iam-instance-profile Name=claude-gateway-host \
  --metadata-options HttpEndpoint=enabled,HttpTokens=required,HttpPutResponseHopLimit=1 \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true}' \
  --credit-specification CpuCredits=standard \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=claude-gateway}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "export GW_INSTANCE_ID=$GW_INSTANCE_ID" >> ~/claude-gw.env
echo "launched $GW_INSTANCE_ID ($TYPE)"
```

`CpuCredits=standard` means the server slows down, rather than charging extra, if it's busy for a long time.

**A4 — Wait until it is ready.** This takes 2–5 minutes.

```bash
aws ec2 wait instance-status-ok --instance-ids $GW_INSTANCE_ID && echo "server ready"
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `InvalidIPAddress.InUse` | The IP is taken. Pick another, append a corrected `GW_PRIVATE_IP` and `GW_URL` to the values file, and update the callback address (section 5.9). Then redo A3 |
| `Value (claude-gateway-host) for parameter iamInstanceProfile.name is invalid` | The instance profile is a few seconds old. Wait 30 seconds and run A3 again |
| `Unsupported` for the instance type | Pick another type of the same processor type, such as `t3a.small` for x86_64 |

##### Option B — Prepare an existing instance

The instance must be **dedicated to the gateway**, with nothing else running on it. Changing its metadata settings and its role would break any other software on it. `GW_INSTANCE_ID` was recorded in step 2.5.

**B1 — Look at what's there now.**

```bash
aws ec2 describe-instances --instance-ids $GW_INSTANCE_ID --query 'Reservations[0].Instances[0].{
  type:InstanceType, arch:Architecture, ip:PrivateIpAddress, subnet:SubnetId, sgs:SecurityGroups[].GroupId,
  role:IamInstanceProfile.Arn, tokens:MetadataOptions.HttpTokens, hops:MetadataOptions.HttpPutResponseHopLimit}'
```

`subnet` must be your `SUBNET_ID`, and `ip` must be `GW_PRIVATE_IP`.

**B2 — Require IMDSv2 with hop limit 1.**

```bash
aws ec2 modify-instance-metadata-options --instance-id $GW_INSTANCE_ID \
  --http-endpoint enabled --http-tokens required --http-put-response-hop-limit 1
```

**B3 — Add the `claude-gateway` security group, keeping the existing ones.** The first command lists the current groups. Put them, and `GW_SG_ID`, in the second command.

```bash
aws ec2 describe-instances --instance-ids $GW_INSTANCE_ID --query 'Reservations[0].Instances[0].SecurityGroups[].GroupId' --output text
aws ec2 modify-instance-attribute --instance-id $GW_INSTANCE_ID --groups <current group IDs separated by spaces> $GW_SG_ID
```

**B4 — Attach the host role.** Look at the `role` value from B1.

*It is `None`: no role is attached.*

```bash
aws ec2 associate-iam-instance-profile --instance-id $GW_INSTANCE_ID --iam-instance-profile Name=claude-gateway-host
```

*It names a role, and you chose to keep it (step 5.1, Option B).* Do nothing.

*It names a role, and you want `claude-gateway-host` instead (step 5.1, Option A).* Replace it:

```bash
ASSOC=$(aws ec2 describe-iam-instance-profile-associations --filters Name=instance-id,Values=$GW_INSTANCE_ID --query 'IamInstanceProfileAssociations[0].AssociationId' --output text)
aws ec2 replace-iam-instance-profile-association --association-id $ASSOC --iam-instance-profile Name=claude-gateway-host
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `subnet` isn't `SUBNET_ID`, or the subnet has no NAT route | The gateway can't reach Cognito and Bedrock. Use another instance, or launch a new one (Option A) |
| The instance runs other services | Launch a new instance (Option A). The settings above would break them |
| `IncorrectState` | Start the instance first |

##### 12.5 — Check (both options)

```bash
aws ec2 describe-instances --instance-ids $GW_INSTANCE_ID --query 'Reservations[0].Instances[0].{
  arch:Architecture, role:IamInstanceProfile.Arn, tokens:MetadataOptions.HttpTokens, hops:MetadataOptions.HttpPutResponseHopLimit,
  sgs:SecurityGroups[].GroupId}'
```

**You should see.**
- `"tokens": "required"` and `"hops": 1`.
- Your `GW_SG_ID` among the security groups.
- A role ARN ending in `claude-gateway-host`, or in your own `HOST_ROLE_NAME`.
- `arch` is `arm64` or `x86_64`. Both work.

**Next:** [Step 13 — Open a terminal on the gateway server and copy the values file](#step-13--open-a-terminal-on-the-gateway-server-and-copy-the-values-file).

#### Step 13 — Open a terminal on the gateway server and copy the values file

**Purpose.**
1. Open a root terminal on the gateway server.
2. Give it the same values file as your workstation, so the remaining server steps can use it.
3. Check the operating system and the processor type.

**13.1 — On the workstation, turn the values file into one line of text.**

```bash
echo "echo '$(base64 -w0 ~/claude-gw.env)' | base64 -d > /root/claude-gw.env && chmod 600 /root/claude-gw.env && echo copied"
```

Copy the whole line it prints. It contains the Cognito client secret, so don't paste it anywhere else.

**13.2 — Open a terminal on the gateway server.**

*Option A: Session Manager.* Use it for a new server, or when the existing server has no SSH key you can use. EC2 console → Instances → select `claude-gateway` (or your existing instance) → **Connect** → **Session Manager** tab → **Connect**.

*Option B: SSH.* Use it when the existing server already has SSH access from your network. From a machine on the VPN or in the VPC: `ssh ec2-user@<GW_PRIVATE_IP>`. Add `-i <key file>` if the server needs a key.

Then, in either option, become root:

```bash
sudo -i
```

**13.3 — Paste the line from 13.1, then press Enter.** It prints `copied`.

**13.4 — Check the server.**

```bash
source /root/claude-gw.env
grep PRETTY_NAME /etc/os-release
uname -m
free -m | awk '/Mem:/{print "memory MB:", $2}'
df -h / | awk 'NR==2{print "disk free:", $4}'
echo "url=$GW_URL pool=$POOL_ID version=$CLAUDE_VERSION"
```

**You should see.**

```text
PRETTY_NAME="Amazon Linux 2023.<x>"
aarch64          <- Graviton (arm64); x86_64 on Intel or AMD
memory MB: 1900  <- or more
disk free: 17G   <- at least 10G
url=https://10.0.1.50 pool=ap-south-1_<id> version=2.1.330
```

> From here to the end of Part E, **every command runs on the gateway server as root**. In every new terminal, run `sudo -i` and then `source /root/claude-gw.env` first.

**If it fails.**

| Symptom | Fix |
|---|---|
| **Connect** is greyed out, or Session Manager says the instance isn't connected | Wait 5 minutes after launch. Check that the role has `AmazonSSMManagedInstanceCore` (step 5.2), and that the subnet's NAT route works. On an existing instance, check that the SSM agent is running: `systemctl status amazon-ssm-agent` |
| `base64: invalid input` | Part of the line was lost while copying. Copy it again in full |
| Not Amazon Linux 2023 | This guide's server commands use `dnf` on Amazon Linux 2023. Launch a new instance (step 12, Option A) |

**Whenever you change the values file** on the workstation later, for example to add a team, repeat 13.1 and 13.3 so the server gets the change.

**Next:** [Step 14 — Install Docker, Docker Compose and the tools](#step-14--install-docker-docker-compose-and-the-tools).

#### Step 14 — Install Docker, Docker Compose and the tools

**Purpose.** Install Docker, which runs the containers, and Docker Compose, which starts all five together. Also install a few tools: `jq` reads JSON, `gettext` provides `envsubst`, which fills values into templates, and `cronie` runs scheduled jobs.

**Run on.** Gateway server, as root. The commands detect the processor type.

**14.1 — Install Docker and the tools.**

```bash
dnf -y install docker jq gettext cronie
systemctl enable --now docker crond
systemctl is-active docker crond
```

You should see `active` twice.

**14.2 — Download Docker Compose and its checksum.**

```bash
CA=$(uname -m)
URL=https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/docker-compose-linux-${CA}
mkdir -p /usr/local/lib/docker/cli-plugins && cd /usr/local/lib/docker/cli-plugins
curl -fsSL -o docker-compose "$URL"
curl -fsSL -o docker-compose.sha256 "$URL.sha256"
ls -l docker-compose docker-compose.sha256
```

**14.3 — Verify it, then install it.**

```bash
echo "$(cut -d' ' -f1 docker-compose.sha256)  docker-compose" | sha256sum -c -
chmod +x docker-compose && rm docker-compose.sha256
docker --version
docker compose version
```

**You should see.**

```text
docker-compose: OK
Docker version <x>.<y>.<z>, build <...>
Docker Compose version v2.<x>.<y>
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `curl: (22) ... 404` | `COMPOSE_VERSION` is wrong. It must look like `v2.29.7`, including the `v`. Append a corrected line to the values file on the workstation, then repeat step 13 |
| `sha256sum: WARNING: 1 computed checksum did NOT match` | The download is damaged or not genuine. Delete it and run 14.2 again. If it fails again, stop |
| The `.sha256` download returns 404 | Check `COMPOSE_VERSION`. Each release publishes `docker-compose-linux-<arch>.sha256`, containing `<hash> *<file name>` [verified: docker/compose release assets] |

**Next:** [Step 15 — Create the folders](#step-15--create-the-folders).

#### Step 15 — Create the folders

**Purpose.** Create the folders for configuration, secrets, certificates, the database and usage data. Containers can't change their own files, so anything they save goes into one of these folders. Each folder is owned by the user that the matching container runs as.

**Run on.** Gateway server, as root.

```bash
mkdir -p /srv/claude/{config,secrets,certs,pgdata,telemetry,images/gateway,images/admin-console}
chmod 700 /srv/claude/secrets
chown 999:999 /srv/claude/pgdata
chown 10001:10001 /srv/claude/telemetry
ls -ld /srv/claude/*
```

**You should see.** Seven lines: `certs`, `config`, `images`, `pgdata` owned by `999`, `secrets` with `drwx------`, and `telemetry` owned by `10001`.

| Folder | Holds |
|---|---|
| `/srv/claude/config` | Configuration files and scripts |
| `/srv/claude/secrets` | Passwords and keys, one per file |
| `/srv/claude/certs` | The HTTPS certificate |
| `/srv/claude/pgdata` | The database files. User and group 999 are `postgres` in the official image [verified: docker-library/postgres Dockerfile] |
| `/srv/claude/telemetry` | Usage data and the daily summaries |
| `/srv/claude/images` | The files used to build the two custom images |

**Next:** [Step 16 — Create the HTTPS certificate](#step-16--create-the-https-certificate).

#### Step 16 — Create the HTTPS certificate

**Purpose.** Claude Code and browsers only talk to the gateway over HTTPS [verified]. A public certificate can't name a private IP address, so you create your own small *certificate authority* (CA). You then use it to issue a certificate for the gateway's IP address, and for the name `claude-gw.internal` in case you switch to a name later.

**Run on.** Gateway server, as root.

**16.1 — Create the certificate authority.**

```bash
cd /srv/claude/certs
openssl req -x509 -newkey rsa:3072 -nodes -days 1825 -keyout ca.key -out ca.crt -subj "/CN=Claude Gateway Internal CA"
ls ca.key ca.crt
```

**16.2 — Create the gateway's key and certificate request.**

```bash
openssl req -newkey rsa:2048 -nodes -keyout gw.key -out gw.csr -subj "/CN=claude-gateway"
ls gw.key gw.csr
```

**16.3 — Sign the request, naming the IP address and `claude-gw.internal`.**

```bash
printf "subjectAltName = IP:%s, DNS:claude-gw.internal\nextendedKeyUsage = serverAuth\n" "$GW_PRIVATE_IP" > san.ext
cat san.ext
openssl x509 -req -in gw.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 825 -out gw.crt -extfile san.ext
```

`san.ext` must show your IP address. If it shows `IP:,`, `GW_PRIVATE_IP` is empty: re-run the check in step 13.4.

**16.4 — Set the permissions, check the certificate and print the fingerprint.**

```bash
chmod 644 ca.crt gw.crt && chmod 640 gw.key && chown root:root gw.key
openssl verify -CAfile ca.crt gw.crt
openssl x509 -in gw.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':' | tr 'A-F' 'a-f' | tee fingerprint.txt
cat ca.crt
```

**You should see.**

```text
gw.crt: OK
<64 hexadecimal characters>        <- the fingerprint
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

**16.5 — Save three things.**
1. **Save `ca.crt`.** Select the certificate text from `-----BEGIN` to `-----END` and save it on your workstation as `ca.crt`. Steps 29 and 30 install it on developer EC2s and laptops.
2. **Save the fingerprint.** It's the SHA-256 of the gateway certificate `gw.crt`, in lowercase with no colons. At first sign-in, Claude Code shows the first 16 characters of the same fingerprint, and developers check that they match [verified: Claude apps gateway, "Connect developers"].
3. **Move `ca.key` off the server.** Print it with `cat /srv/claude/certs/ca.key`, save it in your password manager or other offline storage, then delete it: `rm /srv/claude/certs/ca.key`. Anyone with this file can create certificates that your machines trust. You only need it again to renew the certificate (section 5.10).

**If it fails.** If `gw.crt: OK` is missing, redo 16.3 and 16.4. If 16.1 or 16.2 fails, `ls` shows which file is missing.

**Why.** See [9.8](#98-https-with-a-private-certificate).

**Next:** [Step 17 — Create the secrets](#step-17--create-the-secrets).

#### Step 17 — Create the secrets

**Purpose.** Create five secret files. The programs read them when they start. Secrets are never written into configuration files or images. The gateway reads them through `${file:/run/secrets/...}` references [verified].

**Run on.** Gateway server, as root. The Cognito secret comes from your values file.

**17.1 — Create the five files.**

```bash
cd /srv/claude/secrets
openssl rand -base64 24 | tr -d '/+=\n' > pg_password
openssl rand -base64 32 > jwt_secret
printf '%s' "$CLIENT_SECRET" > oidc_client_secret
openssl rand -hex 32 > admin_write_key
openssl rand -hex 32 > admin_read_key
wc -c *
```

You should see five files with sizes above 0. `oidc_client_secret` is the size of your client secret, so a `0` means `CLIENT_SECRET` is empty.

**17.2 — Set the owner and mode of each file.** A file's owner carries over into the container, because Compose bind-mounts `file:` secrets and ignores any `uid`, `gid` or `mode` you set on them [verified: Compose file reference, `secrets`]. So each file is owned by the user, or group, of the program that reads it.

```bash
chown 10001:10001 jwt_secret oidc_client_secret
chown 10001:10002 admin_write_key admin_read_key
chown 10001:999 pg_password
chmod 440 *
ls -l
```

**You should see.** Five files, each `-r--r-----`:

| File | Read by | Purpose |
|---|---|---|
| `pg_password` | Database (group 999) and gateway (user 10001) | Database password |
| `jwt_secret` | Gateway | Signs developers' gateway sessions |
| `oidc_client_secret` | Gateway | Proves the gateway's identity to Cognito |
| `admin_write_key` | Gateway, admin console (group 10002), the limit commands in step 26 | Changes limits |
| `admin_read_key` | Gateway, admin console | Reads spending |

**17.3 — Copy all five files to offline storage now** (`cat` each one, and save the text). Backups don't include them, and you can't restore the database without `pg_password`.

**Part C checkpoint.** `ls /srv/claude/certs /srv/claude/secrets` shows `ca.crt`, `gw.crt`, `gw.key` and the five secret files.

**Next:** [Step 18 — Download and pin the ready-made images](#step-18--download-and-pin-the-ready-made-images).

---

### Part D — The software

#### Step 18 — Download and pin the ready-made images

**Purpose.** Download the five public images this setup uses and record each one's *digest*, its unique fingerprint. Containers then always run exactly this software until you change it on purpose [mentioned by user: immutable]. Docker picks the build that matches the server's processor type.

**Run on.** Gateway server, as root.

```bash
for pair in DEBIAN=debian:bookworm-slim POSTGRES=postgres:16 CADDY=caddy:2 \
            OTEL=otel/opentelemetry-collector-contrib:latest PYTHON=python:3.12-slim; do
  name=${pair%%=*}; img=${pair#*=}
  docker pull -q "$img" >/dev/null
  echo "${name}_IMAGE=$(docker inspect --format='{{index .RepoDigests 0}}' "$img")"
done | tee /srv/claude/config/images.env
```

**You should see.** Five lines, each with `@sha256:` and 64 characters:

```text
DEBIAN_IMAGE=debian@sha256:<...>
POSTGRES_IMAGE=postgres@sha256:<...>
CADDY_IMAGE=caddy@sha256:<...>
OTEL_IMAGE=otel/opentelemetry-collector-contrib@sha256:<...>
PYTHON_IMAGE=python@sha256:<...>
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `toomanyrequests` | Docker Hub's download limit for anonymous users. Wait an hour, or sign in with `docker login` |
| `Cannot connect to the Docker daemon` | Run `systemctl start docker` (step 14) |
| A line is missing `@sha256:` | Run the step again |

**Next:** [Step 19 — Download, verify and package the gateway](#step-19--download-verify-and-package-the-gateway).

#### Step 19 — Download, verify and package the gateway

**Purpose.**
1. Download Anthropic's `claude` program for the server's processor type.
2. Prove it's genuine. The release's list of checksums, `manifest.json`, is signed with Anthropic's GPG key, and the program's SHA-256 must match the entry in that list [verified].
3. Package it into a container image. Anthropic's deployment guide says to build your own image around the native `claude` binary [verified: gateway deploy, "Container image"].

**Run on.** Gateway server, as root. The commands pick `linux-arm64` or `linux-x64` from `uname -m`.

**19.1 — Get Anthropic's signing key and check its fingerprint.** The first line sets two names that 19.2 and 19.3 use. If you open a new terminal between sub-steps, run it again.

```bash
cd /srv/claude/images/gateway
REPO=https://downloads.claude.ai/claude-code-releases
case "$(uname -m)" in x86_64) PLAT=linux-x64 ;; aarch64) PLAT=linux-arm64 ;; esac
command -v gpg >/dev/null || dnf -y swap gnupg2-minimal gnupg2-full   # AL2023 ships gnupg2-minimal [verified: AL2023 user guide]
curl -fsSL https://downloads.claude.ai/keys/claude-code.asc | gpg --import
gpg --fingerprint security@anthropic.com | grep -A1 '^pub'
```

The fingerprint must be exactly `31DD DE24 DDFA B679 F42D 7BD2 BAA9 29FF 1A7E CACE` [verified]. **If it differs, stop.**

**19.2 — Download the signed checksum list and check its signature.**

```bash
curl -fsSLO "$REPO/$CLAUDE_VERSION/manifest.json"
curl -fsSLO "$REPO/$CLAUDE_VERSION/manifest.json.sig"
gpg --verify manifest.json.sig manifest.json
```

You should see `gpg: Good signature from "Anthropic Claude Code Release Signing <security@anthropic.com>"`. gpg also prints `WARNING: This key is not certified with a trusted signature!`. That warning is expected and harmless [verified]. **If you see `BAD signature`, stop.**

**19.3 — Download the program and check it against the list.**

```bash
curl -fsSL -o claude "$REPO/$CLAUDE_VERSION/$PLAT/claude"
echo "$(jq -r --arg p "$PLAT" '.platforms[$p].checksum' manifest.json)  claude" | sha256sum -c -
```

You should see `claude: OK`. **If it says FAILED, stop and don't use the file.**

**19.4 — Package it into an image.**

```bash
source /srv/claude/config/images.env
cat > Dockerfile <<'EOF'
ARG BASE
FROM ${BASE}
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin gateway
COPY claude /usr/local/bin/claude
RUN chmod 0755 /usr/local/bin/claude
USER 10001
ENV CLAUDE_CONFIG_DIR=/tmp/.claude CLAUDE_GATEWAY_LOG_FORMAT=json AWS_REGION=ap-south-1
ENTRYPOINT ["/usr/local/bin/claude", "gateway", "--config", "/etc/claude/gateway.yaml"]
EOF
docker build -q --build-arg BASE="$DEBIAN_IMAGE" -t claude-gateway:${CLAUDE_VERSION} .
docker run --rm --entrypoint /usr/local/bin/claude claude-gateway:${CLAUDE_VERSION} --version
```

**You should see.** A `sha256:...` image ID, then your version, such as `2.1.330 (Claude Code)` [verified: the format `claude --version` prints].

**If it fails.**

| Symptom | Fix |
|---|---|
| `curl: (22) ... 404` on `manifest.json` | `CLAUDE_VERSION` doesn't exist. Run `curl -fsSL https://downloads.claude.ai/claude-code-releases/latest` and append that version to the values file on the workstation, then repeat step 13 |
| `jq` prints `null`, then `sha256sum` fails | The version has no build for this processor type. Pick another version |
| `BAD signature`, or a different fingerprint | Stop. Don't use the download. Report it to your security team |
| `exec format error` | The program doesn't match the processor type. Delete `claude` and repeat from 19.1 |
| `$DEBIAN_IMAGE` is empty, and the build says `invalid reference format` | `images.env` is missing a line. Repeat step 18 |

**Why.** The image starts from Debian because the program needs the standard Linux C library (glibc) [verified]. See [9.7](#97-containers-and-the-instance-role).

**Next:** [Step 20 — Build the admin console (optional)](#step-20--build-the-admin-console-optional).

#### Step 20 — Build the admin console (optional)

**Purpose.** Build the web page admins use to see spending and change limits. It has three screens: **Dashboard** (spend per person, and who is near a limit), **Spend Limits** (set, block, view and delete limits) and **Audit Log** (who changed what, from the gateway). It talks only to the gateway's admin API, so it needs no AWS or database access. **You can skip this step for now.** Admins can manage limits with the limit commands in step 26, or with the Claude Desktop admin screen (section 5.4). The rest of the setup works without it.

**Run on.** Gateway server, as root.

**Before you run.**
- Step 2.4 must have set `ADMIN_CIDR`.
- Steps 20.4 and 20.5 set up Cognito sign-in. Step 8 opens port 9443 to `ADMIN_CIDR`.
- Run the tests in section 4.2 before you build, and again after any change to `app.py`.
- The console is served on port 9443, not on the gateway's port 443. Only addresses in `ADMIN_CIDR` can reach that port, so developer machines can't open the console.
- Admins sign in with Cognito. Only members of the `gateway-admins` group get past the sign-in page. There is no shared password.

**20.1 — Write the app.** The app is the file `app.py` from this guide's workspace: it reads spend and limits from the gateway, and changes them only through the gateway's admin API.

```bash
mkdir -p /srv/claude/images/admin-console && cd /srv/claude/images/admin-console
cat > app.py <<'EOF'
"""Claude gateway admin console (Streamlit).

Adapted from aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway.

This version only talks to the gateway's admin API. It has no AWS SDK calls
and no database connection. Sign-in is Cognito (OpenID Connect, via Streamlit's
st.login and the [auth] section of secrets.toml). Only members of the Cognito
group in ADMIN_GROUP (default gateway-admins) get past the sign-in gate. The
gateway admin keys are read from secret files, not from environment variables.

Pages: Dashboard (spend), Spend Limits (set, block, view, delete), Audit Log.
Users and groups live in Cognito; manage them with the AWS CLI (README section 5.2).
"""

import os
import re

import requests
import streamlit as st

GATEWAY_URL = os.environ.get("GATEWAY_URL", "").rstrip("/")
PERIODS = ["daily", "weekly", "monthly"]
SECRET_DIR = os.environ.get("GW_SECRET_DIR", "/run/secrets")  # the container uses the default

# Must be the first Streamlit call on the page.
st.set_page_config(page_title="Claude Gateway Admin", page_icon="🛡️", layout="wide")


def read_secret(name):
    """Return the text of a secret file, or stop the page with a clear message."""
    path = os.path.join(SECRET_DIR, name)
    try:
        with open(path, encoding="utf-8") as fh:
            return fh.read().strip()
    except OSError:
        st.error(f"Missing secret file {path}. Check the secrets section of docker-compose.yml.")
        st.stop()


ADMIN_WRITE_KEY = None
ADMIN_READ_KEY = None


def load_keys():
    global ADMIN_WRITE_KEY, ADMIN_READ_KEY
    if ADMIN_WRITE_KEY is None:
        ADMIN_WRITE_KEY = read_secret("admin_write_key")
        ADMIN_READ_KEY = read_secret("admin_read_key")


if not GATEWAY_URL:
    st.error("GATEWAY_URL is not set. Check the admin-console service in docker-compose.yml.")
    st.stop()


ADMIN_GROUP = os.environ.get("ADMIN_GROUP", "gateway-admins")


def is_admin(claims, group=ADMIN_GROUP):
    """True when the Cognito groups claim in the signed-in user's ID token contains the admin group.

    A single string claim is treated as one group, so a substring can never match.
    """
    groups = claims.get("cognito:groups") or []
    if isinstance(groups, str):
        groups = [groups]
    return group in groups


def require_admin():
    """Stop the page unless the user has signed in with Cognito and is in the admin group.

    Runs before any gateway call, on every rerun of the page.
    """
    if not getattr(st.user, "is_logged_in", False):
        st.title("Claude Gateway Admin")
        st.write("Sign in with your Cognito account. Only members of the admin group can use this console.")
        if st.button("Sign in with Cognito"):
            st.login()
        st.stop()
    if not is_admin(st.user.to_dict()):
        st.error("Your account is not in the admin group. Ask the platform admin to add you.")
        if st.button("Sign out"):
            st.logout()
        st.stop()
    st.sidebar.button("Sign out", on_click=st.logout)


require_admin()


MD_SPECIAL = re.compile(r"([\\`*_\[\]()#<>!|~$])")


def md(text):
    """Escape text from the gateway or Cognito so Streamlit shows it literally, not as Markdown."""
    return MD_SPECIAL.sub(r"\\\1", str(text))


def gw_error_text(result):
    """Short message for the screen. The full gateway reply goes to the container log only."""
    print(f"gateway error: {result}", flush=True)
    return f"gateway status {result.get('status', 'no reply')}. See the admin console log for details."


def same_scope(scope, payload):
    """True when a limit's scope is the same user or group as the payload."""
    if payload["type"] == "user":
        return scope.get("type") == "user" and scope.get("user_id") == payload["user_id"]
    return scope.get("type") == "rbac_group" and scope.get("rbac_group_id") == payload["rbac_group_id"]


# ============================================================
# Gateway admin API
# The gateway listens on plain HTTP on the server's loopback network
# (README step 24), so no certificate checks are needed.
# ============================================================
def gw_request(method, endpoint, key, **kwargs):
    load_keys()
    try:
        resp = requests.request(
            method, f"{GATEWAY_URL}{endpoint}",
            headers={"x-api-key": key, **({"Content-Type": "application/json"} if "json" in kwargs else {})},
            timeout=10, **kwargs)
    except requests.RequestException as e:
        return {"error": str(e)}
    if resp.status_code in (200, 201):
        try:
            return resp.json()
        except ValueError:
            return {"error": "gateway returned a non-JSON reply"}
    return {"error": resp.text, "status": resp.status_code}


def gw_get(endpoint, params=None):
    load_keys()
    return gw_request("GET", endpoint, ADMIN_READ_KEY, params=params)


def gw_post(endpoint, data):
    load_keys()
    return gw_request("POST", endpoint, ADMIN_WRITE_KEY, json=data)


def gw_delete(endpoint):
    load_keys()
    return gw_request("DELETE", endpoint, ADMIN_WRITE_KEY)


# ============================================================
# Spend and limit data
# ============================================================
def get_all_spend():
    """One entry per user who has spend this period, keyed by gateway user ID (the Cognito sub)."""
    data = gw_get("/v1/organizations/spend_limits/effective", params={"limit": 500})
    if "error" in data:
        st.warning(f"Could not read spend from the gateway: {gw_error_text(data)}")
        return {}
    user_spend = {}
    for item in data.get("data", []):
        user_id = item.get("scope", {}).get("user_id", "")
        if not user_id:
            continue
        period = item.get("period", "unknown")
        actor = item.get("actor", {})
        entry = user_spend.setdefault(user_id, {
            "periods": {},
            "name": actor.get("name", "Unknown"),
            "email": actor.get("email_address", ""),
            "groups": item.get("groups", []),
        })
        # The API returns spend in cents. Convert to dollars for display.
        raw_spend = float(item.get("period_to_date_spend", "0") or "0")
        entry["periods"][period] = {
            "spend_dollars": raw_spend / 100,
            "cap_cents": item.get("amount"),
            "source": item.get("source"),
            "spend_limit_id": item.get("spend_limit_id"),
        }
    return user_spend


def get_all_limits():
    data = gw_get("/v1/organizations/spend_limits", params={"limit": 100})
    if "error" in data:
        st.warning(f"Could not read limits from the gateway: {gw_error_text(data)}")
        return []
    return data.get("data", [])


def get_audit_entries(limit):
    data = gw_get("/v1/organizations/spend_limits/audit", params={"limit": limit})
    if "error" in data:
        st.warning(f"Could not read the audit log from the gateway: {gw_error_text(data)}")
        return []
    return data.get("data", [])


# ============================================================
# Display helpers
# ============================================================
def calc_usage_pct(spend_dollars, cap_cents):
    if cap_cents is None:
        return None
    try:
        cap_dollars = int(cap_cents) / 100
        if cap_dollars <= 0:
            return 100.0 if spend_dollars > 0 else 0.0
        return (spend_dollars / cap_dollars) * 100
    except (ValueError, TypeError):
        return None


def usage_bar(pct):
    if pct is None:
        return "No cap"
    filled = int(min(pct, 100) / 5)
    bar = "█" * filled + "░" * (20 - filled)
    if pct >= 90:
        return f"🔴 [{bar}] {pct:.1f}%"
    if pct >= 70:
        return f"🟡 [{bar}] {pct:.1f}%"
    return f"🟢 [{bar}] {pct:.1f}%"


def cents_to_display(cents_str):
    if cents_str is None:
        return "∞ Unlimited"
    try:
        return f"${int(cents_str) / 100:.2f}"
    except (ValueError, TypeError):
        return "N/A"


def dollars_to_cents_str(dollars):
    return str(int(float(dollars) * 100))


def period_emoji(period):
    return {"daily": "📅", "weekly": "📆", "monthly": "🗓️"}.get(period, "⏰")


def period_reset_info(period):
    return {
        "daily": "Resets daily @ 00:00 UTC",
        "weekly": "Resets Monday @ 00:00 UTC",
        "monthly": "Resets 1st @ 00:00 UTC",
    }.get(period, "")


def render_period_cards(periods_data):
    cols = st.columns(3)
    for i, period in enumerate(PERIODS):
        p_data = periods_data.get(period, {})
        spend = p_data.get("spend_dollars", 0.0)
        cap = p_data.get("cap_cents")
        with cols[i]:
            st.markdown(f"**{period_emoji(period)} {period.capitalize()}**")
            st.write(f"Spend: **${spend:.4f}**")
            st.write(f"Cap: **{cents_to_display(cap)}**")
            st.write(usage_bar(calc_usage_pct(spend, cap)))
            st.caption(period_reset_info(period))


def get_most_restrictive(periods_data):
    worst_pct, worst_period = -1, None
    for period in PERIODS:
        p_data = periods_data.get(period, {})
        pct = calc_usage_pct(p_data.get("spend_dollars", 0.0), p_data.get("cap_cents"))
        if pct is not None and pct > worst_pct:
            worst_pct, worst_period = pct, period
    return worst_period, worst_pct


def display_name(target, spend_data):
    """Show a readable name for a user ID when the gateway has seen that user."""
    info = spend_data.get(target)
    if info:
        return f"{info.get('name', '')} ({info.get('email', '')})"
    return target


# ============================================================
# App layout
# ============================================================
st.title("🛡️ Claude Gateway — Admin Console")

page = st.sidebar.radio("Navigation", [
    "📊 Dashboard",
    "💰 Spend Limits",
    "📋 Audit Log",
])

# ============================================================
# PAGE 1: DASHBOARD
# ============================================================
if page == "📊 Dashboard":
    st.header("Spend Dashboard")
    st.info("💡 Auto-resets: Daily @ 00:00 UTC | Weekly @ Monday 00:00 UTC | Monthly @ 1st 00:00 UTC")

    spend_data = get_all_spend()
    all_limits = get_all_limits()
    non_org_limits = [l for l in all_limits if l.get("scope", {}).get("type") != "organization"]

    col1, col2, col3 = st.columns(3)
    with col1:
        st.metric("Users with spend", len(spend_data))
    with col2:
        st.metric("Limits set (not org-wide)", len(non_org_limits))
    with col3:
        counts = {p: 0 for p in PERIODS}
        for lim in non_org_limits:
            if lim.get("period") in counts:
                counts[lim["period"]] += 1
        st.metric("By period", f"D:{counts['daily']} W:{counts['weekly']} M:{counts['monthly']}")

    st.divider()
    st.subheader("🏆 Top spenders (monthly)")
    spenders = []
    for user_id, data in spend_data.items():
        worst_period, worst_pct = get_most_restrictive(data["periods"])
        monthly = data["periods"].get("monthly", {}).get("spend_dollars", 0.0)
        spenders.append({"id": user_id, "name": data["name"], "email": data["email"],
                         "periods": data["periods"], "monthly": monthly,
                         "worst_period": worst_period, "worst_pct": worst_pct})
    spenders.sort(key=lambda x: x["monthly"], reverse=True)

    if spenders:
        for s in spenders[:15]:
            wp = s["worst_pct"]
            status = "🔴" if wp and wp >= 90 else "🟡" if wp and wp >= 70 else "🟢" if wp else "⚪"
            with st.expander(f"{status} {md(s['name'])} ({md(s['email'])}) — Monthly: ${s['monthly']:.4f}"):
                render_period_cards(s["periods"])
                if s["worst_period"] and wp:
                    st.caption(f"⚡ Tightest: **{s['worst_period']}** at {wp:.1f}%")
    else:
        st.info("No spend data yet.")

    st.divider()
    st.subheader("⚠️ At risk (≥ 80% of any cap)")
    at_risk = [s for s in spenders if s["worst_pct"] and s["worst_pct"] >= 80]
    if at_risk:
        for s in at_risk:
            p = s["worst_period"]
            pd_ = s["periods"].get(p, {})
            st.write(f"🔴 **{md(s['name'])}** — {period_emoji(p)} {p}: "
                     f"${pd_.get('spend_dollars', 0):.4f} / {cents_to_display(pd_.get('cap_cents'))} "
                     f"({s['worst_pct']:.1f}%)")
    else:
        st.success("✅ No users at risk.")

# ============================================================
# PAGE 2: SPEND LIMITS
# ============================================================
elif page == "💰 Spend Limits":
    st.header("Spend Limits")
    st.info("💡 A user's own limit wins. Otherwise the strictest group limit applies, then the "
            "organization default. Limits are per person, not shared.")

    tab1, tab2, tab3 = st.tabs(["Set limit", "View all", "Delete"])

    spend_data = get_all_spend()
    all_limits = get_all_limits()

    with tab1:
        st.subheader("Set limit")
        scope_type = st.selectbox("Scope", ["🔐 Group", "👤 User"])
        scope_payload = None
        target_display = ""

        if scope_type.startswith("🔐"):
            group_name = st.text_input("Group name (the Cognito group, such as team-a)", value="team-a")
            if group_name.strip():
                scope_payload = {"type": "rbac_group", "rbac_group_id": group_name.strip()}
                target_display = group_name.strip()
        else:
            # Users who have used the gateway are listed. Anyone else: paste the Cognito ID
            # from README section 5.2.
            known = {f"{v['name']} ({v['email']})": uid for uid, v in spend_data.items()}
            choice = st.selectbox("User (from recent usage)", ["— paste an ID below —"] + list(known.keys()))
            manual = st.text_input("Or the user's Cognito ID (sub)", value="")
            if choice != "— paste an ID below —":
                user_id = known[choice]
                target_display = choice
            else:
                user_id = manual.strip()
                target_display = user_id
            if user_id:
                scope_payload = {"type": "user", "user_id": user_id}

        if not scope_payload:
            st.warning("Choose a group or a user first.")

        st.divider()
        st.write("**Set limits per period** (tick each period you want):")
        lcols = st.columns(3)
        period_enabled = {}
        period_amounts = {}
        defaults = {"daily": 10.0, "weekly": 50.0, "monthly": 200.0}
        for pi, period in enumerate(PERIODS):
            with lcols[pi]:
                st.markdown(f"**{period_emoji(period)} {period.capitalize()}**")
                period_enabled[period] = st.checkbox("Enable", value=(period == "monthly"), key=f"en_{period}")
                period_amounts[period] = st.number_input(
                    "Cap ($)", min_value=0.0, step=5.0, value=defaults[period],
                    key=f"la_{period}", disabled=not period_enabled[period])
                st.caption(period_reset_info(period))

        if st.button("💾 Set enabled limits", type="primary", disabled=not scope_payload):
            ok = 0
            for period in PERIODS:
                if period_enabled[period]:
                    result = gw_post("/v1/organizations/spend_limits", {
                        "scope": scope_payload,
                        "amount": dollars_to_cents_str(period_amounts[period]),
                        "period": period,
                    })
                    if "error" in result:
                        st.error(f"❌ {period}: {gw_error_text(result)}")
                    else:
                        ok += 1
            if ok:
                st.success(f"✅ {ok} limit(s) set for {md(target_display)}.")
                st.rerun()

        st.divider()
        st.write("**⚡ Quick actions**")
        qcols = st.columns(2)
        with qcols[0]:
            if st.button("🚫 Block (set $0 for all periods)", disabled=not scope_payload):
                failed = []
                for period in PERIODS:
                    result = gw_post("/v1/organizations/spend_limits", {
                        "scope": scope_payload, "amount": "0", "period": period})
                    if "error" in result:
                        failed.append(period)
                if failed:
                    st.error(f"❌ Could not block: {', '.join(failed)}")
                else:
                    st.success(f"✅ Blocked {md(target_display)} ($0 for all periods).")
                    st.rerun()
        with qcols[1]:
            if st.button("♾️ Remove all limits for this scope", disabled=not scope_payload):
                failed = []
                for lim in all_limits:
                    if same_scope(lim.get("scope", {}), scope_payload):
                        if "error" in gw_delete(f"/v1/organizations/spend_limits/{lim['id']}"):
                            failed.append(lim["id"])
                if failed:
                    st.error(f"❌ Could not remove: {', '.join(failed)}")
                else:
                    st.success(f"✅ Limits removed for {md(target_display)}.")
                    st.rerun()

    with tab2:
        st.subheader("All active limits")
        if st.button("🔄 Refresh"):
            st.rerun()
        non_org_limits = [l for l in all_limits if l.get("scope", {}).get("type") != "organization"]
        if non_org_limits:
            by_scope = {}
            for lim in non_org_limits:
                scope = lim.get("scope", {})
                target = scope.get("user_id") or scope.get("rbac_group_id") or "unknown"
                key = f"{scope.get('type')}:{target}"
                entry = by_scope.setdefault(key, {"type": scope.get("type"), "target": target, "periods": {}})
                entry["periods"][lim.get("period")] = lim.get("amount")
            for entry in by_scope.values():
                icon = "🔐" if entry["type"] == "rbac_group" else "👤"
                name = display_name(entry["target"], spend_data) if entry["type"] == "user" else entry["target"]
                periods = " | ".join(f"{period_emoji(p)} {p}: {cents_to_display(a)}"
                                     for p, a in sorted(entry["periods"].items()))
                st.write(f"{icon} **{md(name)}** — {periods}")
                st.divider()
        else:
            st.info("No limits set yet.")

    with tab3:
        st.subheader("Delete limit")
        non_org_limits = [l for l in all_limits if l.get("scope", {}).get("type") != "organization"]
        if non_org_limits:
            labels = {}
            for lim in non_org_limits:
                scope = lim.get("scope", {})
                target = scope.get("user_id") or scope.get("rbac_group_id") or "unknown"
                name = display_name(target, spend_data) if scope.get("type") == "user" else target
                labels[f"{scope.get('type')} → {name} "
                       f"({cents_to_display(lim.get('amount'))}/{lim.get('period')})"] = lim["id"]
            chosen = st.selectbox("Limit to delete", list(labels.keys()))
            if st.button("🗑️ Delete"):
                result = gw_delete(f"/v1/organizations/spend_limits/{labels[chosen]}")
                if "error" in result:
                    st.error(f"Failed: {gw_error_text(result)}")
                else:
                    st.success("✅ Deleted.")
                    st.rerun()
        else:
            st.info("No limits to delete.")

# ============================================================
# PAGE 3: AUDIT LOG
# ============================================================
elif page == "📋 Audit Log":
    st.header("Audit Log")
    st.caption("Limit changes recorded by the gateway, newest first.")
    limit = st.number_input("Show last N entries", value=50, min_value=10, max_value=500)
    entries = get_audit_entries(int(limit))
    if entries:
        for entry in entries:
            when = str(entry.get("created_at") or entry.get("timestamp") or "")[:19].replace("T", " ")
            action = entry.get("action", "")
            st.write(f"`{md(when)}` **{md(action)}**")
            with st.expander("Details"):
                st.json(entry)
    else:
        st.info("No audit entries yet.")
EOF
wc -l app.py
```

**You should see.** A line count of about 516.

**20.2 — Write the requirements.** Every package is pinned with a hash, including the ones Streamlit installs itself. Pip then refuses any file whose hash differs, so a changed or tampered package fails the build instead of being installed. The direct packages are Streamlit 1.67.0, Requests 2.34.2, Pillow 13.0.0 and Authlib 1.9.10. Pillow 13.0.0 is pinned because older releases have published advisories. Authlib handles the Cognito sign-in (OpenID Connect). It is a widely used, actively released library under the BSD license. The list was resolved for Linux on x86_64 and arm64 with Python 3.12, and audited with `pip-audit`.

```bash
cat > requirements.txt <<'EOF'
# This file was autogenerated by uv via the following command:
#    uv pip compile requirements.in --constraint requirements.txt --universal --python-version 3.12 --generate-hashes -o requirements.new.txt
altair==6.3.0 \
    --hash=sha256:7defb6ca730676dfc99a299768e2769f51585fcb3dc960ea71aacc368929d65e \
    --hash=sha256:fa632121aca6d0fcb198a3d8a9f7d937fa5b7518ec947951cfffb44e736d97c8
    # via
    #   -c requirements.txt
    #   streamlit
anyio==4.16.0 \
    --hash=sha256:59bb03251907983d1603d27c3087ddb1e93299ea2163adcdba37899a4fb12ffb \
    --hash=sha256:c66ae634e0b8228396b801741beb3294326d4b6102f7bba4041c0dfb58c29026
    # via
    #   -c requirements.txt
    #   starlette
    #   streamlit
attrs==26.1.0 \
    --hash=sha256:c647aa4a12dfbad9333ca4e71fe62ddc36f4e63b2d260a37a8b83d2f043ac309 \
    --hash=sha256:d03ceb89cb322a8fd706d4fb91940737b6642aa36998fe130a9bc96c985eff32
    # via
    #   -c requirements.txt
    #   jsonschema
    #   referencing
authlib==1.9.10 \
    --hash=sha256:c62d10e1b23945c6d4c578a16170bfefe4879bd23d4be62edea494993dce70aa \
    --hash=sha256:f7453c4a3f5975f94cc55223c4d48ff9c7d8d3b4e3d727ed2549edaeb9b85d50
    # via -r requirements.in
certifi==2026.11.20 \
    --hash=sha256:7422df25243767b9877031a2248cb14d09ddac9beee846f4cef3d5c9191d488f \
    --hash=sha256:af1cb240a8133f105aa52684a3a3258339d7f2fd0bd4e2812698ff5cf5588c4e
    # via
    #   -c requirements.txt
    #   requests
cffi==2.1.1 ; platform_python_implementation != 'PyPy' \
    --hash=sha256:046bfc24911b37851ee1b51aab8bffe713d89c68c6a057b09484ce9fd5f69b4e \
    --hash=sha256:06c72bb76605a4b0cd0aad6930b69d4baf7dd5d806cfc409b824191099700e66 \
    --hash=sha256:0beceaabe56af686895136a2de78db54ecd8e4046b236b8fd6d6cb61389e9bf2 \
    --hash=sha256:154852545011f779917b11c78db2358d095da62a9a172b78ad0a583ee5adc0d0 \
    --hash=sha256:194cffa889098ced9976c3fc6340305e43f6303657d298da55366907c05c22d6 \
    --hash=sha256:19ee6127ee34de7d83ce3d371ebc5ed91addbdcc39f9ab15ce4eb35a4e534971 \
    --hash=sha256:1a18a57b58cfb21fc28d72e876acf10eaed67a1ed96226f92af4df681d571c4c \
    --hash=sha256:1aa5645c30469b09530c4ebca77ebf8f17618293c58f8549cb1a543a50236e7d \
    --hash=sha256:1dea0e4d7d4f11f619fe8c1d76caf49e24405b4b5743c0e3be16a500ecd930c9 \
    --hash=sha256:208f941bb9d18e768138677f0a6d2ce01f590df56043dda1df1535ac57c88517 \
    --hash=sha256:210019b6c7cf07f081b4c54635c8cf744377001350e29cc0f81c4377b4797735 \
    --hash=sha256:246fa40ce8645a614ff682e0b70f37134e460eaf93a775e0cbe3cca585a67a80 \
    --hash=sha256:25792eac27877609e7bb06d42ff88278a6624fff2ba9bbb523c09616b117e80f \
    --hash=sha256:27350daa11d4f10c540e6e89dada4c54feb7256ad03e9a4dc075ebad7ba360d1 \
    --hash=sha256:28907ab9bfb6aa13184cfc17c6b8e1023c5ab6fd7076d8c20a35e59fe04f8f29 \
    --hash=sha256:2ae64be792b8966f2c69538199728b290e34726562896df1e5dc8ffd8d8188e8 \
    --hash=sha256:31348097ff5bbe827ccc41795d4dd099d9f0625e7def00ee653c137a490c2a6c \
    --hash=sha256:3143d81e29e1e20a9ce10901ec369012947876596f75a222235965f2b7ae832e \
    --hash=sha256:3222ba5d678f80a030e6afbcc33dc1ae5cb45facabb61cee2c7016b8432fde48 \
    --hash=sha256:3311ed60d36f83378794e1009ac6258bafbf81f7888b4caa7b35a521e3f95813 \
    --hash=sha256:334644fbac4eff73d985a17a91226df55d0f394160c4cfb880e084c8f7161cac \
    --hash=sha256:34e261f78cb6ceaaa36f42f2613f4380d94d9c759a9c73c769ee6e0247364632 \
    --hash=sha256:363e05fa78e15116c3c32c210ee36884fd6b9afa6d440e47112c3bd511d64cb6 \
    --hash=sha256:398aff33cee2767e3e781d2554c54bd0dff386bb437581e0d8011fde1a942ec1 \
    --hash=sha256:3d22a20b1fb1632cc72c22f95f7b0d2961c3e1c235f245ba4c606c4771035659 \
    --hash=sha256:42a494cee34437f05546455144f2b5d9ac09b1face62bcfce597d2e521066688 \
    --hash=sha256:42e2f76b9455f5a9a844f770bf3e200ed3da0e15f5df3db9c31fe80b04b3d004 \
    --hash=sha256:42f6930c31dc7f50732c9ae793c2786c7b6b044195967bbdde40bb9be81c4cc0 \
    --hash=sha256:456a61fa52d579ebf9df2e9552ead5129855dbaff6c1e5a9b1bc408809bdc062 \
    --hash=sha256:471cee653ae88de62096552e6d24ccb4a5adb8c8c9f10b5054d0122c15bf2779 \
    --hash=sha256:49cbc70e6542d4ccccb936558d1064a8012541e78f821f955cff24e357776c94 \
    --hash=sha256:4a7c934f7360e8cd64fe9efadcbd10c7c6364f531e432b9a4bf5ccbc9e0e8b50 \
    --hash=sha256:4be96343e422f2dfcd12ab5c9f5aebe03f82f737c6bffeca6830b3875cb44aab \
    --hash=sha256:4f42141fc14250de6dde5ee7ea4432be017252d91f19c5ad043c084cea629cac \
    --hash=sha256:507a24c282e0f42f8ed737cf048572cbf580468da5555764a8331735e9c736b6 \
    --hash=sha256:51b31d1c98274844cfd7838ce00bfc27c7423a4dc00fc0772fc3331c2cc90676 \
    --hash=sha256:58acb8ab8e295e6c5ea12f888cbb13cf21511ef2a3303a23f4325c29d17fe5c1 \
    --hash=sha256:5a59cc1c4442bc3d5c703bf720b51138d0bfc173618807c9ee2490a7541dd3d9 \
    --hash=sha256:5bb4e7ea95dcd6a014a6fef62e62467d67d8e582326443f3d68e71d6320a9fcf \
    --hash=sha256:5c58fe613dc5e5336357eff555824a314d8e43282600435c8d1cb6a7a2fedd13 \
    --hash=sha256:5e7cecbaadb83884793e05828cee59b210b24583b9c7425d0ba6a754fe22eb4e \
    --hash=sha256:616f097f2fe415bc92a247f02e11f634e1f9e9a83d327e3c915c15089c87869e \
    --hash=sha256:63bbfd5ded17c4840ac07cd8f1c21ba9d9708141f840b324f422f41b207e3973 \
    --hash=sha256:64faea20f4e2613363a1a9b9c7dd73058f3ecd00133a511e72ad7c511658f527 \
    --hash=sha256:661c298b4821edebead0c91edd2b00374d67ad7c5a1f7a91d4442633b79d6a72 \
    --hash=sha256:68e62fe11f30d5ca8289242866f0a5291402d8529ca2178ab8afc5c9694ae890 \
    --hash=sha256:6a8dddef476fab96d066d578fc88526767b836ab5ab21754e1d5bf3879c31c7c \
    --hash=sha256:6e192623c49c94421616a5778fba35cf0d5a8d000650c1967ef4448ee5cdd990 \
    --hash=sha256:7225e4514edb64eb6740324353e0da0711954fd8d7da4576755b1c6e09b697cd \
    --hash=sha256:75f80557d1389eddbd0de2681f6a390a0c5338c31ddaa821381c203fc3fd50d9 \
    --hash=sha256:770de9db11e84213beec501cfcaa013b019820ca881e03344dea5844f7876d94 \
    --hash=sha256:7750c6449dff7864bb9bb27ddfb0267756189201a3afc911d82b3caacd70dfc3 \
    --hash=sha256:7bde5e4cc5c10140859842b9d383af292b22639a4dffb725314baf45968cef80 \
    --hash=sha256:7ce713ace7c0e4520535b42b77eaa742c16dab813978064913e5a3cf82973b41 \
    --hash=sha256:7da0c5eff80f0197f3b3d1232ec5a682a9325f4ae9016a78f5f5ca35f9ced1f5 \
    --hash=sha256:7dbb61fe3a7699468030f71bbe5f8a0e326a151daa91beb11a6fc1f980c55e1c \
    --hash=sha256:811bd1e21d32de12efca32393a0ab3f5133b54fce9bd44b8bd77ab07da14bf6a \
    --hash=sha256:8ef53b2de9bcb9197d31854256575d59dbac0cba72ac627bb291ef5eceb74be4 \
    --hash=sha256:937c0052c05a31ca1daf18de3158eed4dbfcb9cc107adbea227728d647be701e \
    --hash=sha256:9d2055050ea716bd38b7f7f1579c275386646b4894c155a3e2f3cd62ed41b7c6 \
    --hash=sha256:9f8d177621de5cb38ee3e731eda45d421db093ec0739f46a5594babda7987a98 \
    --hash=sha256:a2d7755bef5a12ed488f4ef1f1b69ee9191d7396083b755a5d2295f6edb4768b \
    --hash=sha256:a48d62ab9d6f4f98c983223a547af44be6ca3691074c31cecced6facd3ba2dc1 \
    --hash=sha256:a4f00aa42f75d6e4595e8866e748cc1705adc0cddfeb2ca86d0d03993d63ba03 \
    --hash=sha256:a6e721d4b0e45d5b65e87534470e67b18dcd092c83f68fba09f152b9cbc061af \
    --hash=sha256:a730a083190634c65cca36ba5f489531576ebd79bcd5c8e172130f6453127231 \
    --hash=sha256:a931079504ecc49efed7744c476a5c343a92fabf66dec2db95edb1b2fdc770e2 \
    --hash=sha256:aa9511c62d14da7aacc9b4bf51f3f697a621e83b2d6919008243c3aad168eea3 \
    --hash=sha256:ab36d55f9ed2d067327667c2fea18dda018eb628dd6347aa01dda6cf1f5d3836 \
    --hash=sha256:ad2c86c495b899d862ea0f4b42891b8713a3bd45dd4105c7fd51c2a72f39f3a5 \
    --hash=sha256:aeae0e330c9f6acd681f647d46cefd30c29f93e3392882e792e82080c9691399 \
    --hash=sha256:b0431303acaea1089ad4b3e9ce4e6518193def1118d4073ca848635ee4ea2e96 \
    --hash=sha256:b5bdfd1c873d4e093aabc0ca84c4ca6dbc4f752afb5c86f146d9742580c9da2e \
    --hash=sha256:baed1e86cc735622097354b9d1281406caf42ff42a886d29faa8e8d1630333be \
    --hash=sha256:c1453022f490d2459a11819d83ad1d586e9ff65a12ac3e705ffebd46d3685dcf \
    --hash=sha256:c26608d2222fb1e94487e4a387d85f13eb55d5ed725cb25a0c589ac4ee60e7bc \
    --hash=sha256:c7659f22557c5a0bc4855cd635f55edec690cc008a40768527762cb9fb263455 \
    --hash=sha256:c8c69575568085ba0b1b10c0249d779a214aea6f6522e949a0fc9fb0fcb449d0 \
    --hash=sha256:c8d2c9fd1f2d16f780d15127abb050d13d1a76c03a4bd87d7e4980e45e511e12 \
    --hash=sha256:ca82be1a1d406ecfe1d25dc16cb33488e5a16bf4438c9fb590484ea29d92478b \
    --hash=sha256:cc572dace3f60ef98d7b12ff411d20f5362feb31a0439eab0085bbfd349982d7 \
    --hash=sha256:d18e5ac0f2f03f4f518d3e23db0f0cad7faa1da8620e9c09461d443bbf6e6692 \
    --hash=sha256:d28630f5854ab07ab1fd4aba756de52326c82e6be15d414b12793f1975048b54 \
    --hash=sha256:d9c275eaacd24aa73f94ffd6de08fc3f932424d8b6c376f4bed7cde376fe7bc3 \
    --hash=sha256:da0e573f9f97159390c89d9f1a9e41908b66d408cc5b58d08cf3847d844c531b \
    --hash=sha256:dd31f52ea1086513bb9df30f8fcee9b8918323ae067a3d5b78bc826a000712be \
    --hash=sha256:dddad92b554513a31f272570678ba307fb9f618f05e3d4a5eacafff9eae03e1d \
    --hash=sha256:df423d40ee8654634421812bc3b196da3f9bd7d32929da813f8394c4348a5358 \
    --hash=sha256:df913725b79db7bcf03448f36b7bf8815363417d5b58deecf9305e3e30f0f21a \
    --hash=sha256:e0bcb7e0f677f543555d2adff3bf19c05f66cdb4796e5ff602442ab2fe3c4ef7 \
    --hash=sha256:e2d65b31f36619cda3999b78b2aa9632e76b78448e7a56fc4240824200e7c4fc \
    --hash=sha256:e6e8cff14d6fb0be70a09c0bdc58096f501952d04624ebf867e0e56da2df8960 \
    --hash=sha256:f16c709686a78c727bbbf059f92b0bf41c6fc60deec706d2dc19f529175a6125 \
    --hash=sha256:f24fb43132a4c6b4cb4eb029492919b2db645be6808d738f244fd146c03c32cb \
    --hash=sha256:f53e442b08449d42821fa4a4fba000095af9f62742a500f978a9f557ec44339a \
    --hash=sha256:f5cfbc5fe74540d335175b656c725d74d90e3730c626d92575eea35029d9afaa \
    --hash=sha256:f81b3b8f3d4e343550fa4baa0e479bba9f2d29ce9c2e9b51d1ce1718d7442fcf \
    --hash=sha256:f8ec5e643a9a937f64e1999eb9f75d072263751912dc5cd06d3c85f8f44be7c3 \
    --hash=sha256:fb92203a88b3d3053034db775110081c49d28be6551923805e039924093761e4 \
    --hash=sha256:fcd22650c908d7b7da162bbfaab594a1227a15d1643a98c68b122ac642fa2264
    # via cryptography
charset-normalizer==3.5.3 \
    --hash=sha256:00edb7682962c596f774bfa126e6b6f885b7af2319f448d327591c284a482de8 \
    --hash=sha256:01b35bec964b92b89bdf94adf931d2e80a15f1c7b93bf850b4430cca23f7a2a2 \
    --hash=sha256:020cabbb90926b2d8b022a5e057ab349f28844b61f34117323fc08c2971915e3 \
    --hash=sha256:02b1abf64742b2d0782172cd2542616e462c201c829c23aff833390babe2967f \
    --hash=sha256:06d07272f70d9880fba32d4876e966ae4dc9961134bc989066a0901509dfd8cf \
    --hash=sha256:0810592b80dc5a97f8103443460264b588f31c6baa8a20abae7c683435d8117a \
    --hash=sha256:085a5d1f49eaf96596d79494fcab18d9a32db6e345da15d6debfc90110b20679 \
    --hash=sha256:09833ba78c91f0d1fd06387c69dae9f079428b77ea05eaaf1553eecead31fb68 \
    --hash=sha256:0b3fc6f7dd9db4a7782e65dc98eb80b2a91a854cf54a03dd93649be2f7ca638d \
    --hash=sha256:0c0fe07631dce6dae788a59c20ed927adc6feeb2d9ed440747eb367d89822a45 \
    --hash=sha256:0ca25f1b1167e9fb94d93d3708df0b631de241bf8440947b0cb9f8c4cb66fed0 \
    --hash=sha256:0ca2da4a505fae7ef95922f8d48235b2e49ff8f10f4edcc0481e5f6526ba3841 \
    --hash=sha256:0cf4cb8d75090a8da3bd30c0963b2c6c6114e791c6fc060c3cef8971497b1f04 \
    --hash=sha256:106b9d0438e2ff0a0e8ebd869273fcb3640af28323bba8651c714c57efb38e51 \
    --hash=sha256:11ad35a0b856ad8bbd0c9e900c069461a4661694714aa17b6e6e2e8621e1c373 \
    --hash=sha256:139aeb8ca63946dc79364c37f2c9cfe5c1b7f3882f2c47484d0e54bf14b921b0 \
    --hash=sha256:1714ff1ba001da5241a585fbd17a7742a61ad34efb4be8404aca5679f51e53ea \
    --hash=sha256:183aee7e84789391e547ec1609f8269332b9b123d21e97f7ef79eaa474c47e08 \
    --hash=sha256:1a34385837db59d5de814c9f1e0f4157b571f9ce0eabdaeace410aa93bf5df62 \
    --hash=sha256:1b2704f4651539eab50ba104a975b96c3cd5246011aa0755d2dd71ac12546644 \
    --hash=sha256:2246873913d7db43ed5a3d98ace398b989b2ae20b77c8d761a7bef5fdb9bed42 \
    --hash=sha256:249bf0b6f43985c33c83adbbab0ca71246ec24c82d960fa00c4ddb2cfed25db9 \
    --hash=sha256:256b434b2860ef9da1cb6a5fd4ebb5d600936668e50e2035858948b96b068ecd \
    --hash=sha256:26c6ad87bb79628954b52f8f7b9e18ab5cd9667546712ded9689fb7677e630d6 \
    --hash=sha256:277b72183b96879887f0c3aa0bdac1fee08a6c7e67bad53145c4fd416d99dfd3 \
    --hash=sha256:28ba8e6361e0f319641707484994096ceb77e05c29eaad2919756218c0c89001 \
    --hash=sha256:28d954a437bfa5fcdfe7ad8902cf4347a8486f34a86c5f39003bc1288eb67d72 \
    --hash=sha256:2978c799237eb66619d8951d2ab7efd317414cb6682160e05614ce1c8b5c905f \
    --hash=sha256:29ac44f5878142128ffe4fa7e041ddc4cc5fafe43983245b9a141908c40b515d \
    --hash=sha256:2a6f937e0b70133d1f826d0a253331b6fe1a4c874808cc12e16f2fb8177042f4 \
    --hash=sha256:2b7797a5b0cb197f118fd13b41c14c5a3c38dd625a87c1da58a3066cf53254fd \
    --hash=sha256:2c4e0050b732ee3dca3676a5f5cf7fbd0c131761c194f1bb1d24c055fad071cf \
    --hash=sha256:2e7fbd98443f28a5ed8004f0b058edcc4720a3d344adf007c0b7f1adbff2f59f \
    --hash=sha256:2f2d973d3c79fbd1066d63d1bafb2ade66934c0840ed149f6fac13c3fdf80793 \
    --hash=sha256:323d5cf6df3ea724afcc3bfb07c73be06d2e8200a8b6b37979a300ae1e7836d0 \
    --hash=sha256:326a7a0e3715c3ac24c21e7a3b831d6799cc795bff260aa49c23b69025852f99 \
    --hash=sha256:34054580168b04e90e6c7c0f6c80173fa2d4f72c4db91c9095598454f96d6389 \
    --hash=sha256:366f5efe95a6149ecbcebf779c2594a6a4ff6fc116402826c72ed0eccd6aabe9 \
    --hash=sha256:390ef7c7e018c0abb8c0ec2d28ee137567ff50c3706facf6d115cac832ac993b \
    --hash=sha256:39229c222445415db07a0be4dff8ad1addc3126644d7aa72d73f1575b637d69e \
    --hash=sha256:396fdf2d4367674531a7c8d54ecabbc8e5131e3a1a06270285eb99f3140143df \
    --hash=sha256:39e019884c8f857393df954d35f42bf99c5ab85af226fe74d1410188c6fec31f \
    --hash=sha256:3ce4e4587e451ebc7d9899a7a1f539ea30a3c712d7bc8e0d256923c697fd5dcc \
    --hash=sha256:3e8da696ef1935a019c10ec16555a062183ddf6d5901e296edeca4b2a8f84e1d \
    --hash=sha256:40b2ba91f0851aa864994b3c7022e4d96d09026717e6a72e44410d6fb3a74a13 \
    --hash=sha256:45aa4ccf5a6caba138dd0f8bf36fa3e26654585d534881b62ce5e4fea2487772 \
    --hash=sha256:4831fb33e98e92140fa17d4d673a9f49f9c0ddd056115b722858793e4b86b0c5 \
    --hash=sha256:48f7c7f537246bb3af2b3139f44716a30b21e78c2fd1cff0f3e392fbd55d8044 \
    --hash=sha256:499e4bbeb1e79b14756311a1d12cb88112f244423e152d80981d9bcaff3279fa \
    --hash=sha256:4a991dbd7aec868fe10802b02bddbf898173a47ba236f2d6afb4ab1f98243534 \
    --hash=sha256:4ff5e27478681ef1b13b036baaf9beaf9b4c6990e903c752ad3b8764692c6d6c \
    --hash=sha256:56405211fa124c393eea14b3aeacf5b90de72b1f69b0a60c9bc40b01dfe71a42 \
    --hash=sha256:581d6e7df9b58d34147e21efde42a480b5087fe54f31e42550c26321566ba1e4 \
    --hash=sha256:5970d148182b6b7c22b8290a81f02fb521c4e7aee6747743b3e645db58d5001a \
    --hash=sha256:5f86753952f7de3abc7ce871f8239ce4e0d32a91c84d22f3a667e669907c3897 \
    --hash=sha256:6118055f4ad0d94e016eadbb86caed9caf2c9033631ed70964ba631c1336984f \
    --hash=sha256:61e32fdbf56f4cd25a1efa451c8b5fe886fc5e00143ccaacafdf21f301fad059 \
    --hash=sha256:61f3258f700412c68fde407e7c749ed6930e795ea8f5ead9a40afddefbec12c4 \
    --hash=sha256:6423accb6ecd1456bf824bbac98ba919398523a69ee5f1680dd1da88769de866 \
    --hash=sha256:643724071b01cc0369026e259850791212cc187c6031d0e930abcd253f128e0c \
    --hash=sha256:656b9744bac4493561d28b56d7d646afd7a8471254ef7004d849aa8368020037 \
    --hash=sha256:6651fecdac146ecfa52700e02a5fa3b3677bddf5fced4983b43e904244de3f6a \
    --hash=sha256:67bb767a8de7a2b1164c74fdbe5cdc32b9c15d7142efd9a6dc77ff63da94e846 \
    --hash=sha256:6b702d36c565f6c650f4b479488f475b2982132ab8d0840d42b1442462c21056 \
    --hash=sha256:6bfbbb9414dd0f5b81c259deb7e50b4b44e65e05879eee482351bdabed49d7f4 \
    --hash=sha256:6c80b4e83e2fbddd25fe27804cdfc45ef71bb387522caa575af42118d72dc970 \
    --hash=sha256:6c8abe7d59bbc891e5080b8b142c36db93154f840c4baf7c83ad6273a1a15397 \
    --hash=sha256:6dde7edd9ba5005389bc7c0ab461411f281dbacb2b06e52bd23592eba42bb503 \
    --hash=sha256:6eea31136fd924ecbb4e7c4f3df4b18230409629a22b3896f38a6754d5857794 \
    --hash=sha256:70f65dd0c2ed79ea2d9776096e9c7d25e398c2c03eb31877753598d201d91784 \
    --hash=sha256:73b4ddf1230df56c9e7017a16e3f5171b6ef0e4ff554a418a370d7ac7245bd84 \
    --hash=sha256:747e83d415939612284afdc99f15295382639c0d3fc69a73aeb84b380d1f4af3 \
    --hash=sha256:7a7e5bb8974842ad747d4a2b9fb928f84c3cdbe2c2fd7e405197fc1a1badaeaa \
    --hash=sha256:7c313b46730b4a68bb31450973467313b2c496fefa42ae316b86c186cba74613 \
    --hash=sha256:7fd816f466883dcaac196ac77271d0292eee4a81f4db1191b95d15328f335937 \
    --hash=sha256:7fdd11094a0b07bce306b359fa7311c71d93466d967b3b345f2e9f03d8b2c959 \
    --hash=sha256:806e72ebaeef54d7faa03414be9e8409eb3dcae49fba089d62063a60c0b5a4e5 \
    --hash=sha256:81132eaffa984f0a399233df4cd383caad18e8cadc6c24c568cf9324732a9768 \
    --hash=sha256:8231365b03b702b516aad35c9515694177ac31c9dc6240326f07308a4c45c708 \
    --hash=sha256:826d82356907350f345cf0aa744d43a69ac7948bd60f460f997cde86928beadf \
    --hash=sha256:84356c7b7ddf090e3e4692cb99fc820e6189b5f6662ca7e8589f41095cc8efca \
    --hash=sha256:87d5a237d6531c654e7b9b319be9ba7e368665c466e02a03cfd4d3d77730782e \
    --hash=sha256:87f7d6c595465a25d33fa3d5215a571a98c4cad00ead3ad18ebfb62adb3d3e6e \
    --hash=sha256:885f202d6e4e2298bea9802ffc6d8c7dc45394199a8dd9e1492f05fe32dce311 \
    --hash=sha256:8b969f0309de905101bc3d2471c112e9ccbba711a7590b12d51f372b4163688a \
    --hash=sha256:8baddc6349faf49edae4d1322f12b681b9e86acacd01874457c997437ef4ccaa \
    --hash=sha256:8c4dfcd3269f13dff7f29f9c332d54a4a21f17be818b49e769e111befd4d39e6 \
    --hash=sha256:90b1ff6cb9c7a204a3b79b1b0ed6ac8a1d8fed3b6dc69e50ae5de0f358ee81d4 \
    --hash=sha256:92bf85ecec3ad6374ae50d870bd1deb34de12bc1158b5fd09036d4c435c6f58c \
    --hash=sha256:92ddc32b6a1508ea145f4f7995e00666db454b8fd3e2cae6c2ecbde4f4d44616 \
    --hash=sha256:948fb3649416a70bcdbb267d79c7048e8aa16e989ab9da09f416e67cdd3d6b8c \
    --hash=sha256:94b595e64bc2927f679774de50df340b7828dc1c07c99149ba7c2d0828dd8bf3 \
    --hash=sha256:94c9d5d91c16554f6397b823d9e47181ba100d830ab16b5d720adc229e17b2e2 \
    --hash=sha256:9510da88bdebc903be7844f31523ac8d7b3f63e167db54b6045104a2354afa6a \
    --hash=sha256:96387278c3b17bc1170f80693398d0babac7b41df128ced8e27588a7155d95b2 \
    --hash=sha256:96e268b0cbda016ac519513294fcd17032264085b600abaac58b93049477e132 \
    --hash=sha256:9902e80096a94cf70fb72d12ae40e3b187b40e96fa722873d4d62afcd0333c46 \
    --hash=sha256:9a6b95b1737f9b5942c35676c52db0c302d60fa806efde3fc2d9f54247ecf4be \
    --hash=sha256:9b887e8a7103ae2171dccbab00a4bb2bf1560f5c10c28227e5513bc90a608cad \
    --hash=sha256:9c1bd8321a840729a6b2620774cf4000fafe66c54cac9064972a10c4f607794b \
    --hash=sha256:9eba4613d45b49196af04a5cbadfc5e9379ba94aac85184b72cb1107ad31af0d \
    --hash=sha256:a094178c51530c9ebd1775e72d160af0eac4be244fb06ff1b6f182128c71903c \
    --hash=sha256:a09ca76391f6e17b12d55c1068b4b5f8f6c9b44b432d936075372fa12782292d \
    --hash=sha256:a250888753faa289e2997962fbb17c4960cbdb58575533ca6fceee68c224bdff \
    --hash=sha256:a312fedd182357f2c22f066d17dcd7413b6a205ee3d063d36950e94e3019d3de \
    --hash=sha256:a36bba41dc7fd263417688c4daf95a1091f93e1f6957c0f71ad7798907c5a10c \
    --hash=sha256:a3f4044dd5d2f7b958be6b9903cb432e6a0fd944d673707ca5cab68137d0592c \
    --hash=sha256:a43831574e14423103d69fb1357e76e4f2347041c98e8357ab88ef21812e80d9 \
    --hash=sha256:a491d4afb361aba32d55d7df7ccde766a3aa9a34c002d2c32c2743bf6e77c13c \
    --hash=sha256:a5a7e0326566759f9a7bc44f4b9a179cc40a297e09e759b0bc7c848c06347527 \
    --hash=sha256:a6eba94fc00d899f8d268712772c8dcafc40215aa9b51701a397afc9426e012b \
    --hash=sha256:a8f92cc9080bff47555c79b88e7fb8655438ce3bcf29c5f01ed2ed5efdf174a4 \
    --hash=sha256:aa2476abf8669be493689634bdb79f468a6fe57b005a5126db7e9f61d1954fe2 \
    --hash=sha256:aa8be1f24fbc03a07cfe002b70ba0716effc6b3011fd9e5560ca399d3d0605ad \
    --hash=sha256:aa9390d89822dd06f9920ae3038819cb121643a72f4753b2eee1a79b2f1215f8 \
    --hash=sha256:acaa0e100f39287dc5d13de96e33ba0786f1cdfb5b4ca28918913ab0eec3af72 \
    --hash=sha256:ad1becd776f5a41a4d91cb9ee51778f4fd687ef15e4919779e00a33c6cff6948 \
    --hash=sha256:af217012cfdaf6ea5dc0c538aac29b7bd030eb865056cc60f1d973b982b7917b \
    --hash=sha256:b013417037c931583578639cab2523d5a2efc35a584c192d07f4c909b133f6b0 \
    --hash=sha256:b0aa6b81bc632af7cac7b270c933298cb5ee858506dcf344e0da006667e0c351 \
    --hash=sha256:b30e5496e453ac971bb17f5e096b84fbaae16d09e2613f6148ff528c08a54a0c \
    --hash=sha256:b66a0e045cf859d7418f26a554509b65f21ebb6d90a95152460781939e8264f4 \
    --hash=sha256:b6dad86d938104f9d43404029e5fc8392f82762d171933be4f192a6008bffa53 \
    --hash=sha256:b6ea5bf7e3c39f6e56957d82274ac7cfab469590085883fdbc86e754cde76b11 \
    --hash=sha256:b8fc4fe56992b089d6177021fe6db641321bb2bc2fc7a1abf815c29a80ca2137 \
    --hash=sha256:ba26e4d073a4f7f2594676f2ff20ab80a7f03332b81c3f9964e9e53bf2305329 \
    --hash=sha256:bed05639ae1bc23df7996a4fd13ea5064ddf60dc7dabd754f8badf060daec63f \
    --hash=sha256:c08e06fc69750827d7ccebba63ebc97a85e479cd5c9dbdb80f5e08a77b774fdb \
    --hash=sha256:c39a4fe28a16e8fa667c55c154f62c6c3cd9ca2491cca9f16330dd7360d05b76 \
    --hash=sha256:c437ed8775d201d37206f37d233f547506e3aef60b9711584c65444c686b4905 \
    --hash=sha256:c43d9737c3b85ccd16b1862b1e7aa5c4bf30a6033068403713c0a2bba5bda979 \
    --hash=sha256:c9d1f467d121b33b06865c94ed5ed8388a9ef76f5e1acc1c8a854ac653493f5d \
    --hash=sha256:caefc441edff6070a9f9749ca880a22731a1715d9e74b24304a546eec44bfc16 \
    --hash=sha256:cb18428af7399e0a6f7e3b45f110d57a1a47cf07fd4b3ce50e2366d99a38959a \
    --hash=sha256:cb4c25a9d3410262216b5c7447e51bfd2de0efae0a7640772dc6d2a8741590de \
    --hash=sha256:cbd09b22b340f846671e79e8d832167fac60c1884be4c71fd667211486a3b58e \
    --hash=sha256:cd5422fd4f8a7859846c9289e310dd95c0d1890c31819667942753e510f88f69 \
    --hash=sha256:d12571adb9ceeb9ba0640db46433430062f5f1dec89e39713a2a5a8ce3016c37 \
    --hash=sha256:d1b7a3fe4cf679eb3870b91b86b8ce12cacd5cf4d74bc114864a5cd65319ddac \
    --hash=sha256:d313494077f849d8199f36166947785da1eeb36335fda15fde2e8f801ef271b6 \
    --hash=sha256:d3c9d5284d64f4c1015d95b751577b260fd6d14e3f8edf21710f4436e7ac4c49 \
    --hash=sha256:d4e7ecaa25f0dae672ac783c2e5aa9054a62e011749d64ff47b887af360a3e82 \
    --hash=sha256:d57f1b6affc3581fbf0bc6d783cc60e7c9957adfd9c7b89f8a9f3573ad1cd49a \
    --hash=sha256:d8f85e019c9f08ec134648a378ddd3f6f073c1e4b5ce9bdacd9a9e7b60749cd2 \
    --hash=sha256:d93403a13c8f6f2d027185d90ab695e81d95e3ebd000f0078e201a1c3159d4d1 \
    --hash=sha256:da606e3015dbd4b9a31c0468898a0c4c998846197ddfda78308821dc8c9e9be3 \
    --hash=sha256:db2eedef732424346f98d0aba5c6ad688b648bc79847f4cc70dfca830130b1e6 \
    --hash=sha256:dbdd407104ebf2360464ce02c7933c6ffac58bd5b64cdf6ef7dc0e787e782aaf \
    --hash=sha256:ddea089587432e3df6771a4a405ef249cc9727f7becb1de3f00ab571b2432002 \
    --hash=sha256:dfbde696fb427301ec40cd82b8eec0b528e44c6af8239f33ede2b2552d9a085a \
    --hash=sha256:e1cdbde56f9fa6d426b78941c381e2ba160c1214809baa47e02c1d0d8881d598 \
    --hash=sha256:e282983b8def5ada758fa1f18bf9060bb8ce6cdd73be32f62a2de59820d3286d \
    --hash=sha256:e34f591669498a03cd70993b0a79b9f0ef40c4e6f8232466bac33c42f0c15742 \
    --hash=sha256:e405cce4170de1fe520d9a92de9d7ececc23dfcf6888c62ab608a21be50838eb \
    --hash=sha256:e4a0f2adf29a69dd8fe58e42bb191f3c87067b05fcc63279983e8c9ce5092abd \
    --hash=sha256:e4f85c34f9be32ec5568a0668fb8bc029d3e729285fb8fccc38695e185379a9b \
    --hash=sha256:e5e4785d8a0adeadfbdf75f4efc357911842674651cbafd7e97f69b11ec3cbc6 \
    --hash=sha256:e86a27ab632d2e888c22b79263864eaff8b7dea9e87328a9bb0ea04eff24786f \
    --hash=sha256:ea880ae1a692ae694c11bca7be74864614ff1a58bdfff4605f36d1956b4b1588 \
    --hash=sha256:ee9de080e8d6221bbe4ba2667367b1cee0f47a53f60ffc5e431b698cd2f2b214 \
    --hash=sha256:ef8b925f2b331a1f17d6fb32625e09fd571cf41844f578379f934dab0067cf0d \
    --hash=sha256:f06e257ee0cc85a7e4ec44f171ae2595fd901c34212f3c9e7ab8fd8621401e99 \
    --hash=sha256:f1214052966421a88ed526ba93e4463b39346862fa4721be5306434b33dae795 \
    --hash=sha256:f160f03e15bd1e3c35db9bfc20c42ff83155d37f9b0c79806cb10051ca725f13 \
    --hash=sha256:f1b357340e4cd29011683bd81226175611ad835fec22e5b7df83b96701571226 \
    --hash=sha256:f39290a0c2e3f4196563189bb45e6ef5d5badf50864e1bfaafa9003f0595573f \
    --hash=sha256:f5a5c311e5de6954c36230a37863b5ca58ce232589bd637ad2881c4056897b12 \
    --hash=sha256:f7a841170fde40b0e1345884bee09ceca7db49a9291fa340089bec66a366c243 \
    --hash=sha256:f7fb9a3275f1a1528e542a0f5a3d2c89fcaf68e797fc5c6530434cbd92a852c4 \
    --hash=sha256:fc540d1618c5638fcf5aea97060cf011467918b010bf682a84ecc0c9474e6cd0 \
    --hash=sha256:fcb17f1d40c38912a2cdb56ea47aadac3527cd0b06fe24f3a0c4896febbea063 \
    --hash=sha256:fd0341b9dea133d187d7c5a2cd7e21ae6449a7b68ea8c2454f9cf77def11ec1b
    # via
    #   -c requirements.txt
    #   requests
click==8.5.1 \
    --hash=sha256:8bb5376d2006950386f8c6427613334a2acadc5f559cb80e638d00b4df957e37 \
    --hash=sha256:9bbfada76703fd1d784b83eea012e3e8c6a001a876543ef104fa56aaaeb072b4
    # via
    #   -c requirements.txt
    #   streamlit
    #   uvicorn
cryptography==50.0.2 \
    --hash=sha256:0ddc924c04591c2811ca024d62ecad4f7f6f08af8939c211438f48a16bd23602 \
    --hash=sha256:0ec5f09541743261e66e291b4a0cbf0fb2997aeaab6d9e9c740b9dba1b58d1c2 \
    --hash=sha256:0ecbc5652bdb6fc9eaf89a7d196e20941adfe812f43bc4ca05d9150496821047 \
    --hash=sha256:1981f1db4630889b9ef7803fadef12b056f428cb6b85c27ba57b774793b6093c \
    --hash=sha256:1ba34f04897fcdaa73f74145c25f3ec146fbd56593853e88adc2e811303c5f42 \
    --hash=sha256:241449bf940a5d27309bd317e6f9a2af6932113818bb2b8f5c59ddc7ef16da18 \
    --hash=sha256:25784ce8b9621c90c643efb9e1e2162ab3b0224cae446ad5e70e7fcb1ce18b51 \
    --hash=sha256:3dc4fd8058cea1644971207d530e1a03a184a805ffc8ebdddf0599d78a331b81 \
    --hash=sha256:4061c0079120205fb760c58acab6443e217307dcf05e3702cf970e0689972856 \
    --hash=sha256:4a20ce1e5cb4284a86692fdcba7cb8754185c6b2e5c56fcef3751cf451d3cdc2 \
    --hash=sha256:4e81d95e5bafc2d6e34e4bed780e53e4d5b9a2f928573428aa4d35fbec1eb0de \
    --hash=sha256:58a0c478eeca76fe5e07993c5a0703def34a6dc6a0cda4f5564639b33112ffe7 \
    --hash=sha256:58ddb5a8e3179d12f19e4ea34d2d32e9d63a4baa142c875c1eb59f41b7243acd \
    --hash=sha256:630ebfea3bf689d075f82316324ff7433dc447fe6bc1bfc76524b74b4a9567d2 \
    --hash=sha256:6f8700550aa1474a91e5dc07049c46f98b423b5b1ddd0483e0b51362eeeaf5be \
    --hash=sha256:78198641e5be9521beea5aa782bb551a58068d10e6eb04c9c680c1b69f2e7d45 \
    --hash=sha256:79def8d059362e7831389ed3be0ecdf58a89386e1271e35dd9f5af84e81bffd0 \
    --hash=sha256:7a8701d6b584d76e909e3d305b7d126b41439876a5aaf76cddc67fc230eafa2e \
    --hash=sha256:7afa5a6602a9f29af1f3a2965f831bae7c9d5d597b7cbb716d41ab3b7d89879c \
    --hash=sha256:7b46165bb56eb4704e2eaaf86f3c940d19154535d9b0ca7d6d590b04060e00d5 \
    --hash=sha256:7b75de3c8b3be1cdb1052747c929440c3eea46c1bc2cb8a6e3a48388e9b7b452 \
    --hash=sha256:7c6d0330c472d96f6a6afe24d80dfdf15176c33096f0a4397ae4c60f3dd3be48 \
    --hash=sha256:828d49b0ff5a0e3975865571c5d91dbbdd0d38d8289b249a163e9425413a5e05 \
    --hash=sha256:84f964e537f916e2cc85199e5a88742e964939b575ac8598b3f9d6cc416cdaf1 \
    --hash=sha256:85d0d9a31b9098e98534226d5686b47264b95e62ce459dc2e62fdfc809f9fe93 \
    --hash=sha256:87e9ce85beb6b328ba370cc6e6aea483c92617b4c95b1d33a49297eb662bfb04 \
    --hash=sha256:8c71ba2cd31fc93748c38e1b613200ff1c2665cbfd5341fe3a61cfde35a1430e \
    --hash=sha256:92e665960f25fcdc73725b9cec7a3824f279ba97a98653afe9ffac2e43668f67 \
    --hash=sha256:94e5e9f108ee10471288214d3d233fbfbb492840a8457eb85178d643ddeb32c7 \
    --hash=sha256:9c8402a82ea0dc4ceeab793db05f0fafa8ca139ca34fcde5df0f596103c74107 \
    --hash=sha256:9dab55f57c74c3cad24c323bacbbd04be4705ba6eb0d92e920b1fc4837ed5079 \
    --hash=sha256:a582ab2ae1d34f67112cadc86702774c9ea4374df6bca6afe672817203c99134 \
    --hash=sha256:a6557e5f38e065ca9fbdaf7cfc7435ecb1d113aa81a022d1b51921ee7432e227 \
    --hash=sha256:a9f7355e6fab51f6c369b86fb7571cffa05edee2c2121e0380a37fb9ac1cd5c1 \
    --hash=sha256:ab50ee449bf968271e820086f10a33d101dd060370abc10bcd22279be2656539 \
    --hash=sha256:ac9ed99d81760c62fe89d5f0815cdfa1ba9a35141cf30f1c2d044f04b4803d2e \
    --hash=sha256:b13478603dcd0a2479ff8e87e2c19a7d525734686fe3c49542472293a204212d \
    --hash=sha256:c423ab384a46c4dff7217b2ea5ba2e11cffdeab6441acd04cf65a369caf0366c \
    --hash=sha256:c5e67125c7dca78d199ec4e116aa93dbb83494808ecbb8211a2cb09b1bf41dbd \
    --hash=sha256:c71be1cbfa5cd9a41ee452acf1eccd82b2c05950358b106ec8ceb83411d1a020 \
    --hash=sha256:cbc8738fd8526d80f35cb3a40d41f41a2e7030bb3b18b09a6778ef63d291c2fd \
    --hash=sha256:ce47f66801c20ec6c6632453bb5960fe38939e9306970b48b3a5a26de7745d94 \
    --hash=sha256:d370b8d1dfcdf7130178137f6fbee6140774a1acc6cacefc4b42643ec11d0a3a \
    --hash=sha256:d38cdff612d06fa6a32840d5e1b1f7a27cee4a349aa9085d94a67789d6bfd408 \
    --hash=sha256:d8947001be83df1394050758ce0e745dd74fb134eef0a4b5124208dfc3a68c37 \
    --hash=sha256:deb9fde5c60e437ee4821bc9bc39ff31b42135c27e1dc61ef0a629389c1de62e \
    --hash=sha256:dfe9763530994147d9af1def057a5b9658b00e8f8fe8743d144d1e0911c2e454 \
    --hash=sha256:e105ab60406787da31fccc883fc0f733af1efd78f0136a4599692c4083a73d0c \
    --hash=sha256:e275096ea1e60cc595cda2836fd4a6c725d1125108b868be17f53684d164e2cc \
    --hash=sha256:edc3342adf8f697fc5f59c887a304356f147b397809440ed64e2fa6af2f50f37 \
    --hash=sha256:ee247f5c245c9a2fe7c8e2214e295918838e44e00a45a6718451e4004219e767 \
    --hash=sha256:eef4c2f3423810b3070ab391f85436d2f8bbfcb286ac15cbc73190b3563b1f1a \
    --hash=sha256:f21e8a22c8605750c7af886bab299a363721264061b4ac0a30efb73cfd58efc5 \
    --hash=sha256:f265528741e048bce55c3463ed721fb0aa45a5888d8add8cfeccb3035451bbdc \
    --hash=sha256:f2f9bd7f90c64fe89253f0a2c05e3c4856072660429ce8831b4235bf29403a67 \
    --hash=sha256:f785f6161f202ab04d8ca194158968798e480ca058943907972da5f12e2881e8 \
    --hash=sha256:f9f6143a8c75945eb960d9eb98905a441394abfa24afaae239d514ffb2586480 \
    --hash=sha256:fa8f5efb344d6908a1ce62f4a24e2e5780f825d6f53f5f50ec5ffacac72936cb \
    --hash=sha256:fdd28f912fccfec1846a94e2e1e8f9b0012f557f0c46fe4f3eb0d7a87afcf90b
    # via
    #   authlib
    #   joserfc
h11==0.16.0 \
    --hash=sha256:4e35b956cf45792e4caa5885e69fba00bdbc6ffafbfa020300e549b208ee5ff1 \
    --hash=sha256:63cf8bbe7522de3bf65932fda1d9c2772064ffb3dae62d55932da54b31cb6c86
    # via
    #   -c requirements.txt
    #   uvicorn
idna==3.20 \
    --hash=sha256:a7db850025b95ded1eae8a46181a1a6c56c92c96f0e2b005d9ff8dc0210cab44 \
    --hash=sha256:ab7ae7122974553370f0bdb919e1a960b2cd1bc1ef0276416d896db81c14582c
    # via
    #   -c requirements.txt
    #   anyio
    #   requests
itsdangerous==2.2.0 \
    --hash=sha256:c6242fc49e35958c8b15141343aa660db5fc54d4f13a1db01a3f5891b98700ef \
    --hash=sha256:e0050c0b7da1eea53ffaf149c0cfbb5c6e2e2b69c4bef22c81fa6eb73e5f6173
    # via
    #   -c requirements.txt
    #   streamlit
jinja2==3.1.6 \
    --hash=sha256:0137fb05990d35f1275a587e9aee6d56da821fc83491a0fb838183be43f66d6d \
    --hash=sha256:85ece4451f492d0c13c5dd7c13a64681a86afae63a5f347908daf103ce6d2f67
    # via
    #   -c requirements.txt
    #   altair
    #   pydeck
joserfc==1.8.0 \
    --hash=sha256:176b836ac7ed9a46a88629e24076314b475f33a75d0bad7f26146e572eed7c79 \
    --hash=sha256:cbf03cb2c6db8cc5289f1ef8718842e53dba244b4c0de5fefa0c0eaee4bde8db
    # via authlib
jsonschema==4.26.0 \
    --hash=sha256:0c26707e2efad8aa1bfc5b7ce170f3fccc2e4918ff85989ba9ffa9facb2be326 \
    --hash=sha256:d489f15263b8d200f8387e64b4c3a75f06629559fb73deb8fdfb525f2dab50ce
    # via
    #   -c requirements.txt
    #   altair
jsonschema-specifications==2025.9.1 \
    --hash=sha256:98802fee3a11ee76ecaca44429fda8a41bff98b00a0f2838151b113f210cc6fe \
    --hash=sha256:b540987f239e745613c7a9176f3edb72b832a4ac465cf02712288397832b5e8d
    # via
    #   -c requirements.txt
    #   jsonschema
markupsafe==3.0.4 \
    --hash=sha256:007e1ffd9bf65bb6ee96df7b258fc632a4868dd5566037986c64781f35a36e98 \
    --hash=sha256:02fa4acbc6a3fc5c693c34d4dd8c1130b7fe99cc915181b0ddd6f72aeb296002 \
    --hash=sha256:03470d1a8268e692ecf79ecd565593e59d44219377a7ead61f1f1b94c1f7ff6b \
    --hash=sha256:04e7902ba80ee4bac1d50a549606527a1dcf0476cd81403db41099d3b60ec653 \
    --hash=sha256:051417f74bcaaefa316276e0ff723f541616ca51043d070da00249d9bddd3e3c \
    --hash=sha256:05295589e619b9bed252a86b532b8e27350abc372d18ba89b59375325e91ec1e \
    --hash=sha256:06de8ef6331f6e822c28d577dc8bf43fe398800477c49498f38fc38b67ff33fc \
    --hash=sha256:0764a13d34cae40db7bbf3a09b7e9b491bf4603e20b263a7a9d6b8e324975d0a \
    --hash=sha256:077293e425f28ec737dbcad442a71752e28f8ae27cde3d68acd1fb212091cd92 \
    --hash=sha256:0930db9bdc62d22944e10b066448bb65dc9abe9112880c7cab8da54db4284d5f \
    --hash=sha256:0cee7cb0f9a1b6892ea482237d9403b3d1b4603aee057d0ff01f0fac2d019a97 \
    --hash=sha256:0d9c47709875fdb321452056622e930c52afbc07a7d780762fbb8b4d91ce6fa4 \
    --hash=sha256:11935df9bf455ed0c04eb87bcd720f02b1fe5e02128a9430f23aed6f93336fc7 \
    --hash=sha256:12a606a492de952afcb43b59a14aaaaad120e708d3663dd0fdf2d738d427a691 \
    --hash=sha256:14bd2d845d62ab678eaf81da89d7b621b51756c72346745c1a594c09d49207a2 \
    --hash=sha256:15ba9e28640feef770374b116a6f019c21f52404aeabe516aa7f800587b98cfc \
    --hash=sha256:18a801868a884f216e784d7d14db2a4077143ce7610440aee2ce8f734e7cfcde \
    --hash=sha256:1c0df495a977d10460a94941799c72d5b5ab03d3858d949b55b5a66c8f371c99 \
    --hash=sha256:1caa2fa5a6184fb233153b35f654e6687bd555476f6170f29d8ee9be1a8b0af9 \
    --hash=sha256:1e1451fab512d1bcc3dc26988ec1edb0b82c2db909132872cd9356070a6b63df \
    --hash=sha256:1f1f9477e174582b0a1b583d60b66e1f2cf5d3fe12cee985e4aedf44766600e5 \
    --hash=sha256:2628d3a8cb648ecebb3c5d6b0a1052d400e4d8b7ac0fb786be8d285b50040d17 \
    --hash=sha256:26e9867520db70d37f7fb421a7f0d8adb40171011fb84ce869afa1a83370dfa8 \
    --hash=sha256:2a6ef68ae94aed8721934072b27a3b654ea2100b97e4ab864cf1489c90926fbc \
    --hash=sha256:2b2b1e18af909b448bb3cf9e3433366f7a8726271fc214e8b10e0f62a78c724b \
    --hash=sha256:2cb3dd71fc6be918ad4264346a8ed69485f9b7ed7bf35495d8e22807cd6b8bea \
    --hash=sha256:2d1b7d9308288661f56672b1b157d75fc536714d3638487bbea17b6318a78248 \
    --hash=sha256:2dad610540cb2e6272855c178f08ae9a1c7ac258a7fb71660553a5f104b42741 \
    --hash=sha256:2e5a7cd7fdd14fcb1ae5d7d8bf23d24fbd1daefd1fbca2580132e1ea75f098b5 \
    --hash=sha256:2e9ad7dd851bf45fab9f75cbff4cb493fee9979e8d8c7c9c3ee119022518edd6 \
    --hash=sha256:340cbb1957ba99929cbf19a75626d36ba1ae21d1730b287d1cf7f824a20c4fc7 \
    --hash=sha256:34bdde374c5932765d7dc685c4a1d191a3207852d67e8e0a9eb6ea85156181f1 \
    --hash=sha256:353bd63081912ab8cfa6a0c7d185934cdf8426f04c618bba6bc4b394f2069b67 \
    --hash=sha256:387d8cd30e69b3f0a72877b9ae717033396404e19095b17fe89753a981fda44f \
    --hash=sha256:3882fb412298575bae3b9c46868251f15cc69307359f87bb1b382e53d6e5a2c9 \
    --hash=sha256:38fc55594dab834470b6733dead2ee9e3f657fb0608c769dcafa0ba5ab52f45c \
    --hash=sha256:396ec4e65cc889f69786b3b89478b471cee5a3bcf468b9d9bb03e1a30fb291fc \
    --hash=sha256:39dbacefc411633db5b4378b066a9aca70a3d7e2922c9e578d825f844026eeba \
    --hash=sha256:3a93d9616ddecfb393727a0041a562cf0b15a244e20f2bd25efc7949be4c4f17 \
    --hash=sha256:3d23795802fc8bd72534836d64489bbf0f67c088959091bdb22e10735a5107bf \
    --hash=sha256:434139499bb20b502ed3baa1f169e618f924a97e7a777fea1a49446d80106cf6 \
    --hash=sha256:436e3ffc6310d3c41878c601db29098102fe5d8a467c49da4a4125254e0980f2 \
    --hash=sha256:489505b03f692c3f376394e49194fa7a7f9e8558d6e293a7056a0032b0c38163 \
    --hash=sha256:4a540e2d3192792fc84eced57bef37851ccb2b41f73291bb17408eea77bcd278 \
    --hash=sha256:4a7cdc2a420ca01058182da4253329764d4bfa055564d1eced90e6ba1e8b1d3d \
    --hash=sha256:4bced6e2a6dba6a28f7dd3c6ce14df1b2dd495923f16ea484cad03decd463b2b \
    --hash=sha256:4cf3468d5ec187ffffcaca8e61929a37448f215dafc1386a12c750a72fe53634 \
    --hash=sha256:4e2c4809c14559aa7ef426f27fb35afbb38104c349a903bf8f3600456764bb38 \
    --hash=sha256:4ed644d75aa94a2baf7ec3a96eaa160ea58c742eb9d27c6506053c5c40fc84ed \
    --hash=sha256:4f6e0852a0283b1b1fd776eeb7b766a5f440b3e2bd31ab51af3b400585f3965c \
    --hash=sha256:5066b244f576f91afc8ee3ba029a89f99d39c79b1853fe9d39bea9f0afbec148 \
    --hash=sha256:5086f9975abb1ab531ee6afca1761e4b59a19b446f3f6522ed776963228cfe5a \
    --hash=sha256:50b5bedc9ed8a94fc8857a42ef4f84a81ea88f8d4f05dc8705fb23ee6d8dcca7 \
    --hash=sha256:52704c5d36eb6dda8866493decd61111fff86244c9b1ad225ca01b9e91e5970f \
    --hash=sha256:55ffd6ce583d97dc71dc92e930324c8c0d25aea7e3ade6ae54ef77cedb096811 \
    --hash=sha256:569d65055d367e3dcdf30c3f41119467b73d9ee9faf332bdf40402644f5ac08e \
    --hash=sha256:57f9947a7e57a081c1e3e0a2dd0d2dcf290a4531450e6f611e30084c222a7295 \
    --hash=sha256:5989cb26b2e1efc6a42216a9f6b5ee495ce5ace2e5b352a9af489976b32d1ee2 \
    --hash=sha256:5c22873ad1f0532ba40fa1727f3c0fc1bbbaab6d373d4cbe3f0dc74b2e2521c7 \
    --hash=sha256:5e8b3d0b18fd623afa12ecb2ce8d8becef69f9b5440c6330c7972200e0bb84b0 \
    --hash=sha256:61631e08084be9e21a8967ec3139c7616ed7c5e9368e05c86d1b39562c8a57b6 \
    --hash=sha256:64511c54db4e4987aef4c41923235927428729e8174c5dba488429be70a998ed \
    --hash=sha256:6669c1bf34080161ce49c589cc512ef24d4c704ac9d2b2d3667f519c60418378 \
    --hash=sha256:672d207103e6b16ca098611b0f9efad6bc00afd47c03d6ef62186495ca677dc0 \
    --hash=sha256:6768d67d1bce64270e0fdc2e69309d68b9b18ae56ddf6c711d168e9d051c2cac \
    --hash=sha256:6a45c3d514f2436064db00d7fc8778d888f0236ebfed649b53d13a59e69ad51b \
    --hash=sha256:6bd9e1788e15bfcf6a9082de42e30387e7b85d211ab21e57a939bb8cfaaf8d96 \
    --hash=sha256:6d2a9efe686f9de00d0d1ea32a4a5a86d558a2277501bd78d964214eab625e59 \
    --hash=sha256:6da83a088f8ef93b2d483a8232a4dbf4d69d3d8496b568a03c56becac43e1808 \
    --hash=sha256:7018d4af1cd272e847aa5917983ab5e83e4f6579f9dbfecd4a79c0ca80b144c2 \
    --hash=sha256:71f88e749ea29f67f21f3b36433c1dc54c7729ed2a6d9e2da2e0d9e0d7b224eb \
    --hash=sha256:737c9c3981998eba27f11786f84fddcbabc74068b72a4a1f454ea02094b57b65 \
    --hash=sha256:73e77980c7207854f00fc4e71fb1626868d5740ab4012623d55c7a99ad122a72 \
    --hash=sha256:799c39bdf5e2f1292fedd3009f7b3c9e760f10b2420cb9638d56920840ff6db8 \
    --hash=sha256:7a83aa6e4805df46fed18e989d3d16f86ef60cb50bbc8d9ce3a6be89165fbf6e \
    --hash=sha256:7d3391b2188d18737cb2fa147028b1096236eaa7e156446c650a489fa2cadc91 \
    --hash=sha256:7e1636da3d8dfc220b6dd10264db5f2b165e4888c4518594898fbe381049af8a \
    --hash=sha256:805c8b84534fa10891890f0e4be39f3a99e94615d93e8836bf9fa1fdca2feeb2 \
    --hash=sha256:811d02d5122171c1941357efd8f9bf4ffe907b7f0a1a4e729a880e4be3f46e3e \
    --hash=sha256:8138eb83940ec7299024d92d4dee45f601b9e6c5ffde9d25f4e35e326203c707 \
    --hash=sha256:83b3944fea42a8400edf92fd1770fb8d0d4f7de651353bd2d8525a92dba69a21 \
    --hash=sha256:849dd2bb0e5e4ab2b71c7191726a4a8d5aa8a610daa584728cbee0b710ddc4ef \
    --hash=sha256:8698d70a8081ee8c090dbb394768b5789a1da8b131b5499f89d071dd3cfaf6be \
    --hash=sha256:8781a792a070cf2bd1b86d3aa943894115faaba6e88122a7bf32d62072742453 \
    --hash=sha256:88d59b473bfb03259722600839af9bbd7fa13a2eb514beefeedb95997882f69a \
    --hash=sha256:8909c2f1c6dd65e054ac4b573a91c8384d1492281e55d82d159d653f7a13adf6 \
    --hash=sha256:8965520ac587c94a4ac48b729be3d8b8de00af39699b17585dfb599babe77977 \
    --hash=sha256:8b5d563170ff8ba3181caa967c99a3c804d1dedb702c7cb93a6a7c32247da978 \
    --hash=sha256:8e124f974786f831d6043728e38296969d3579db8896fe004682f5758e613581 \
    --hash=sha256:8f0fac8b13d14bb06c68195f849371924ae53dd7b1c00fed24650f704383b692 \
    --hash=sha256:9240187afb63d2f9ddc3e032c670356fe941f6e20662ea168a5dc3f1f317e1b3 \
    --hash=sha256:925f929d6b59a8b3f8b8c6ac363cd0af7eecc81efb3071770b3c6717c450a369 \
    --hash=sha256:9348cbb300d224fe3b89793262cb093504d4ae927004468463f745188a193e4a \
    --hash=sha256:9388003072b95f2f1e3fd908604194d653ba21330d811961a78b7da1a77e9e36 \
    --hash=sha256:9438a2648b2195980cb2dd8e53ed7b8df91319e2d0b70ae61a9e1d1bc8d3bec9 \
    --hash=sha256:94e4c421742086aeee4c32a506eec8859d7634aad943f7e6aacf70f813478768 \
    --hash=sha256:94f5407f7bc64fa6463906b896f9904beeeb7dd8dc116ee8e9056c8714ff9916 \
    --hash=sha256:971a3bbb75d97ae4e2e8f7d4834236f86f85f0c85e04ab2e191db1123b04f80b \
    --hash=sha256:9e227f3dbe6bde7491cf0a9965d00b88c6b1a4a95d11480ddf88bb96d397c19f \
    --hash=sha256:9e25feb9e330b63edb0278a0acdf85e50d0cb0fbf49c3084abbe4e24ae195346 \
    --hash=sha256:9f098115c247e11d138ab83a28fa0323c77015007ea2df73ba5fd714dfefd67c \
    --hash=sha256:a18f38cafc329bac5e3c2b96c765b4c96d3d103421ed22ab7988c1e3fce27464 \
    --hash=sha256:a4bbd2d87dd233b9fc5812160c3d0ffbe42edc22a26ce0469f58479ede633fe9 \
    --hash=sha256:a5fcffb37e602b0b3c1638a97746b9b96125caa9bcf6fa41d337a9261de231ee \
    --hash=sha256:a8e9f292fcda89b324f2f5c91d13f1424a153e40fc2756f38ee23b15835ff300 \
    --hash=sha256:a9f54054101545a9a9cccefddf54316aa6e4491611fcbef9e91b3b6bebec04f6 \
    --hash=sha256:aa2c838cc024642cc04c6854232f32b43e5e22833dd11119c1766c7873b8370d \
    --hash=sha256:ac0c7c9f1609b0c4c114feb1d7a3409564c7fb77e360bed9e97e5d25dfeaf868 \
    --hash=sha256:add96447a86d205ab616665d53b2950ee81083757f56e6ea833c8b2917646b46 \
    --hash=sha256:ae9dcb8fbe244cb82f8a6458b455b927a03685e383d9bacf1ea5ce180b96dc97 \
    --hash=sha256:b4a635a0487774f841cb1fb62e907e7195cc95bc761e053184b8acc3ceb20733 \
    --hash=sha256:b4d12837e0203bbace818ff4a7461afdcd78bcd782351cea148139180d7bcffe \
    --hash=sha256:b61687d0828e72bf5cda24a2690188f37170bd31c9359ac97e4e66569f120a16 \
    --hash=sha256:b807e598953730f82e4eae3bd30f6a122cf6b31c398c6b504c0e04c13c170429 \
    --hash=sha256:b8cd1f918b26fd7b1832ece557cc18f2d8747309ff8b3f0ef9d4250c5ad67a39 \
    --hash=sha256:b91cc9d336957239ff200f30097e6fea2dc6d6fb3c81e853eaa09eac904fd894 \
    --hash=sha256:bd3ce56ae2cbae3ba82b683bc425cd7e48d2ed8b10f3e818186b6f5646d9271c \
    --hash=sha256:be6cb0c799abb0e2ba3e618e6d28ddddf7e485f6c2ce938dfa237daf3905072c \
    --hash=sha256:befb4158af32106b9a93db8d6d1d1cbbd418c0d5aca0cabb7b1780abf0c89169 \
    --hash=sha256:bf053da3c97a4bc5ecfbb218cdd2983febd91c617be8367d139882aa11e490aa \
    --hash=sha256:c02e8f18bdedba082cef725942ac823b9b60656db07f7e265cb31618dfd00d77 \
    --hash=sha256:c1bc67752d5f21013cfe430df4062441714eab79f65a6a05e01505957e9c35fe \
    --hash=sha256:c61750fadcd119d0825bcb7d7d675dd264dcc89cc05292aab5be68ebdbb374ad \
    --hash=sha256:c90d5b3d4e944e065a301d741b3c1d784f6bd1f503aa68b4967e32b2ba313d85 \
    --hash=sha256:c9a7f43c0b202b334cc9184af09bb8f21d3a209e038efaf106936fb69e6b026e \
    --hash=sha256:cb96e6e088d6cf71c1ea977510948320234824cf226e32f6f6e044f7a9c82b34 \
    --hash=sha256:cf63c214fe879a65e69a386f915e36104fc84254ab141240f8854602d8e0be2a \
    --hash=sha256:d1aca03ede943eb80ab3d63bb082c84b7aab85ea83bd0fd0c200260945fb49d9 \
    --hash=sha256:d2e56fd3b00222722abfb3f5f0759ddbae4b90811b5ad4343c64030ad1bde70c \
    --hash=sha256:d5f93ebbeb8032d47e349328ec8662d973d9b05a70b3c35df1f91fe419b84749 \
    --hash=sha256:d882a373d8093c2941e01291b7ced96e9cbe4781da9a7751ca7e6c70385e5214 \
    --hash=sha256:d920abdfa61279ba1a2ef9484aab07bf03331f8c08a10120fa332353d06e6932 \
    --hash=sha256:da2af0d7aebfc2074080d72efa6ab8317c62481ef1f896f65d9999c1c01f4494 \
    --hash=sha256:dd8ea6ebee7aedbf7c749fa80521d9ccf1ba473e0d1e14805caafbaad281c889 \
    --hash=sha256:de8b364c423ef0a4bad9069657d617f9a5d2b2062457a89b1fa16ee199c399c1 \
    --hash=sha256:df1ae86ff54725a01fa1a0510b914ca53a161b7050be74f6204e24aded5971d0 \
    --hash=sha256:dff05cb7016dff1e9fd68f4122c127b65dfc59de5306cfb7ad92f956f230bee2 \
    --hash=sha256:e1a622f13970d81f95d0c72f9dc090dce9085fccfa4c9f2174377ee32bd15786 \
    --hash=sha256:e49fb0d1ce92cfa0cb198cc5b1b11cdf9d0638658e2a2db2687e39db7c87fc78 \
    --hash=sha256:e5c802729725bd07e2bc3ab7b76dc7e0bbfc53129d8f1eb1c002c24cf774717e \
    --hash=sha256:e841068dc0be4cb6dfb5c890eb88cbdcff2f4a332393c7ec94e8e618bd32c1a8 \
    --hash=sha256:e916035e3e9930cbdfdd10abf48861340221857f45509565898e012263f7b289 \
    --hash=sha256:eba154571c16e032112afac0dc2dfe9e63c2ceb7aedd07bb7eecf2ce26d4dd4c \
    --hash=sha256:f03460ff076f70ab595bb45a0205ccea1971443575b6920c52e755dec2b3fbfe \
    --hash=sha256:f0ec3b750b59375eab5b0fb2b9254810c00a3375be6d789899f1055a1d556237 \
    --hash=sha256:f291bcf42ae98eb5107edb162c3c998b4a89648fd8e99ed4cbd12705292788cd \
    --hash=sha256:f61efe1d2fe0de16158a5fe1d1cf3c14bdb6aecd54d8938fd26512c525c1f624 \
    --hash=sha256:f68edfc67aabac33708941f26f22a7b8e9f81429bc0cf249fcf7d66b23af8d19 \
    --hash=sha256:fa95848c929b6a75f6848d3c9793e59db365ee436776e57db835cdbfa79ba977 \
    --hash=sha256:fd9f8797427910198f95bced71ddfed61130d7e349213bfb8466c9c99e2c46a8 \
    --hash=sha256:fdb4ca07ab75ffadab4a8b135ad59cdbb3156b99310f3d565370da74a15d6bd3
    # via
    #   -c requirements.txt
    #   jinja2
narwhals==2.29.0 \
    --hash=sha256:1c69b3dc30240f6e848c5a673cafc86affa44184ecce721e25b7194663ad10dc \
    --hash=sha256:eb19c877d9a705300bcc9414499a07b32a52db703369414e57e474ca5fc63c42
    # via
    #   -c requirements.txt
    #   altair
numpy==2.5.5 \
    --hash=sha256:08f1b9abf1707fa89c125aaa17e78389c063fb20ce37a141b47821e996f4a1db \
    --hash=sha256:095113ee2ceab6a9501b184eff5ea806973d3a63d74a8cbc15e4911e754da9c1 \
    --hash=sha256:10396f7c5ebc37d8f3cbdec44e3313912ccc2dc5841cc905de5de54ebbe8e2d3 \
    --hash=sha256:178cb1eaed819b2cb4e398c554b0776d1499f307e30cb58b9bae1921de35dae6 \
    --hash=sha256:1c24be6a82f5f257afc4dbefde4c3b56dee02146dfed2be2811940e79576b237 \
    --hash=sha256:20145b11776d2f7570cd61351b156a51d3a341822282095baa819d87272bc710 \
    --hash=sha256:228e3d90e967495d61ddc79dd64e95267aae3bcf1b1c516a6186429106a0b444 \
    --hash=sha256:229743571f901a082f031f511dc4f926b4b4a714075d98b1ff2af62d836365ac \
    --hash=sha256:263b2aa236d752b18f90c5107137d24b2e3856d7db37725609f0ab5bcdb58881 \
    --hash=sha256:2a9c502cdb9a3050ac1686774624cc278658b11f72e11b971a3a8542d6ded357 \
    --hash=sha256:2abd39cfbb3d2af11e9bc8cc92b08cd089b0975fe9b1a30c8b7c740c67d397ce \
    --hash=sha256:2efb2ae4e0414b6bd636dde7235c158cd65dd52891ff64a320a4847a8ce7400f \
    --hash=sha256:31e5be6cd4b896004cb9e416741612ade530fc9a04bceca5219cf66a675113b4 \
    --hash=sha256:32dce94d74bb4d5bb058d65b0d9dad7fa61d07ff9375fd7695d8aa7ea82ee73d \
    --hash=sha256:3cedc2980b45794a6a2cfee9c8c3a80f04517082cc1d387e4cc895506c481696 \
    --hash=sha256:3d59ab8f6bfc4ffd29b0f558450e17922c1bc88459882e37726fbcd5834afbfd \
    --hash=sha256:410eab02c6718cb42d06ccbb8604659f3522d2ce06ae70cacd5042092659f5af \
    --hash=sha256:4302902ebf82d37f446664757be59db53587822c8b35f16368ca69fe66ec4315 \
    --hash=sha256:479e43c183049ec1a820eeb36549e493924f56b3e893a1d5865d0fff12abad47 \
    --hash=sha256:567994389edd2963b643d63d826138402a63401176f1daf84dbb3204eb838b39 \
    --hash=sha256:5cddc243c75114ba845f01b1f87aca1572dbf7b6c2d88636ed3e1d2bccd7f1bf \
    --hash=sha256:5e202d5facc9c0681834018062466d0b3eabd48c540c3570f72905c97f641a90 \
    --hash=sha256:704d819265e5d1064d932968e9ee85fff2103ccc78c05b878c06943ba27b8507 \
    --hash=sha256:7ca51125c76817de53473dae31ddc17213776472761bea9cca68a1a0037a4827 \
    --hash=sha256:7da9a248f149cfbb220c6da964a59c8d051d516704f7758acfb81eb382a05d97 \
    --hash=sha256:7e71ac4284c700afa654e2d15b1b174166710dca932f24045e5dc92001b5bda0 \
    --hash=sha256:7fb87c4bcc73850ef433a0c42f096b010d3d3d284e9d00028bb030b43df3d078 \
    --hash=sha256:824025655df929268bfe6b47ed91a00d14209a6f760847cf150be446829e1ce4 \
    --hash=sha256:84dfb1611993a3525b250c955b1e2ebab6ce0ed36e4ab4dd5746432dd362fb5d \
    --hash=sha256:86868185bf4b6c4e5a8628ac42cfa165cd9530266c731f7dd1d11b4ad7e7cd1c \
    --hash=sha256:919eb420662b0b4ba34889df503f3d5329775b0c1d5f7e5f5af4fba8315b1e30 \
    --hash=sha256:9c3e1ac3cd5d3329f4d38709ff4c21f0621bbe8779c094d6de8ec8347246fcdc \
    --hash=sha256:9f44875964889bd9088cf838d191b58c04088d10b4dc9b140e9da2431ecfbb60 \
    --hash=sha256:a0750f2156d53446caca85663d0b65d67214e1664b9050454a731ea1418d176a \
    --hash=sha256:a207eb88a18e30add597c366c1db7e79f48fc94084b8e7dbd0eefb95a645db12 \
    --hash=sha256:a3856a97e48ed8371c680fb04120b99fbcc29f2076ebe6dc3deb34f77947c5ca \
    --hash=sha256:ab3ff087826c49d07953d0219eb00663ce5b1a0ef0a6b757e1ac041b09387428 \
    --hash=sha256:ac910558645a4b006f70596b450712b8564730c1b2ac10291fcedd656d321ec0 \
    --hash=sha256:ad0c8b963f9281f2eb118e283eb61964c716c8e344ed8e8c309b49c586d41ed1 \
    --hash=sha256:ae2b8285d0b4eed24739c3ca9ec0fa424a0247489c01e1d5fe2815a599e11d33 \
    --hash=sha256:ae9cfe4e985139c5f2db69d4310de7348bd0abc02cfdc06991c4419065f6fdca \
    --hash=sha256:b3d328eebe0056c634878c251131d73d74e0c4af317a3aea718816d6fa0bb963 \
    --hash=sha256:b5d08742de581c9eb61102768ccca125a2982913de399611b56981a07278de74 \
    --hash=sha256:b6e30929e3443f46aa7be2749fb003fefbbad6b6a1e2168bf8850a55b657914a \
    --hash=sha256:b6ecbc1ff292c6799067d8064a4dd35cd25ba9d1a24aa41dd635d701691a49b5 \
    --hash=sha256:b7dd0287b6cdd35a27d5678a56b1bc508ff206c2b78b30b4821dd5c3197b393a \
    --hash=sha256:b96e9ee49ccbdb5676359f852a4497f7a9c5df6c377d8877f5330d6fd3ff42e4 \
    --hash=sha256:bea7de36bb304a850710c1dfbb35e7cdb9a005928106a3adfc6dc3a753469dec \
    --hash=sha256:bf6fa5a4d73b3a9699a57b8824d4863acde7241808a5305882222843537f02a2 \
    --hash=sha256:c48960d420e90cf305cb1fde0d4e6082cc90512cda87a9acf0b6e04e91cf4abe \
    --hash=sha256:cc6eb7502facce90349b4097a26821af224aaa0ab36e78304711cdb544352882 \
    --hash=sha256:d0c7c0dfabdcb7cde080b7c9ef301c7533e90110198b39965141a903c7dddcf8 \
    --hash=sha256:d64daa409e9b1ac818b0c59e47b005f802e130c8281e40c6a2f7e70c43f75e0f \
    --hash=sha256:d7d9be35d50366fe5ac28188364154c9e1e22ad1b977a06c9465c0680c8eeefe \
    --hash=sha256:dec156cda7322bcb1479ca992794705fe226a911b0ffebe13bff97fa1f3be63c \
    --hash=sha256:e0608d1585557b68dcb6a70a41654f7536567960afad79d91752d2863b242b68 \
    --hash=sha256:e0b87886bb45621d9279dad4ab9f2d154b5db0b019d378c107b8f71527b06a4a \
    --hash=sha256:e0cf407a83118faf0463ade48a4533982f1737c7c58aac29e08855f7d9ad2977 \
    --hash=sha256:e10e81d1db6c8fa507f61bebfd1ea383971dbc40c2005ed4db88fac5538b1ef6 \
    --hash=sha256:e99bf8a3d54693f2063fa6c7d13955d460a9f543d9dbc80e69a92da288259b28 \
    --hash=sha256:ef2a874cc70e2132c1c499268bdc34e211a715e481bc33c97b8a0190f2559295 \
    --hash=sha256:f5e8603f0892d1b848e12124863b5b29af72383ee9b25ddc6fe4967d4c1ee6ef \
    --hash=sha256:f6622e32cb46c60bee3b2c7dd7f5c22bdc86fcb8630336b4822ec81c3986111a \
    --hash=sha256:f82a7567c590ff266f8c18fd527a0662edde074de11be256541a656e274f2b05 \
    --hash=sha256:fd47c92e0d1e53f9498b1a30305072434fbae6b5a305cbcab514f959e9ce0fab \
    --hash=sha256:ff5c1ab54a637c0adcdbb69ad10e5c4f1c4dedba69c0d1de383249b70c36908f
    # via
    #   -c requirements.txt
    #   pandas
    #   pydeck
    #   streamlit
packaging==26.4 \
    --hash=sha256:81383611a09c1bc0b08b76e0fd5829d7c6824c65b27a6aee339da133f4233ea2 \
    --hash=sha256:c4b671c41ddb9bf26e543c37723610d28fb6bf7affc4da17cf048d419d2c062a
    # via
    #   -c requirements.txt
    #   altair
    #   streamlit
pandas==3.1.1 \
    --hash=sha256:01bd1d4c5fc999324382d55499cef0f9cc7c1b09d91ae6dabe82f0237e43b3a0 \
    --hash=sha256:028490c8ac2e03e18c9b08b7f3612e149b03570209bcf741d23833a7a5377ab2 \
    --hash=sha256:05fed3e3b7c99b226f160e29d7d6cb7ef39638c758cbfe42b3f24ba34f04b859 \
    --hash=sha256:07998b563a4e1ff2d6062ead5a7b145bb7f70096bbd428b7dc556672970ff0ed \
    --hash=sha256:0f628bb9a4681695da1dcc04efef86bc8c67095300d8da928b9886259cb0dada \
    --hash=sha256:1983c990935a389b0d0d84f278a60ddfe5fcc5a9dc8a10e11a1e26b5d1220552 \
    --hash=sha256:198a8ee3276344a99bb2b05e0a92380b1d5f51469a193b8dcac7cfd1b34af23e \
    --hash=sha256:1e13eb2650f438ee4acda9c50ab7692ea2bc2c5fd5959d1284c83bc7eb287e5e \
    --hash=sha256:1eb3cca75e64bb1c0aab36e74413ad319f2f102daee222db7019c68e4f30cab5 \
    --hash=sha256:211aabaf3f6aec76d87c69522a3e7b26f9e33cb9dc2336359a92b209de582899 \
    --hash=sha256:255fab1fee49783494ec2e8fc5ed27bf896c5e05e9266826d4a9738bfd77d56c \
    --hash=sha256:269716b079899a92953837d13ed215ef2d36dbf8dd3787faf617f1160a2f5062 \
    --hash=sha256:2b6f34c1fd341128317fd880aee0365020fd14be573c375fb4c72e63567c6ba4 \
    --hash=sha256:2bfb3810c303fd084fb101bf11c4a2ce8228eb8e15e411801f1d5e6ea383ee4e \
    --hash=sha256:326459d8a9be11b5f48c7fc1d63e38ba7cfeaebe5d41bd19e4c5f4f11dc9ac91 \
    --hash=sha256:34e62b61a1e16e125239300f3503f54c4419eabe7df8a364f88cbda2ee289201 \
    --hash=sha256:3b10ae67d301ea84d0969388557cf8b90ea7870def14fd743614bde890104163 \
    --hash=sha256:408067fdb3fcc794836bbcb320d4f15d546f39638156e00b5a2dd6616ee0f388 \
    --hash=sha256:42160e7f78b8a74df8c00e4f3a6010a47bba567fc514dc5029b5a722c2f37ef5 \
    --hash=sha256:42283f38afc154980f7a9c7964161ecc94de8c1bdebaf42528a18d40b556debd \
    --hash=sha256:48066660db2f0d652b0f4df5743ca975e9b568043084c86e575b0eda648f7c64 \
    --hash=sha256:4ac114c27f10b8783a9c3bbf1b08a08494e1fafb17c2a0c8db54e06180874c01 \
    --hash=sha256:4e6f9a3036fc6a40c5ba00efe4092a45844212bdb6a63eda4ad5a5a4c8da45eb \
    --hash=sha256:4f1602f614bb83f443381dbcbb94c4ac764b2e50c8d6c965614c5cd83e328c47 \
    --hash=sha256:55eb3ed76e7f707786468c1cbf7bdf26f4cbed077487f09f0af474a302b9b079 \
    --hash=sha256:560614c776ea303182708c5ad6ad7e5350645b90ca96f9b955773453622885e0 \
    --hash=sha256:57112bab44e336758121435cd01ccebc1e4fca56c28d95d7c03bf2418dedea6a \
    --hash=sha256:593fb29eb5e51ab77ee37bda7ab2232aa1077088af7b4acbd18ca2f43f6c02f5 \
    --hash=sha256:645fa00fd85cfced2d2c09dc116d3694f578501b1ce4899153fbe64788ecda98 \
    --hash=sha256:6705575b65750e4494b4f9328eed8cb263b4b809984d4eeb8f492a3e804b0c53 \
    --hash=sha256:6d84760cc1bd799440a66b4df2ceb7a508870f3b8b4d8dda21befd62779cd3b4 \
    --hash=sha256:77c2f479cfd0bc76a6c2aeee74d5d8814864ebbee9d351dc5e3a1864e95edbc0 \
    --hash=sha256:78837bfc15a272896def947e9b47a671363f5291c5266105c68c06d6a1b0045e \
    --hash=sha256:78978d0bf2fdb23f2eab1791abd685f03eb580f9247ab1583be8b74e4e270dbb \
    --hash=sha256:8603f29efe58c21729e57d2feb3e86f4c19378242e1e2aeece5f8c3807c421c6 \
    --hash=sha256:862f6fbef3f05005d78df13ffd9c44606fdcb76af8748ab14c901f6181bf3789 \
    --hash=sha256:8e95649e97b925ac63204075233e395250d38ea4051d0540f32df9e08e557654 \
    --hash=sha256:9c6737e125607799df55584c682ff05db4ae4db09180e300448781b7e4448bca \
    --hash=sha256:9c69786754f997cb401b98328678cfd9c7ac64bd111a27e305b44624fcaad5c2 \
    --hash=sha256:a5f29016e40682637b16acb96bd3327120c05d673c4f2d1961481728e6b0a4c4 \
    --hash=sha256:aafbba6ea1fb58f4e254823bf390f4efeced3b15ad4d06e86493ee0c22b35e7f \
    --hash=sha256:b71ab4607da4c1665f3db3bba62dfe7222f66a0ca353de0e2d9d934480dc19bf \
    --hash=sha256:b80ff163f9d8af866c102976ef727e10a93b1ff04134eb356d3547bd42392857 \
    --hash=sha256:b826e9052502570cd4449aeb0209bcc01e4c25baf774678ddeca225a92302359 \
    --hash=sha256:bf0cf825769b60f9a01a8ff77ed82cfca9ccf2609170814f8f00810f5eaeae71 \
    --hash=sha256:cbe426189f238bee1d05a5ebe11919db8302d397e31d61b10ca0f9a19c75f70e \
    --hash=sha256:cf17a15b2b9d5d03888f94a50777b2c7c7502cd78063832866e1ce0be4ac8d85 \
    --hash=sha256:d15b83c79bafbce2cb7707f609dd0eb7c57545abcd3f93398e9272adee17f81a \
    --hash=sha256:daf86c882e376ae2a8a459b2f769258d2b6d75e09f6327440cf6eb8d425c5ceb \
    --hash=sha256:dedc76bfbba83fe43734ba9229190b4a987f6263ad734726bb28b4ecb93f4bf7 \
    --hash=sha256:e30c12af3911e750b9c073e0bbc6460655753d0121c5d8c4a1d942462d45eee0 \
    --hash=sha256:e3b7740decda762970df4b32edae1450630c77c10c5efb4c73a4437727dc7a5c \
    --hash=sha256:eef35cb3f07dbc8e10e298b8a55ee4aa04d6511f27d5277f13c3df45d3bbef5c \
    --hash=sha256:f13731c5f3c610c4584dd4f80df0f1279c657a0b3eff32205cda5d541f5385cf \
    --hash=sha256:f61231dec5cf7317b68e1933d342538e8e880055ddb4fdb380095ae77f714322 \
    --hash=sha256:f6c63d287fc2eddf698ebd3bd82089aba2dd4f520f6e4f341d28e125644a6137 \
    --hash=sha256:f89fb8e88cc5791995cc076c526eac605adc157b6ac6cc619a33ddd0b8bf5871 \
    --hash=sha256:fdd87cf4d59a3c45f17af6ec965d0bd10b9f15e1b5082d2da11a577439551bcd
    # via
    #   -c requirements.txt
    #   streamlit
pillow==13.0.0 \
    --hash=sha256:02464da86f561f410e13b061ec37c3068a9cb557a095494157742d07b3c24a27 \
    --hash=sha256:04a63720f79e22fd54d897c233a68314c50ca0603360f54ce2bd5db8f0f43782 \
    --hash=sha256:05cd2cd39055d0b9650060e4513ef4a9a0aea870083950bd046a0d6490f93a22 \
    --hash=sha256:06903aac074d00c988e77a1fc435286dc498506d4ca8d6f69df9babddf4ecc15 \
    --hash=sha256:08b826a9bf1265c76de04a42061d61ea6b109418b7826f28ff1ecdfaa26c5502 \
    --hash=sha256:0d1a9cf7bc6917538b20f8d06b9ab2147e542f68849e96fc58eb66bdf6acc692 \
    --hash=sha256:10b5019883c98f1dd819ca48ffc6f33a91cee04948fe637c605f4345c7cafd6f \
    --hash=sha256:12b0fa15879fe5a9d9eebe66e4e2d74128a773b1a4448010c9c714f45e04b9d8 \
    --hash=sha256:12fbb851cf323cc19aac3eea1df5ad17b57e91e9fe3cfd06100dba7bb8208c13 \
    --hash=sha256:149a1c323ba366f90b48e6f1a6db6582eb50512df374588de56fc909abc0f0f3 \
    --hash=sha256:19b66ca0a4d25cc0200b381ce824c7ea090db61427315e73cfb05dbf1b35c369 \
    --hash=sha256:1c774b9c0ba0d0b356f71530677b39028878a2cae5a93e0a13779cfd17120f88 \
    --hash=sha256:20722cd5375533ad754053363a80b8fb30c79d37930a6f7228030e237ce3bd5d \
    --hash=sha256:20822140c9a2ba9c5e42df342b0a892ab2e102fc0e3db967a133bb9ce3f898bb \
    --hash=sha256:21c32061a5512dc13f87cc7303e120e4d77c2f70df89a35af0e3ce246e5ac57f \
    --hash=sha256:2310e2adfc13c6d457d7d0f2ffdd5c56a74a317650cf765887df8d515a647ac0 \
    --hash=sha256:23edf4ec4b6f4f240e8df6e4985e9ee2ced86474632433e55fb1e2548744bf40 \
    --hash=sha256:2d50500a4a3bc6469adcdb319cf05d688b08ca3bf0f22a05339f3b25b433a599 \
    --hash=sha256:2e31c4e68cffd7b1f116127626813b82fcba19edf6b940a7b0c266d6484d0055 \
    --hash=sha256:34fb3db1149c879343861831728c243c432d4a5afc8f1878ca7612ef8de2a033 \
    --hash=sha256:37290fbef0c73e2d51d594eb78fded7dc7170d1c3ad0a890269e6fd8c8c4e061 \
    --hash=sha256:405be6058e206a86fedce2f715ecc2343f94072d7925251632dffa2c05f70dca \
    --hash=sha256:40a266371ece581e5de13b6635ef78d7487824af80561b6ca27694a88c19bc0f \
    --hash=sha256:42d63be3af4f9b951b199b0a9d23365d37ab14687e6d77b74940432c8515c4ca \
    --hash=sha256:44629d4498c9cb6b2051806155f22141df0d8a929c56134b166655232dfb2f8c \
    --hash=sha256:49c12af515073e9bf511e4ef736743bf70d531a643668722279314b937742ba4 \
    --hash=sha256:4a25756244bdcce3b50580baadf320fa48297f0eeb8e114ba64139a40d4d0fc8 \
    --hash=sha256:4bd024d567eca931b668978d672dba914d4b8e2628e2c3073a2ad178de8a2620 \
    --hash=sha256:4f8db54177035a2b5f717f94475b74907e12a96dc74f6d487f3966b0a4694071 \
    --hash=sha256:51ebb529fc5e8abdd55302f6c3f8943037348ec2384329a3e55677f69ae2fdfc \
    --hash=sha256:567f20f1c75897d7663830da6ea8af719e03d712b1d9ee7f813319f9ece42e5a \
    --hash=sha256:5933fcea5a5ba64c686f55c886a115cbfd92f2900460784a1e79909fdbafd7b6 \
    --hash=sha256:5bdb38ba220b61b4ec31dd1046dea6b016d3c6850a23f43ed8b58332b2fc668e \
    --hash=sha256:5f56499c1a74d2b862beb0c33b8016f99d095858455df9d21583bbbc1c15b582 \
    --hash=sha256:67871a13cf47275201553b536c025da777f997fa562a19eb798af4ad4b97c18f \
    --hash=sha256:67c8d44ad89fa7eb88de5d6ef6199b1e03dd24974f85a67639fc8badb801fe79 \
    --hash=sha256:6a0920cb55df5a4d3f6862964908078c0bd59332bdd1bcd20d14e8c70ef27cc5 \
    --hash=sha256:6bce6a29c3898191f4c9998e4d4e8f69790caeabde46e54da4bc235ce5bde683 \
    --hash=sha256:6f38f3f885a09cafc93fd667b1173a92f379e43785d635e7983c893f0da319fb \
    --hash=sha256:73ee25cf8cf8b75d5a5aeed7cb6588f5e5dbfbb0fde51707b630bbb23897645c \
    --hash=sha256:7b999816b5850a35ada08443e6e03945f1f6488144a83afe2d37b240a552aafa \
    --hash=sha256:7c88c10dd432f3b39ccdafc9ed81d0c21b8fd634502574da76d1bfa4fe2c76d0 \
    --hash=sha256:7d5e097eabd5d4915c27ac9f6e9325bb1e01a7c94d7348b5c4451d3fc30e8521 \
    --hash=sha256:7e91e97a929232cdb828889ee6ad0e48d7f40f4ec38818f4e4a8968b2b1af22e \
    --hash=sha256:7f6299e494e46253d40c34653cac369412f44ca53b5f85d848d3f95b1ed0546c \
    --hash=sha256:816752a5ef76a80484c8c441c85593b7ea9304f6231fc5776ad1fbff7e773058 \
    --hash=sha256:83b37abd87b590acd8f47ca8a61f70893322b11834d36e07c2298dacad4d14d2 \
    --hash=sha256:8619685cad8efc4c38c66d3b36aad854523297c43d748b3b6f0cc03c90ba3463 \
    --hash=sha256:8bf295fe459343bc6093c8e5e0df60bfa189e0fcb775a22e2c2488fdeccc6c0d \
    --hash=sha256:8e459b613cf31f8980f584387b4fe47bf08e076e288d61aa8eba1f7fd4ddbb81 \
    --hash=sha256:8f36aa77f74b14a2103622b196402c71330e4e7cf4122ee45c854e9a01e0eecf \
    --hash=sha256:93ff9c9c3663ce23aaa5d0b6b6abac55359e2a0c06c7e30f3771829af816be63 \
    --hash=sha256:9a635068d9793c7f0d929f39f18b58f1bd86c236e8e7b64167b86af9232ebca0 \
    --hash=sha256:9dda0788a9932776a75d8bcc020076edc308ce2508b51f6739a45e3158b3fc42 \
    --hash=sha256:a192360d512305fe92d3053e4f7627bbad1f7708f1f4ad38cccd9336acabe9ad \
    --hash=sha256:a2a14cd73d5e6c927f644b0110ee81f59c4ef506259ec9183904747f2caacc81 \
    --hash=sha256:a625df9a2a5597fa5e5266e01aefc82604bb85d291e3547981e863560d75da6c \
    --hash=sha256:a6aaa7871aebca081eb5c45f83e845bbd9712ae99fa9286dbfdcee835e63f4b4 \
    --hash=sha256:aa694c49787040943570d61c9b8fc01271bd2a2cfdd55f0d896f8aecdce1a981 \
    --hash=sha256:adb3c2124c68e480f4632d06cb7caa3b48a51678475f483b4edb1c6dee29ea43 \
    --hash=sha256:b84be41387fc00db28c13c02e30d42b02d8d8f6a4a741a1aee6012ca7f1f6039 \
    --hash=sha256:bf97ba1b5542050e9b0c74e632323b6d8136cc99d64e193abebee22fe6013c76 \
    --hash=sha256:c3bc8ee0271387e0b1e3ad0ff893645990a656e79bf9c42f4f734a3642b11d51 \
    --hash=sha256:c50c80e3591e5cf9a8dfa6007d4f10732f02e32263850999286e56ccd650cfb2 \
    --hash=sha256:c6fd031333dedcad7ce3e03d244093f43504f209e86925ebdb2b868fa4037630 \
    --hash=sha256:c87a04e7f152ee4db5dbe15f0bfa3fe628a1aeedbe66b81c43b87f52c813f9ac \
    --hash=sha256:cdcd1ba258178f7356d74170c9a81ba4eab6a5d55748bc402a5a2a6fe6be3510 \
    --hash=sha256:d4737f50d23ddd11d6685faacbb9252887dde0bc7997127757247983d74399d6 \
    --hash=sha256:d7710eb676e9bb68965cb045be0d333b4c0d7f9dfbaa7fbf121385b1588683d3 \
    --hash=sha256:d9b0a2bee3f3e03e9f29057aedb807dbf1e1d96ee1b9d0f422d9db6c8583271d \
    --hash=sha256:e65dd6e75de67b2362a4fa3e16aa627595f65054dc4ec73d64680c84d592fa61 \
    --hash=sha256:e892354a424b1e82a78ba16785822bdd40de06f19446a3d4a28047df1a4f8932 \
    --hash=sha256:e8ca8f69b7c77fa96dad99f8638c1fc4f1c0bed4acaa1baf7a3c31bdb80a0ab1 \
    --hash=sha256:e91c2b1cbeae768c98752e67e717e283d68dae45717b41f2d91eaee648e37b7d \
    --hash=sha256:e98b4f91f99b24b1da72e10621ba181f7281922384a7403094debb4199de6c00 \
    --hash=sha256:ef5fe6b7db3f501c56000ba8fe7c7e1a35ca1d45824fbeb95a67daa85cff4dbe \
    --hash=sha256:f11a3c1358bb3c68012a7b1f41b223c3db9f7bfde90b481df028cfe1c3363313 \
    --hash=sha256:f391dc92a015c478745192fe4f2e120c2af2aba18d9fe0616341cbf537599806 \
    --hash=sha256:f7cbb7a64e7ec664775195e4f81923bc8a93d9451b963f844e59118f63147a7a \
    --hash=sha256:f9bd7d260d986f3553518c5d723544346fa48031f8aef3265d786aeb59845bc0 \
    --hash=sha256:fc481f742ccda20e9ed760b8f978dff50f2a4e9bc253ac167fb0a05b0783ef52 \
    --hash=sha256:ff3fe9eb621fbb9db4c4be33ab946f6bac5f98ab50ca8d3260503653656c961b \
    --hash=sha256:ffea6b2986a797c84b6d1d27d4f43e0b83c73fc16281a930891cd237cf0d08fe
    # via
    #   -c requirements.txt
    #   -r requirements.in
    #   streamlit
protobuf==7.36.2 \
    --hash=sha256:497d0463ff3316681da6c0b9e8d06cb465d61abce00b613ab42226175644d1bb \
    --hash=sha256:89f23aa53c24553a2416fd4fd1ec06f74fa42b14b546d8883128813f775bbfd2 \
    --hash=sha256:912c1221170e16c08d1f086762f563dd61ff83c18b5fa6652952dfaded66f728 \
    --hash=sha256:a300819d441e078a5608c0d3c709796bb548136058fda017ae51d425b44fd353 \
    --hash=sha256:bdb3a345d48db958e6ce1f18e508beb0cc981d64f24088427549c866cd039f1e \
    --hash=sha256:cbc70b17ee27e28894c7fee8bb04be1abead49e936bc70eb60052531eee2079e \
    --hash=sha256:e11e1f0180583a2af89db6a2ecd9e8dc40aa6d2988ca175bfd0e6d12ea72d74e \
    --hash=sha256:f4fee11ec330d238b34a05c9b675f693c20415d1c5bd7d5320cc2f8a798eb9cf
    # via
    #   -c requirements.txt
    #   streamlit
pyarrow==26.0.1 \
    --hash=sha256:0044cb9303c3ae082cc52a2493312109c955bcfa84e87be768736f7d6d8f6257 \
    --hash=sha256:0187cbe6558cb158e148dd7b779f59cab6104163d148d808d04f293dc897b7ec \
    --hash=sha256:029e881af986375a2731da79c999fe734a72547fabb16503d65fc079d4bc7eb2 \
    --hash=sha256:12c5edbdf9b8a0f121a0a222be150c3a711149bc4322736d6a04693fbfd8c723 \
    --hash=sha256:12dc85cec96aa62d429d7c43749c072e9330c373b67d6ee458edeef444c8941f \
    --hash=sha256:15435b595c14583f6ac8495c3ef89ac3fed6bc94f168467bfd3b6ba53ad3a643 \
    --hash=sha256:217497a51fd41abb74502ba2f4900872e0944c226945c02ee8a1cb4f81df3392 \
    --hash=sha256:22a96a225de107eb9acd1ad9a818198ca832df2a4c0952412f754a7ed2105a98 \
    --hash=sha256:24350194bc83f1fde74aa321b6b43cd78bfdbfe613a795a6b9145fd4beaf4827 \
    --hash=sha256:2623b6c20637c0e2c40be96bda3d127dde49d6e6734ad6e71df91a013e40a3c4 \
    --hash=sha256:2c118754a0abe0bf20ef17432f95534ebb0ded37a48b6e8690cdd02625a86d97 \
    --hash=sha256:322f6fc80c6db1ec87c9d905df3ce259cd22e922f47fbad3c58d0dd6f63bc7a9 \
    --hash=sha256:39cb0f2418282c24bea6ceda77b03e5a8f0a5766b63a8bf194d4e2a2c423548c \
    --hash=sha256:40aea57ab8bd3cf35a11e604cd7d0c7436dc90d1ce9b88b6711ef2f1a232968e \
    --hash=sha256:40b9c1a5841559030ba8d1b8c15d6160bccb702ff2596b4ce296e1efd7665781 \
    --hash=sha256:492dc499097968e51cac46e03e0054c68dd3c5f39d75098343f5ad05ec79f7df \
    --hash=sha256:4cb739ccb87292c673e1f69819b68432a73bb8bb456e8599641bba9183a8a1dd \
    --hash=sha256:50b40aea92f43b2b6da3427548a5337741b4b93b92e8015a8a3eefc0e75acca2 \
    --hash=sha256:52e4daba8f1b4316b7b9ba7e84903a339cbc52998ebddc9a7c78b5ea37c23bbb \
    --hash=sha256:55b1d871f21c8ed249c93f7375a35c35aa9b7b3af6896405cb8a6b67ad9bc7f9 \
    --hash=sha256:5f665e73790222779613ae3d23d2a1d72f0f13a4646862277e9784bb46e14fca \
    --hash=sha256:5f681458e4fb81aefef50d3a8a432fe92f8480a87693616f9d95e95ceac8844c \
    --hash=sha256:68b91f34e3424d55564e9d4d4f7491aaebd6db3998039cc33ba795a63167f04e \
    --hash=sha256:6c18167774fb599d42444b7ac558a893d49e750fb14232b538955e6f0d1d51ea \
    --hash=sha256:6cdad5f67a30bbcea54c3c2a27ea45bd5a170377bf45f80f4d7e3a726e8e3283 \
    --hash=sha256:6d9b558e1bce3270f1f422c61fd682615cfb34ffd320a51e765e868e8c155a72 \
    --hash=sha256:73534fbda7f73cab0791b569b93112d4c9e1546cedd0f309d1f69889beb6a08f \
    --hash=sha256:7ae48ab53610b85e004b03bccff593fbdf22186d0ab48ed42c90797915dac814 \
    --hash=sha256:8196f36a2f4cb8d2d6ef3651941b80e5ccf125d7653657d99af5bb298e7a7026 \
    --hash=sha256:8af2b4e004dc18da8dc77bce27d97c675d2f71348e3ade2741cecac85c3f0c21 \
    --hash=sha256:8cb5bcfe627ee6b910fbec27871d38cf4f28f331ea6328902ce6a6272851ac70 \
    --hash=sha256:8ccfb9958bcd09f34678c64fb42a0e270b47cd092ae79578da51e0d7bb144296 \
    --hash=sha256:9379f0d1056cad6866c4697aec83a15830202ec7e0bd52f8bd508b316260fa61 \
    --hash=sha256:93affcbd8a343e98dc19e9ec8fe17271ebf8fe98102d8b7454175074409f8b72 \
    --hash=sha256:9519f70bd847f7628a2d16324d1ea8827e2ec1da347ee0bf96cc7c248195e923 \
    --hash=sha256:99574d8eabad06cc4bb3fed327b298c8a44a3596abd2d575738fa019df7ac59e \
    --hash=sha256:9a62748f6b1f9f438706f0307acbb26e6a15010ea58f202c9d2725bc6eac0871 \
    --hash=sha256:a2c5e9cec45b318917b630dc040cf197aef624d94866ab2c8e709708057123d2 \
    --hash=sha256:a3a79661404ba3d41b7c9a45cb56113246a244b38cb1393fadae289bc66b91b4 \
    --hash=sha256:a44a244867cac106cd326dd0a04be0850d2b8af3b1418ed7aeb8146d13aba360 \
    --hash=sha256:a97df0c52c966ae8970ac0899ae75d81083c5400eca267de2608ca0f13e6e118 \
    --hash=sha256:b121de63e2f92704b6b9881fbe69cb3eeca786ea882379b59ce80b8012c1bd8c \
    --hash=sha256:b801300d65859adaf611c9c0a4cb39bd3cb1713b60b974ad20650a8a0f8af2fd \
    --hash=sha256:c2bf4444a7e86f109dc03e28b2c98eb6671e2eb95e6057c25043d25684e337e9 \
    --hash=sha256:c718bf97a92a6dea97fd1062c3b9f9e2e83cb9cc926e752289fa4ffff41738f9 \
    --hash=sha256:e25d4a886868c5ce136d194f308bd690e1335aebf6b8bcae3511b0becdb3a65a \
    --hash=sha256:e2ee5f01f84996109405759cba8bb92a16455c50deb6526a535ab3b8d5f4e326 \
    --hash=sha256:ec196b35270263eda71fc3f43bd31a89b778c6787f19872df5abb9d4264057ff \
    --hash=sha256:ed1e19bfaf79565b74e3b0a45a0ba6d05620e68d5a5b48a8193c2bbee7cf5484 \
    --hash=sha256:f71221bbc7707e3fad920d0478db9350791d4714ec445299ee0d56559fbc156c
    # via
    #   -c requirements.txt
    #   streamlit
pycparser==3.12 ; implementation_name != 'PyPy' and platform_python_implementation != 'PyPy' \
    --hash=sha256:a076f3f489b39b43ed13563a1dafe42447445bec2e294154ec5c57fcdda4c85e \
    --hash=sha256:f03387877eab82ce01bbdfd0ba7252ee55a90b1c708d5129e2ce915475cf1db6
    # via cffi
pydeck==0.9.3 \
    --hash=sha256:695775cbfe51f5fdffbd9735ba469987fdc5efc96bc40a0ee4808170509c78b2 \
    --hash=sha256:d8a47c11c81fb12d51b1feb42427ff4f0e13cb599e48931021b2cba98b6849a6
    # via
    #   -c requirements.txt
    #   streamlit
python-dateutil==4.0.0 \
    --hash=sha256:a5e246f79eb80475e691bf93862cead98decd8a498cf53ba0516fcdc0f50dc1c \
    --hash=sha256:d7295ff14fdc0f92f662100bfb6c551d160ca090f2939f1ec5b9794265c03f06
    # via
    #   -c requirements.txt
    #   pandas
python-multipart==0.0.34 \
    --hash=sha256:b998ae90ca6e1e363261ce2e0e230281b8af53867b757970abd69ee9edcd843a \
    --hash=sha256:ebacd224bd686eee2f9aa1066a657affe07435a185834e05e5235e2e59173e91
    # via
    #   -c requirements.txt
    #   streamlit
referencing==0.37.0 \
    --hash=sha256:381329a9f99628c9069361716891d34ad94af76e461dcb0335825aecc7692231 \
    --hash=sha256:44aefc3142c5b842538163acb373e24cce6632bd54bdb01b21ad5863489f50d8
    # via
    #   -c requirements.txt
    #   jsonschema
    #   jsonschema-specifications
requests==2.34.2 \
    --hash=sha256:2a0d60c172f83ac6ab31e4554906c0f3b3588d37b5cb939b1c061f4907e278e0 \
    --hash=sha256:f288924cae4e29463698d6d60bc6a4da69c89185ad1e0bcc4104f584e960b9ed
    # via
    #   -c requirements.txt
    #   -r requirements.in
    #   streamlit
rpds-py==2026.9.1 \
    --hash=sha256:00ba2d8c7dd4ee537978ddf4b3fbd712bef2d8751603f7f3146b3f4287768e25 \
    --hash=sha256:01445c8d194aa032a08e944f16567672da1c62dbdbefd8b6d0693032e290cf68 \
    --hash=sha256:028ad274ea951dac64491b5d1e65712a4aeabfdbdb9fccf797b57bd899b0c495 \
    --hash=sha256:0483515261947e4e8b8e1375bf7463e7eb6ccfb3d86e7b554d90cd5285f20f32 \
    --hash=sha256:068c37bba854ec2fe42f7365c640af11dd9895890ccbf2df5070d0c059bd7f96 \
    --hash=sha256:074a4d198bc34d9a8ea425114fc3ded6d11ec01f6a314a8db67454a5152d8834 \
    --hash=sha256:07deecbfce94c78473018bc7d10b337cc651d12df87a1eb2cb3e4024bc9c33d0 \
    --hash=sha256:08dae4a4095150a7c4545a1fb40b98e1ab1744fbc2770d92c977b9dadaa49ab6 \
    --hash=sha256:0da298fb372dc192610a4b9ecbc68a0cd8b675bbbd1fc519d01b41cfd658333e \
    --hash=sha256:0f045bb053c9057720d72c56dffe30dffdc05997b2897a827b9325f0ab6623fa \
    --hash=sha256:10e208f2425d973938afcd56e28a7c4be32e27b6a60b5d381f49fb9d8acf9759 \
    --hash=sha256:136a1c3fe4402b7008bc81cb62ee538481795b61a7e83df88dff3b3f02b726ff \
    --hash=sha256:159a7aab5c5e8b112c8830f54717ce56da1252ebdbb526f5be2df2309280b9e7 \
    --hash=sha256:172e47169583f46ce118cbec68e6795d0da0f4606b488b6434f8276bca0a058c \
    --hash=sha256:1c2d1f6da5128eabf34e963d7163a818846075a52568250d006c4c953b40f903 \
    --hash=sha256:1d55198263bb51f557550c6ed2e6d1cb6a6fed6eb5c9120b741c5926bef8a45d \
    --hash=sha256:1d77b649e6f7cdf12ca5c2a98dad0ad37f9ea9b6f960408a92f0cb12bb3d04d9 \
    --hash=sha256:1e8d4d79d828299bf44a55db22a9388ab967b49d17132c88eab0f4360b48da8e \
    --hash=sha256:22ffd29a63d71fb1b81552c21f2c2b734949b7ac751a9be70675a939a900839b \
    --hash=sha256:2693b2728bbcc48d09a981a356954b0c47c53ff25b545856f28a889ea619f69a \
    --hash=sha256:270bdcdaac5d5b6f73c5e22e7e135c7f2a50e789f71d9e241d5be8d90026e19a \
    --hash=sha256:2711d29b653b3bce48a63d18b9c6b53274669e6d6c4094dddeb4d9a0e45128b2 \
    --hash=sha256:2c16ab111bc27c646ba8aa005d0527754edc538ebb636f0b1bf8e244b48d1945 \
    --hash=sha256:306ee1850d8105b5baf977e78d45fcadd12c1a54678d614c9baf217708446e91 \
    --hash=sha256:3231c4c0e521dafa5be0c9f114ee2c2ad46650836f2d72caa86801950c3e7044 \
    --hash=sha256:3890a6aa36e6baa53d5258a2a25d3ef8b37ad165a6ab27a892d7c3e3a432cd69 \
    --hash=sha256:3a72c11530d71abfb66c8d7696a2f86c43e63fca8b948f1a784ac490f4ec688e \
    --hash=sha256:3b5a6f40f0a1486b4b36c888123afc67acdbd9f33235927acf5ff295429a0ba3 \
    --hash=sha256:3c91c210ae7645626c608400e3519b4a642f837cce09ca830db3beb2e9f274d4 \
    --hash=sha256:3cd182d7291d29b92c521a0069d9c01ba6193628a9a105531d11b40a6d731a33 \
    --hash=sha256:3e524c7874ac72884d28e16dd5b8d839fd09e0fe76b020d3fbca23212a7b8c52 \
    --hash=sha256:3e93b2cd69a9830be33e03945cd7cda940a0a8bfcfbff41d6144f0cb0d3d8bd9 \
    --hash=sha256:3edae8c5ddfdb6985d49ae9d150516e5076888879022f91a26c2de9276ce0bdb \
    --hash=sha256:3f0e9ac28fc067d4d34b88ae43c48e9489455c97fee9633d851f7eeed5a05d35 \
    --hash=sha256:42e75466f83cd43f6026c81eab74246efb2bdadafb307b85700632d06c68f299 \
    --hash=sha256:44b32a7c4f0da3d28af31c259e38ddcff096f855e205ed0671d02fcf44f1ea1c \
    --hash=sha256:457866b85daf5034296666168b84a69e0b2e89dc4f1af102b46f6448a60b9063 \
    --hash=sha256:45bc6bccf78b20fd834237d18db64965d7ee68ba7f60440a26c7ab71e7b8d51a \
    --hash=sha256:46d80bc76b51a6c24f9944368c28d38b8bcbcea1da4f2f8d3ebc31a67e8c6ec6 \
    --hash=sha256:4793ef7f78268b124b73fa933440f01d258bbae01de9fa53e9080c9ab0425a12 \
    --hash=sha256:492e5e428cbe126221611f47e068f01660352feec4ad18bc0f5ea9b2ae88fb14 \
    --hash=sha256:4b26b03d9d2658ee2fa234f8f4f19f38a09773fe5261028025032e26d4d35af0 \
    --hash=sha256:4c0d2cb595a420b34d5086db0add011e26e2c09d6a024afbac4228bf8f863a30 \
    --hash=sha256:4cfaf02209061880210819934de2f4f6aa83dc04dafe6770276acc240a56da31 \
    --hash=sha256:501909f2e4a1e2dee528ef766fe3c469060ebc17e54a8383d404ba07a81a6f02 \
    --hash=sha256:50906f5aea24b5a865cbd0a589698288631d9f3a54c3a937c83aefa95a0d14af \
    --hash=sha256:54ac2158a6f96cfbabff0b2eedaf94b90c5ec7ca8317fcadc61e1c2b2e0ff6ef \
    --hash=sha256:56c6952a9b15047466d0c2347c446a761d4527f89976156341e68f0ce5cc08b0 \
    --hash=sha256:56cd8b3f77d7b6812f533b662186a1f28316931166ddc00fb893b1b0db7e9888 \
    --hash=sha256:57492a550a1d88d29d003247e5f78dd8cf04a701fac0e4c8db8745a6d2504e0a \
    --hash=sha256:5943980471829f6de242a20b109de3111ba6b77e3af0ffc587028ac854b05e6c \
    --hash=sha256:5c6ee90dee3e85e055ddfd502d611643d9b0fd94c818220bda84ec3dacd9b27b \
    --hash=sha256:5c90e7fa02e8f5de0d10c17595c568ada48c5302e749462c0ea1a4c362111a86 \
    --hash=sha256:5ce8943f79c2210f7abcc28e86367b03b28d95027fd01c46d2472373ae70c86f \
    --hash=sha256:617f59cde379b4f648a09797b7f683d04b90a46344cddab85639da5aff0f5531 \
    --hash=sha256:6307a0da524939decb8ca4a3933b8ab62525794411d6984fca6726e732804af6 \
    --hash=sha256:684fd492fff4fead00587544e059be2bbcb6f93454f21fa2a91b66fc7508be82 \
    --hash=sha256:6b5b393eda5ea42cca1c1a6665f2a4882b4fd5d1777e41ce0545a107fb008c9d \
    --hash=sha256:6b723eb406dec5bc9ec516c73ab9c3239a3284e017f7eb89ee2b3258bd504fb7 \
    --hash=sha256:6b9bf3135b4ad5981df9a73d71a35272d650a2985ae9c2746357b24d59de2448 \
    --hash=sha256:6beb738155fe8ab8091afdfa5a3226b21c2b1593f1e50ebb90eb25b44dbc0391 \
    --hash=sha256:6c0dbbcc19735fe5f8b0a54c07659d154a9e69f47e15d0a6ab7299215daf62cb \
    --hash=sha256:6cdc537c8633d7fd92a82e2e0d2ab74320a3f63d5e59fb9cf08711e08fe151c4 \
    --hash=sha256:6eae33003518fd4cb4f83a218d5371469dd3001aa3b87128c005b07762f7fe5e \
    --hash=sha256:740d0a99cf9de0b17a3943388e9294a59becf75e7c43421f387bd3c7a9901f7c \
    --hash=sha256:75c38c50ab9aca840225d9a9a3810bf11d04bd5c1f186cabbb8aee56db3e9b15 \
    --hash=sha256:761fdae6728ceb99ab182fad2f0cc1e262f610834dc891aea1d1a2a2e634776f \
    --hash=sha256:7664419f27db41d4f1c43a78dccda7dd6e8ef2428df3ee01d0c2a07a6b071297 \
    --hash=sha256:76d3af9732d2dab69f28179b40ba2d87e2f1d5824b4a694780aa787d685e8f36 \
    --hash=sha256:78326f4cb4427a56ba4996c0762b63be45f06b85f086526420d2b3a66e40f84d \
    --hash=sha256:7868b85224291c6cb6759f9b5adb9745f486d226f62b16a614dd5a2a5ab2b35b \
    --hash=sha256:815d26356930846a40c7bc1366e7b1b0320ab8a063e66c11298a208bed0fd237 \
    --hash=sha256:8171b44a054e5c67fd748ada04187f1250bf35b95f85e52ab64bcf3331a923bb \
    --hash=sha256:821b2755db9194409254012f429c56643416fb96ef9be090be82ec8826b7f477 \
    --hash=sha256:837c6b305e26fe0f75b15c92cf3b2ba29e0ae19dc40b1c557b026cb426347d0c \
    --hash=sha256:839dde845559254f34885267c6878f60d61d5205180226d976fe488d45fa128e \
    --hash=sha256:84a6ecc0c940169190d2c23bd969debd48c94dbc855acd60188a68d71d421608 \
    --hash=sha256:8601470267d938bcb7f3ab1a336100af51a4fd5b6ed030ef52461bb3ef5e7e07 \
    --hash=sha256:88b5268892fde430d5531f95bc560b6efbbd67c929662c586afd729a96e7461c \
    --hash=sha256:8aa5dda18d39b6143eb24809d158f9252c88f402749b6f1b62a506cc7d96cc35 \
    --hash=sha256:926bdd3e3b5998ddf70cc64bc8cf57209571f9044542913afb673799fec77dd0 \
    --hash=sha256:96beca19ec79de272e8668585380ff9092c47077c1d7a1e098e00bbd921f4785 \
    --hash=sha256:9a0460d43603d1fd9ef59c30278531e15d78581721ddb538fa560aa7817ea4ad \
    --hash=sha256:a03d57b86d2a51d0a66c92177e2be154ad015f357791d306e714569999cdb4cc \
    --hash=sha256:a36b70596407634ca82d4b989a3729074a008537a0522e4c8046a67c729103e9 \
    --hash=sha256:a3a52a3ba86436ab3aef510fbe21512abc2ddd1993005dfe50514bd2284ef025 \
    --hash=sha256:a3dbc5ed9514908d5046107d7b1346bde71eea61de6e0e4919c19354f97e769f \
    --hash=sha256:a431156bb41865fc14cd5d79bb9d7bbed83110b0159e34e62ae30951f96c0009 \
    --hash=sha256:a575404ebc9cf2e91edd32eaf570ec1430eb900d4f56724ba7dd4bc1fc9c176d \
    --hash=sha256:a5cf77eb04f20b720be95265a3e00eb2a14814074255cc27069c551b2db53118 \
    --hash=sha256:a8763f20692da7df39b0afdd1ba3042b004c50a45994f76c2d9a25641f7673db \
    --hash=sha256:ab4b2fda7c2b542f7f9d886cc6a838c5079d2b76f72e6081411faba11adde2c9 \
    --hash=sha256:addeda51556dac7c1a2f14cda62db8b621cd12afba3091d03a96c72932387eab \
    --hash=sha256:b242c27c8f836305a4a72df9cdd564386ac57b807bd252a063223331c9316b37 \
    --hash=sha256:b4f062343e7ad3fa94f2c66e5ae667dee47ee74dd41a9057c4fbe163236a123d \
    --hash=sha256:b5b8b0753718d258fd454283fbd57e14545d3b40583fa672e27cb4f987626bcc \
    --hash=sha256:be3e47e2d91aa3942ff9bf4077a505226005abfc39b6f7554a91c1b9393986b9 \
    --hash=sha256:befc2d6a953e563f8a7bfd87a42c22ebf8a3e980dcb7b6a4d17b70b0e914e8a3 \
    --hash=sha256:bf35d0568abda97233239ce32896d3ad53fccc537832c104e30c94aa5fb93569 \
    --hash=sha256:c933c6678c6f116ff8af47a4c6db0868b8ace74af0343016c0ef00f00272ea69 \
    --hash=sha256:c9d1aca01f49170fdcf5c92761b1fafe97f554b721ca4570c5949fff778f0d4b \
    --hash=sha256:cdeaa99ce822dca76cfb1b993e9120c5ea212f2eb66d48950ad63c349668a018 \
    --hash=sha256:ce4d4f52e2a4324396caddbd45a97d8d7be5f42edd25d2355282a9c34f9b2f7f \
    --hash=sha256:d1028417bb44037eb3069c1009bd7b7277212876cda22fbe565b0bca9fab6d2c \
    --hash=sha256:d151e148117294133bf8af7eeace085e7e87432db15ab6adf640330298a47f6f \
    --hash=sha256:d7841166b7fa64c9c56404617ae4341448847482d45933b13135d26c130519e5 \
    --hash=sha256:d7fca4eb6df565e2a928f1c7dad92d27db8f9df0f449e76423ed5d7e713ed445 \
    --hash=sha256:d95a354e02393eada6d7351184671aced9d4cce109dabf927cb7aa99624352a1 \
    --hash=sha256:d9edf30457d74eebfd76b045535e36f1cd89062566a128a0db2145ca042d787e \
    --hash=sha256:dbc2673f9223d420c91145599b3ba45a8a50c207d1976908e5fb5ddb0c9b9429 \
    --hash=sha256:e01b3c878c8641913e688edd1b3f08658c6783d29cf6b826bd3c0d1ae7a1ffaa \
    --hash=sha256:e21c1429e205828ea886a2293a4a2c8e01f4c25d9893ca330e97a6cf73f52e7b \
    --hash=sha256:e43d4a1f673e8a1cbd8533e809e02b4bf9d4f2280269bb640436556312121250 \
    --hash=sha256:e6d198bad4e49dd6732fbd636e2fc5c082f45c8cad0b4acb756b00c82c76072e \
    --hash=sha256:e6ea1cda8d8c688278430e4268a42f5e5da3bdd74578dfadc0820c3f1766ce83 \
    --hash=sha256:ea394a937f17a54c51239348bdbe2e3518124c8d4a8951ba04a311d3095bd18f \
    --hash=sha256:eac2f5dbafd585dfe31f86a23ebf0d3ba480a9d49ebc87947267b5608d4ea0cd \
    --hash=sha256:eb61be926bb81567c1f48bdc8aa22b9855048dc2efd53871f9f7e6e9a5632346 \
    --hash=sha256:eba5d173f7d5708b22a93815017a4611873ed54db9f268077c0dd1ed99cfc858 \
    --hash=sha256:ec450527cbf485e13c8d3602a54f428ab0432fdade0ede75efd74b735421c871 \
    --hash=sha256:eef6a03b0b6d08d0835ccfa8ec8d1bc70525e3801387567137b50c557695e6da \
    --hash=sha256:ef0d8c843e2827d6c120ab4687e9423fb1d893db1df27b7c1506615bcb9734a0 \
    --hash=sha256:ef6b65b03247c54692ad4fd9ee97cb772781927db72e3cb05e70b3db6d1ff14f \
    --hash=sha256:f3d6ed6a98cfd19155996605474982cc470d7601746a6439078f1a5a3fa8b050 \
    --hash=sha256:fce4b85234a0cbad67bf8e6e1201ee815d172c9aebad75f25645bc4d834f8e31 \
    --hash=sha256:fda1d96e542c37b6c804547dbf489c129fe7c97183a76a5ec275909ba1a063df \
    --hash=sha256:fdcd198979b4ecffcc1beba366a7fbcf4eb41243691a82fe52ceb0b902f09c12 \
    --hash=sha256:fe5ad0664ec772b02c45859041aa17655709cced7a31005817fbbbd988c25567
    # via
    #   -c requirements.txt
    #   jsonschema
    #   referencing
starlette==1.10.0 \
    --hash=sha256:478c0ab3b4ced6e82719849c118fa406f0278a3499c1a898cd15cd31bdc38ce4 \
    --hash=sha256:b8399098d4c1e3522734f7235dc79b1fc967f96cf139c81e0fa30479e0685f9b
    # via
    #   -c requirements.txt
    #   streamlit
streamlit==1.67.0 \
    --hash=sha256:58159dae1199212250bfa5fbba0740996129003266c2c37d465151ef76c48f3b \
    --hash=sha256:f29da87c443bfbdfc52738616e3d65745d438e718da8faf69e2be0da1e52ce64
    # via
    #   -c requirements.txt
    #   -r requirements.in
typing-extensions==4.16.0 \
    --hash=sha256:481caa481374e813c1b176ada14e97f1f67a4539ce9cfeb3f350d78d6370c2e8 \
    --hash=sha256:dc983d19a509c94dba722ee6abd33940f7c05a89e243c47e907eb4db6f1a43e5
    # via
    #   -c requirements.txt
    #   altair
    #   anyio
    #   referencing
    #   starlette
    #   streamlit
tzdata==2026.6 \
    --hash=sha256:0a10eec6e13ef16b627fabed9a5f2ba61a62b1c67f327305f4e7e412a70b4aec \
    --hash=sha256:85d2cd9c09f81f0bb29db27759fc83af4f1e620efb814f8c5bf8b4cc4feece6d
    # via
    #   -c requirements.txt
    #   pandas
    #   python-dateutil
urllib3==2.8.0 \
    --hash=sha256:0cf3cae568d36aa9576b28dfb35f11328f1cb974ca7647d9475ebb86c75ac6e3 \
    --hash=sha256:63bf2ead4c879426ebf22ef2a781eeb4aa3b4ae798a0435506f8687fd5bb9b63
    # via
    #   -c requirements.txt
    #   requests
uvicorn==0.55.0 \
    --hash=sha256:b65ae5f0f30cdcbc26a104b93d7d19723aa5f46fec3915a6c247d5795449331c \
    --hash=sha256:bee604c5af6e15fb0584913c632b222c09db1048c26fc05053203207c4b9e37d
    # via
    #   -c requirements.txt
    #   streamlit
watchdog==7.1.1 ; sys_platform != 'darwin' \
    --hash=sha256:05e85c22dcd53f7152d1e03e785e241341d586b06a5115be7c0ea86436ccc1f6 \
    --hash=sha256:09c29980d0469b0fe25a3de78f7314e56b224ccdc9c97ab736508b3ceb8a6327 \
    --hash=sha256:0a1a1b53d30f158ea85459c7aaa5f746eabe2d4cf6e15273c8a0e9d0bb53157e \
    --hash=sha256:0a37521b6088d81df2f4d94dc2cb10b23fe873c68f6fadadd36dd9bf83dde736 \
    --hash=sha256:0c08c2a48f97ecd3b6512e826472e04c488e7d5c4dd1189ac2854f98eee24f5a \
    --hash=sha256:0c3d34267f0c4a9397c3891d3d40a0c75e7dcb5889266788e99bd3c878e8eedd \
    --hash=sha256:0c7c72fc3cd4c9fe1e9bd356b4c22ba999a95f32d0199b41b22b53b17d2ecdc8 \
    --hash=sha256:142578ea0aa0b9d607d508b0490d8591ae1b6852de8bd15bc23ee495c50a6a0e \
    --hash=sha256:1f44c085c768470930ebfa31c7159dd506fb11cf1db0761fbf57922f59b528e7 \
    --hash=sha256:30f127042a876812f117a17e7fa52f66958a157e3deffef87fbd0001bcd90bb9 \
    --hash=sha256:31a0e81dca2cbe5f1f2d46906277ae3aeb64cf9506d60cf10fa9ad00cbdaa6c8 \
    --hash=sha256:3287e8f628a1c333c342898c827aa32554921f031e0d9b1c56122c24ff1cf590 \
    --hash=sha256:32b4c6b7fa0700782756b9faf868071c2a95249bbce48df5c3e0840b98fe8af5 \
    --hash=sha256:3b4deb56b2245715f48fb4355fe6ba2bc02ad55384aaadc280a9a832d7cd6a80 \
    --hash=sha256:3bc20dfaf25567fff733f9108f74fda0a32925975ed9bc07118f153730ae5f6f \
    --hash=sha256:48fea86f6656f64276146d256dbed92ed81bfc0b298b45266a633985d860ce0c \
    --hash=sha256:507a75e3df6f9ab8a063d3660424f09a0d6fa99b45fc91017a0898494da82c31 \
    --hash=sha256:507ac844f6f9d070e869f0967601c83a962f7ce138c227592bdf6e70e65ce5aa \
    --hash=sha256:536064ddeb3671534181004a45867d1abc32566f45054910772c4eb7e14d945d \
    --hash=sha256:5e161c1d97c6a9140e6713b75eb5811845998cf8f57e02c23444e6951488524c \
    --hash=sha256:61821b550c888f2268090a7b590d11506fcee98a41254fe69d8bfc94660feac2 \
    --hash=sha256:6d23d2423ab0043a2aa10a758a848f4d0b36d90d9c774b168d6988c51718ba14 \
    --hash=sha256:7bc7f4389b1634e874ffd0d6c84c9680c6adbb48c3aece8e087bb25ee9b93f0e \
    --hash=sha256:7c5bcc506e648465338dcef4134c7db0f90eda65610658c63d26224008869a9d \
    --hash=sha256:7c7838dc644664f750a25b1a273a9c0cee7978a0adc903915dc13ff74225e9e4 \
    --hash=sha256:7d4eabe2b5612b1434c7da3db517f6df38cc3ea50fd7907d571ec44bfadbb305 \
    --hash=sha256:81ebb0e3ed6ec1d546498908a365fcd702db34cf096b8be88c239565c9668892 \
    --hash=sha256:896e9d00a11c0af24e138fc82511d5bb1e4465c0caa4bec442598e060d5afdaf \
    --hash=sha256:8b25decbd54c270e3f7f23ffbccfdd485346c95cc4845116d98f5c5cf159be15 \
    --hash=sha256:97cef4d4cfb4526f2dd215cbbfe3cafda1a22d7d1227e7da49a021cb537dc39c \
    --hash=sha256:9d1f0fb994d983bee5240fc2ec4bf4d2a7d08e15e3104c6d476cb7ccebf3f6b7 \
    --hash=sha256:9e8f9bd6d83d8231895be3a5bd8e5941520a35d9200444b87c824c54656e6a64 \
    --hash=sha256:a1ca497559d1fb32eae26f10c1fb2aca82042fed4441bcbaebbd7f585f09ef0b \
    --hash=sha256:a6a34f4da483edd01c35002c204148c6bd7a0b0a5c9b35e66776d31913d4d014 \
    --hash=sha256:a785b40ecb69f7743762663aaf0d8303b9a0ea6372710f38fe390a912507fc46 \
    --hash=sha256:aae3d997730089bdf30ae724122cda4617f58a40603d63a3495ce48d2b50ba0c \
    --hash=sha256:d03720ed1d49845437cb8c1dd91eb04269ad031edcd3b85b28687bdc59a91207 \
    --hash=sha256:d1e1bac43768d0e413256a058d4e28024489cf4a9ef9835a2ba29b936887ebc8 \
    --hash=sha256:d55b9572480f8a0d3f644a854639f97e578cdf6ec8af0ecc3aef2336e252657f \
    --hash=sha256:d7dc3bf0c3417c002ee976e958479c54d8ca18cbb3532fadbe69511fa389da15 \
    --hash=sha256:e578a70a2f3ba5098be61c41d45ceff3d377436d18e18ee709424229ffb3825a \
    --hash=sha256:eef947410157eabb213dd987c04b102b2f4769c3e4d86b627d80a2d35ceba224 \
    --hash=sha256:f221e03057394041166cf0562d4a7bdc19330a68e3b852f4df208e4889b0e175 \
    --hash=sha256:f6e0da274cc1610b37ff7afe0c2a2b454308a0684efea0bfb7bedaa530b08106
    # via
    #   -c requirements.txt
    #   streamlit
websockets==17.4 \
    --hash=sha256:00ad98e4bb0df7a6711c645eec16d5a9fdf99f0692bd4f5b6cb85a68677ba8df \
    --hash=sha256:0132e3cbd3f5cfc1ec77588961b302d72a02e2603b82c2c23fd5fb59dc4fa206 \
    --hash=sha256:023dc13bdc42a55e152acc81c39c90ec6cc4159ed17d23c6d73460fa2a73ab16 \
    --hash=sha256:02f380df26de14999ecace203fe1396ac14d1c6132afc7924eb6f8c8b646c69d \
    --hash=sha256:03ddf4eb76ced8725dcbb000ff60b0fb8d7330ed011f6dc725a1925c5fe02051 \
    --hash=sha256:043945a43873c7c11a3f75238d475c95f902e967de329eb8763704546cfaa6b6 \
    --hash=sha256:046ed16d3d83d64594e4a40655fef061ccf36059d8c30a01feca8a9481fe13b8 \
    --hash=sha256:06ea46717553cdd10f2682126cf7a66e91c8ed17b6969f4a95e94b4e01d06188 \
    --hash=sha256:09d3939b70df0c8ad2da145ebd50978bccaee1d565e838b0e7921a34d38571eb \
    --hash=sha256:0a57b99f2e28922b5a2434317580fd23fdf118caff4c5b752f5452836426205a \
    --hash=sha256:0c22a9c6b2349204f56123dd0ca7779e989d68e336d0dc02ad823485d44925de \
    --hash=sha256:0dcce83837328e6795225ead920d3aa8d867cc9d6922aa558b0e9111599fdbb9 \
    --hash=sha256:0e51546a3bedadd80dfa5c2efaed840ac51b8632d8db7f9f502175f5349382a9 \
    --hash=sha256:156221ad7638b5abccefd6f798916bf3f8ffd6ac51480eb4ba5b05df914ccbf3 \
    --hash=sha256:16550e24ac22c27e0a728100d8de196b5f054bab6748ef9f0b168fb8b3c32e35 \
    --hash=sha256:18d3710becc612ec6f0229425bd6495133dfcbf30f7b6569585acc8ed2f1b452 \
    --hash=sha256:1962f3bfde085af18878f1bb1aafb300c9a6ac33da886d0b0d97e33c9ce7a222 \
    --hash=sha256:203e42eb77e06f85778a908b34c5ad032f34e98a68ef33920d6685c1e65a9420 \
    --hash=sha256:2103982762460a764a7ef0021443bb471f46d45ecc6858276e4fe699ebac6b94 \
    --hash=sha256:25eb661d8ba7e2b85ebb4e7a1bb9f6a3280910ed10b84330a7abfb5ed32d2764 \
    --hash=sha256:29b615c2d5dd883f89c107a782681b73a7aa8b2bd894130310e45eb09b143913 \
    --hash=sha256:2a9cb5bbfc33b4ebd3c8d3714d6e09805437f60a14977774e4bd11b5ace46c23 \
    --hash=sha256:2b23dacf7a8a88afe92f77bcdbf4cf043a84692bac2f2da02f4011c687e19b48 \
    --hash=sha256:2fd562372d4afaf18d1c7f1c68e39bd32818bb16d5f57f778a4a4ed88eedcaae \
    --hash=sha256:32110d954d9d0e51f36edb0396673bf4d35193a0a80ba7013bf7f7d58a33ca07 \
    --hash=sha256:332b88022d0acd47c44158bcd43f47f14eaddcd979247f242b1a33291c45cdd1 \
    --hash=sha256:361f9a21a33191d5287e7a75f508fc3b9bf47aaffb0241198d6b7be3384f294e \
    --hash=sha256:37ed7782972545e67d97ef9a172e9499d25459b1e32cb99d1c2a30c572f2441b \
    --hash=sha256:3acc45494c08a4d27375a2c28474537f68910219f42624a08011221b04623d04 \
    --hash=sha256:3b76837cd051d8875913f3934b27205f7a592f78b8a4f4a1f3abc36a2420c5bc \
    --hash=sha256:3b78b39377630a70aa2198e5f03be416e690364a046b1d8af80a9263733083d0 \
    --hash=sha256:3d27153a0413696767b98b5d96173a2a7e27cbfca02000a6069cea7b977765a7 \
    --hash=sha256:3d512e3a6c528c42ce220ed9c3caff83c6fdcd98a1b98249f08ccfc66ad111b1 \
    --hash=sha256:4073ab7cefe5a2e7dc368c1f01eb27716dc8ea8f1c69e9b7725ebce05aa53cf7 \
    --hash=sha256:42d7a6e818214336cf7af9a3aae5c6923f94f09fa07ac5aab98268ba2a98a6d5 \
    --hash=sha256:4441d655a53185ef1b01b1d42ad9b3a96b905110a9219043e3fdaec855ba3b6e \
    --hash=sha256:47beedf07a706140b50786457e082497ee6b5970c41e49bcd1572ee3f4c73f80 \
    --hash=sha256:48c83103f82fce36191a9e3a8a80731d4340e2da544eae8c5aaaf6a45280e7d0 \
    --hash=sha256:4b79ea31cf277c72d2307c6cb8bd32a2c151959e80a2f24fa85df620c5f2860c \
    --hash=sha256:4c792e6cce24d08f92199d907785c9e64f74c357deeed3dbaf7d699ed5930b64 \
    --hash=sha256:4d2636a5b61c69e32db0e74b57073dd4a66f1ad195e9398c5f01bba41090deea \
    --hash=sha256:4fb2db1f649b6464711846b5bb9c1611bd906ce939d9460cbd1fa419552cd6c3 \
    --hash=sha256:506623128d7a55b726a5a46e4c9a8eae4c9dd0f04ff60b041fe7df85b9d034fe \
    --hash=sha256:51adfc30f467077293a6695d8149bcef501c0728386f3a491054f835dadb60b2 \
    --hash=sha256:52c31d123f5adf14dec694c2a4036bf42c523df7cefc641d31cd05653de56e49 \
    --hash=sha256:5830f94a7190a33e55d06d89242ea951ee2009c3a27fc31538f3ac9386b27edd \
    --hash=sha256:5cec3e7fbc911ff4fcf43b24aaf1b96906381ad36030f42897def3ff4b78729e \
    --hash=sha256:5da7f7f1ecf866186f195f7ecc374c915e1838496b86f2f3b41da27c798a25c3 \
    --hash=sha256:5ec906bb21b35e66cfdcc2ea0133f249f52b7d89e3e45ec8d2bd2d84a0255d7d \
    --hash=sha256:5f772007dfba8941873dbd276b6a6845428cc740888b5c6c37bf483b1ea34b42 \
    --hash=sha256:648adde345cfd13335342e23cfe94871c7f7f55a43fb254f3b95acb071072968 \
    --hash=sha256:6531540aa63e6864cb0615a3a5da70ae03191334507852a5385320bb7916df3f \
    --hash=sha256:6597a1f7413189b4bc58437babcdf39b79da416e5c477ae98323a88ecc108188 \
    --hash=sha256:6686d29eaafddeeab9e48af92103dc0d26161035faa4be083b8b488f1ab47219 \
    --hash=sha256:679eef0123861ca381dd8fd9bdc1920e87636ac55eae6cff875c53dcb05fbcf8 \
    --hash=sha256:6afc32a7a1a40b071070419537df3559d26907086556769683fa97b7b6e90fd5 \
    --hash=sha256:6b061ea7ca94966af7cd7a87cb189ff15972c103244611a2b1e8408c04f1dbe6 \
    --hash=sha256:6cf4c002268da5c11cae9083aec71ac943bce9d95e0f83c8bf9a95a3ce421fbb \
    --hash=sha256:6e6558efbb256b532c9f06a21ba42bcac729718e365c505819f181f25e5c0eca \
    --hash=sha256:6fd8cac4907fec8302726d49e6969acfffaf720bc39b1cee23f473b81f4dce01 \
    --hash=sha256:70293c25d79d1f084fdd665894481547575e429d2a75e8d72caec2f6b6b07af8 \
    --hash=sha256:71f76bb8e59be847330b8a8d3753f85397677e128f9f9692c215f8cf721cefc7 \
    --hash=sha256:725be1aff55f1c873a79cea0f612df9dff21a9d2c2e05783665b824b8aa7c24e \
    --hash=sha256:72d0a731eccf482d5661c6711abfcd5921f3dbfbbb0789061e1918ef4bc89c70 \
    --hash=sha256:7390e060f830b3d132f484b21ac2783a2d227b682ef62bb8146e1c1b4ca0e45a \
    --hash=sha256:73b00645316121105274fd266ed54a20e6514650126d399cdea39876ab1e7b04 \
    --hash=sha256:74e46409666c358b93fce0d8c6f4cb107d8dd7cba1302a38d49adf6fa8193c7e \
    --hash=sha256:75b32cf33ea40f945f226f97bc1d43151e1a5adff21f420b5e63c468b1a28114 \
    --hash=sha256:769e4f7b090e10cae4c082e3e39b9458ec2444505df84953c16c0468b16539c4 \
    --hash=sha256:7849a096d6fdba3f2bdf849eb89f2d233a24400c92faa3efb25fa8dc615b706c \
    --hash=sha256:799c5a23126c9589cb10b6c6b54f9087246940dad20cd74bf3f06fc9ae3bbab5 \
    --hash=sha256:7a7e9321822ca59ba56fa8744c3e3f01ef74d547aafe0d383d000d7a4d11eb79 \
    --hash=sha256:7b23db4b469d9e051ac74d96db9bf61e27c9054de64f8263fefa32bf72867ba1 \
    --hash=sha256:7b4ee34acefa9ba1333f02b817982f1e4127f6f9b975017a707c4e738d7f9fb9 \
    --hash=sha256:829bcaa90be8737c132d9515d6a466e8528e3b3d050d3f3466f36ea94d3beb48 \
    --hash=sha256:8588edf317fbe4f16a949bc5a6ccdd22b6e6fd5b4745d128bc40bccf31024ce5 \
    --hash=sha256:868744c68e9342768888c7326604da2228c19bb6946aa46b5f9e1ac32ea8d40b \
    --hash=sha256:88ba8a439b2bad97bb69c38db5bf0ec16a061ee834cf0f244089186ee803e899 \
    --hash=sha256:8b45d40f07081b377f0b837ddbfba4a9ab4a89a7b569d3c095436564e767a27b \
    --hash=sha256:8c00c5c49f80a588a2c4f99d519d2abed4ce26cdca11273041bc8b7e60af60de \
    --hash=sha256:8c51ac7b31578a7275650f580aac985940985b6d2e57247ac6d5e07f2c936cd6 \
    --hash=sha256:8d148b4b295224d3a19e7bd9f02ebe7344de254b3b2c4d0628ce42ade0bca119 \
    --hash=sha256:8f32a6cb0b101170abc2d8053af1473a2a29ef2a06d7130994ee8455a50f5dbf \
    --hash=sha256:8fd30d217a4275107667fe1d4f601e2d50c797d0727148cfbb384536d65f04d3 \
    --hash=sha256:927d602fb8fb595a69e6b1ae998a6ec19851d0fb9391759456e6425090996647 \
    --hash=sha256:94622cf24e80d03054ceb69a06a86c950e12fe993ed06b933f7895232cacbc3e \
    --hash=sha256:954d43574f72be244b65f0fa61e2f814214b024f2ec849f487aa2f553f7c6e71 \
    --hash=sha256:98f16db5e79f2605194c0f899d0532005bb12269e698bf96f62a5635bcf33010 \
    --hash=sha256:9a4e95d56994a45ac76541853796720436ffe462957d0b1b89e87ff3d3b1627e \
    --hash=sha256:9ae1429ee9e52b139167ed0169757806a27ed7307e942e8c62037a9184e9843b \
    --hash=sha256:9e282f35ece8895b9fa5af406fc6a4cb42f01e1009525cf46641de584781c83b \
    --hash=sha256:9ff89e36451a19775e7556d95ebfa4a0b24b84cc87565d6b5d0ec8ea82bf3f2c \
    --hash=sha256:a0457561e8a87a6a3b509e21c35084d7d207ced262139de3f738e9676a476bbd \
    --hash=sha256:a50bd9b44dd9b7b845802030b4d88610c01c7f95571b4cbd3a1aeec17a34c9fd \
    --hash=sha256:a703f23ca15a51251fc94f1774683f5aa511588a7ad6bbb83960cdb2a4dcd978 \
    --hash=sha256:a920e99155d75d1b1c08172da8aaa7200e7b30871fb628d1631d7891a333e30e \
    --hash=sha256:a9b0026538719f7a532998d84640ab2e91ca1a051ce4b8d924fdcb607307e921 \
    --hash=sha256:ab9e4bd60796866c578e3afa0a17c98636887827a39c2e238a61989c18fd8e7b \
    --hash=sha256:accb5e9492b9bc9c9aeec5b72ea8f2ddcbefc6143d1c626fba960ecbdc89807e \
    --hash=sha256:ad2e9e152bec6c4f7e4cdb4adcea6b708400090eec04bfe5ee5b30d368ffd721 \
    --hash=sha256:adc30e5d064c9e33049e825408fa4e952f4e8a0cf4c329dc2ded72e1bb5bae08 \
    --hash=sha256:b529ad6c81ad21db2f4e3d6e33db78ce3b9f272066b438b5d673361f9282898d \
    --hash=sha256:b6c7f91520c29420639925fd1cecceac9ca07366b50c09ea24eac1cd116b4866 \
    --hash=sha256:b7ea61af293a153f2d67430038cf0efc10140caa623f2bdf5a9f5a457ff20f57 \
    --hash=sha256:b8451f31ae24620cc9372acd2728d87922f2bb0cae3fa57aed68b152844cdf08 \
    --hash=sha256:bbb6bed49f083e2ec8ae0bb21c00c7c5171ab8e08a8b008c61a43fc6c944fdac \
    --hash=sha256:bc581579885728bb54ef15000295c20e6a64a200b1b73d5cfca71879a3eb3e1f \
    --hash=sha256:bcad49104711f88b2b7c3ba166de172857d837248205e541b044a552558fecc3 \
    --hash=sha256:bfc86dff091104eec770c29ea1831dbe191968a70aa2d8ae8eda3240d863970a \
    --hash=sha256:c00f0c45851a2c61efffd03dde8fb4d594026b5cc18196c94e15460f1225f2ed \
    --hash=sha256:c0cc2cb47face4dae64bd70a9268dbebddb3e48c1b48cf6d7b6ac1471609fd88 \
    --hash=sha256:c2db7b9e2d726f7e051bedb67abcf460b84b11437b2f9fdacda7e6931dace85b \
    --hash=sha256:c44776f82b04e623eb9e1b81fcd17ac6e9808ae1ba5cdf8edce1f7c869a95a9b \
    --hash=sha256:c564d1e6531611bf87078c28780456ecc75459dcca189629fff2fe7c020d8e67 \
    --hash=sha256:c568e72f5425a74616daeb824afe28da460cbeea036432f41c6af5380b83300d \
    --hash=sha256:c5e970d3996c597186c9dbb6e77a8048737a834ac03cb13186a54999e0e1c31e \
    --hash=sha256:c634053459278cf31fb404ddb5ecd38124e4609e8b609166da621edc2d5796db \
    --hash=sha256:c63c0d7832956d5f3bb77888b93c854569d13f806289ff75c43926d25c6e5fd2 \
    --hash=sha256:c6bd2c9781915592b209160d0f017d4c7c82ad53075e6b0c24d2a89299e7f9e9 \
    --hash=sha256:c74954409ea5789f7a60daa5f94580c00ad0b60b20751c47b35c4784877b5057 \
    --hash=sha256:c7a56140fcbf4662cb263754a754c651a16fe2196cae1fd232d18f89acd30c83 \
    --hash=sha256:c7b996c02de5e032cb63dc65482b73693b7ecaa586654126be2749ddea239c40 \
    --hash=sha256:c7f66a53e9b7ec831abb15e3d9b6cee8f52d6a24cd0a374786bf46c3ec218bc6 \
    --hash=sha256:c8052c3058c402d53602583da5ddcf1a15a63ab1efe0222f47c7be59944e6463 \
    --hash=sha256:c9f8fdb7bbefc4907c2bb3593f810f2b67a2d5329e1d38724a1aa3d763cf63eb \
    --hash=sha256:cbdf4b42f4514422051889424fd03bc269be8c5d751bf39ec29ad761590bd10d \
    --hash=sha256:cc0cd4065a65ac98f3e2742ee9f314da9d224db49b07dc17d3a20cef0d79658d \
    --hash=sha256:cebad8f4796248b91fc2168515e507e5cb6b663a32befd09f3b1e7920acdcb1a \
    --hash=sha256:cf99debb17227a50620aee16647bb33a0387f5fa5418d628666c0f05745e0d2a \
    --hash=sha256:cfbbba4597f19ad717f79fd3f2a67ae7efae647bd6a61e14554e1b5ad242a5bf \
    --hash=sha256:d0acd8191c0e5a61d1c27bfa33b6ec8431982299f5d71c02129aa4f16f182ad0 \
    --hash=sha256:d0b6a9bd86f865ebc9d847a1eb0a655a0e2b447cbcde743dda97c4298415cc0b \
    --hash=sha256:d0f943b53bb1d7389d72a5380078670e5fcc34a1328142148b72d20fd82031c7 \
    --hash=sha256:d48795c7d64ca1c42e3d61fcc6478cb15a19b6ad3f9c882bc8d8dee49d4a420f \
    --hash=sha256:d8255971f6789cf0cb365e3e22b9b166eba978548a26241eaa5b7af0440d885a \
    --hash=sha256:ddab54dc0ec46ed09ef9ac131252cb5740ed21fbe6fc145f3c6fed0b575a8f15 \
    --hash=sha256:dde9cd67f18803949ebf96de8aba12b8ec5ee3115e34c75a2db85a3b0a6c20d5 \
    --hash=sha256:de29795f23833cdfb68ba45c8a5cc0ec49778ea5deb670188f4465bba5930d25 \
    --hash=sha256:e0feb03a338f8f5e819ae23a73aabb7b46fd3b73f15f7df782dd12d99e2b02ad \
    --hash=sha256:e30550965c78223439815dbdf40c93eb8931dfbf12427110dcfcaeebef76feb6 \
    --hash=sha256:e3e80cad85ba68c07c1e8d4ccc9cf51e63bf6a73d6bf631640be947bd72b6b63 \
    --hash=sha256:e4beaef2f4796558e738e15ca0b8802e35f419a9fa374a978e41706f43c48b26 \
    --hash=sha256:e6d2a185ec4ff0478089305abd833da3a9fda8803eb77325b89ebeae5585a3b7 \
    --hash=sha256:ed7fe197b8bb66eef4f62c052e33752d456d2fdda74805469d4bd954950ab339 \
    --hash=sha256:ee48728a07566c32e097d267f4d4d01b85123c9ae748a42da02185b908cbedc4 \
    --hash=sha256:ee6c4e0085bff5f6621bf9c53452584dcb91ebd993ce841e1f4061ac12b6b556 \
    --hash=sha256:ef03fb4b3685df0ed9dc6a074a090f030345cad2c23c61818da3e08e693a9caa \
    --hash=sha256:f01a680d4b66fd15cc7513fae55c673cc8cc340d41340305b7f9a782abdbefed \
    --hash=sha256:f0494d3d97502e270282cc6a1f8648cd7335b4fe8d5c452006e5b7f9d62b8892 \
    --hash=sha256:f24bed98595b9d854da8d6debaf82754abf3e8fe63ec90505ef560566814df7e \
    --hash=sha256:f42671900e0b602d05a074c52fd3d757c2f8e5c4f73f771794dae1aa4aea5f0e \
    --hash=sha256:f5b1d315a615cec81a79e2ce3a94221dc5c23e7fd4012897085d3b5e5a5638d0 \
    --hash=sha256:f5f06f59e19aa0770aaf651ce91c196fa620b35aed49a7e6c36e7335f3f83db7 \
    --hash=sha256:fcac44d917672ad6257ad64b80b5168306f168a78cab5c0612e4c699caed18cf
    # via
    #   -c requirements.txt
    #   streamlit
EOF
cat requirements.txt
```

**You should see.** `streamlit==1.67.0`, `requests==2.34.2`, `pillow==13.0.0` and `authlib==1.9.10` in the list, and each line ends with `--hash=sha256:`. Check the advisory databases again before each build, with `pip-audit -r requirements.txt --require-hashes`.

**20.3 — Build the image.** The build also compiles `app.py`, so a damaged copy stops the build.

```bash
source /srv/claude/config/images.env
cd /srv/claude/images/admin-console
cat > Dockerfile <<'EOF'
ARG BASE
FROM ${BASE}
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt \
 && useradd --uid 10002 --no-create-home --shell /usr/sbin/nologin console
COPY . .
RUN python -m py_compile app.py && rm -rf __pycache__
USER 10002
ENV STREAMLIT_SERVER_PORT=8501 STREAMLIT_SERVER_ADDRESS=0.0.0.0 STREAMLIT_SERVER_BASE_URL_PATH=admin \
    STREAMLIT_BROWSER_GATHER_USAGE_STATS=false HOME=/tmp
ENTRYPOINT ["streamlit", "run", "app.py"]
EOF
docker build -q --build-arg BASE="$PYTHON_IMAGE" -t claude-admin-console:1 .
echo "COMPOSE_PROFILES=console" > /srv/claude/config/console.env
```

**You should see.** A `sha256:...` image ID.

**If it fails.**

| Symptom | Fix |
|---|---|
| `SyntaxError` in the build output | The copy of `app.py` is damaged. Run 20.1 again, then 20.3 |
| `No matching distribution found` for `streamlit` or `requests` | The package versions in 20.2 aren't available from the package index. Check the network route from step 12 |
| `$PYTHON_IMAGE` is empty | `images.env` is missing a line. Repeat step 18 |

**Why.** The console runs as a non-root user, with no AWS or database credentials, and its keys come from secret files (step 17). Its own sign-in is Cognito (step 20.4), and only members of `gateway-admins` get in. See [9.5](#95-spending-limits) for the limits it manages.

**20.4 — Write the sign-in settings.** Streamlit's built-in sign-in reads the `[auth]` section of `secrets.toml`. It uses the console's own Cognito app client from 20.5, which is separate from the gateway's client, so the two can be changed or revoked on their own. Step 24 mounts this file into the console container at `/app/.streamlit/secrets.toml`.

**Run on.** Gateway server, as root. Have the client ID and secret from 20.5 ready.

```bash
umask 077
read -rp "Console app client ID (from 20.5): " CID
read -rsp "Console app client secret (from 20.5, hidden): " CSECRET; echo
COOKIE=$(openssl rand -base64 32 | tr -d '\n')
cat > /srv/claude/secrets/console-secrets.toml <<EOF
[auth]
redirect_uri = "https://10.0.0.9:9443/admin/oauth2callback"
cookie_secret = "$COOKIE"
client_id = "$CID"
client_secret = "$CSECRET"
server_metadata_url = "https://cognito-idp.ap-south-2.amazonaws.com/ap-south-2_2CeCsxpKM/.well-known/openid-configuration"
EOF
chmod 400 /srv/claude/secrets/console-secrets.toml
ls -l /srv/claude/secrets/console-secrets.toml
```

**You should see.** A file with mode `-r--------` owned by `root`.

**Check.** The `redirect_uri` must match the callback URL in 20.5 exactly. If it doesn't, Cognito refuses the sign-in with a redirect error. If the sign-in page returns 404 after you sign in, the `/admin` part of the redirect URI is wrong for this console: correct it in both places, then run this step again.

**If it fails.** The client secret must not contain a double quote, because the file is TOML. If `ls` shows a different mode, run `chmod 400` on the file again.

**20.5 — Create the console's Cognito app client and open port 9443.** Run these on your workstation, not the server, with the AWS profile from step 5.2. The gateway's own app client is not changed.

**Run on.** Workstation, with AWS CLI.

```bash
POOL=ap-south-2_2CeCsxpKM
aws cognito-idp create-user-pool-client --region ap-south-2 --user-pool-id "$POOL" \
  --client-name claude-admin-console --generate-secret \
  --allowed-o-auth-flows code --allowed-o-auth-flows-user-pool-client \
  --allowed-o-auth-scopes openid profile email \
  --supported-identity-providers COGNITO \
  --callback-urls https://10.0.0.9:9443/admin/oauth2callback \
  --query 'UserPoolClient.[ClientId,ClientSecret]' --output text
```

The command prints the client ID and the client secret, separated by a tab. Keep the secret out of shell history and chat; you enter it in 20.4.

Step 8 opens port 9443 to `ADMIN_CIDR` on new installs. The `authorize` command below reports `InvalidPermission.Duplicate` if that rule already exists, which is fine. Close the old 8443 rule if an earlier version of this guide opened it. Replace `sg-xxxxxxxx` with the gateway's security group ID from step 8, and load `ADMIN_CIDR` from `~/claude-gw.env` as in step 2.4.

```bash
source ~/claude-gw.env
SG_ID=sg-xxxxxxxx
aws ec2 authorize-security-group-ingress --region ap-south-2 --group-id "$SG_ID" \
  --protocol tcp --port 9443 --cidr "$ADMIN_CIDR"
aws ec2 revoke-security-group-ingress --region ap-south-2 --group-id "$SG_ID" \
  --protocol tcp --port 8443 --cidr "$ADMIN_CIDR"
```

**Check.** Both commands must succeed, and the callback URL must be saved:

```bash
aws cognito-idp describe-user-pool-client --region ap-south-2 --user-pool-id "$POOL" \
  --client-id <client-id> --query 'UserPoolClient.CallbackURLs'
aws ec2 describe-security-groups --region ap-south-2 --group-ids "$SG_ID" \
  --query 'SecurityGroups[0].IpPermissions[].FromPort'
```

**You should see.** The callback list contains `https://10.0.0.9:9443/admin/oauth2callback`. The port list contains `9443` and does not contain `8443`.

**If it fails.**

| Symptom | Fix |
|---|---|
| `InvalidParameterException` about the callback URL | Cognito accepts only `https` callbacks. Check the URL against 20.4 |
| `revoke-security-group-ingress` says the rule was not found | The 8443 rule was already removed or never existed. Check the port list in the Check step |
| `AccessDenied` | Your AWS profile can't change Cognito or EC2 settings. Use the admin profile from step 5.2 |

**20.6 — Check the sign-in gate (after step 25).** Run these in a browser once the stack is running. The admin's browser must trust the private CA (step 30).

- From an address in `ADMIN_CIDR`, open `https://10.0.0.9:9443/admin/`, and sign in as a member of `gateway-admins`. The dashboard appears.
- Sign in as a user who is in `u-1` but not in `gateway-admins`. The page shows "Your account is not in the admin group", and no spend data appears.
- From an address outside `ADMIN_CIDR`, the page does not open.

The sign-in gate also has automated checks in section 4.2. Run them after any change to `app.py`.

**Next:** [Step 21 — Write the gateway's configuration](#step-21--write-the-gateways-configuration).

#### Step 21 — Write the gateway's configuration

**Purpose.** Write the gateway's settings in `gateway.yaml`. The file decides:
- who can sign in (`allowed_groups`);
- which models each team gets, and each team's Claude Code policy;
- how Bedrock is called;
- what happens when limits are hit;
- where usage numbers go.

The team and model lines are **generated** from two values in `~/claude-gw.env`: `TEAMS` and `MODELS`. You don't edit the template to add a team or a model. Change the values, then run this step again (sections 5.5 and 5.6).

**Run on.** Gateway server, as root.

**Before you start.** Check the values that this step reads. Each must have a value:

```bash
grep -E '^export (TEAMS|MODELS|UPSTREAM|AWS_REGION|GW_URL|OIDC_ISSUER|CLIENT_ID|ACCOUNT_ID)=' /root/claude-gw.env | cut -c1-120
```

Every `P_<TEAM>_<MODEL>` variable for every team and model must also be in the file. Step 4 records them. The render step checks this and stops with `MISSING` if one is absent.

**21.1 — Write the generator.** This file holds one function, `build_team_config`. It reads `TEAMS` and `MODELS` and writes the model lines, one policy per team, and the list of allowed groups. It's a plain text file, so you can read it before you run anything.

```bash
cat > /srv/claude/config/gen-teams.sh <<'EOF'
#!/usr/bin/env bash
# Builds the per-team parts of gateway.yaml from the values file.
# Needs: TEAMS, MODELS, UPSTREAM and one P_<TEAM>_<MODEL> variable per team and model.
# Sets and exports: MODELS_YAML, TEAM_POLICIES_YAML, ALLOWED_GROUPS.
build_team_config() {
  local team pair key id var arn family avail first_id
  local models_yaml="" policies_yaml="" groups=""
  declare -A seen_family
  for team in $TEAMS; do
    groups="${groups:+$groups, }$team"
    avail=""; first_id=""; local env_lines=""
    for pair in $MODELS; do
      key=${pair%%=*}
      id="${team}-claude-${key}"
      var="P_$(echo "${team}_${key}" | tr 'a-z-' 'A-Z_')"
      arn="${!var:-}"
      if [ -z "$arn" ]; then
        echo "MISSING $var in the values file: run step 4 for $team and $key" >&2
        return 1
      fi
      models_yaml="${models_yaml}  - { id: ${id}, upstream_model: { ${UPSTREAM}: \"${arn}\" } }"$'\n'
      avail="${avail:+$avail, }${id}"
      first_id="${first_id:-$id}"
      # One default per family (SONNET, OPUS, HAIKU): the first model of that family in MODELS.
      family=$(echo "$key" | cut -d- -f1 | tr 'a-z' 'A-Z')
      if [ -z "${seen_family[$team/$family]:-}" ]; then
        seen_family[$team/$family]=1
        env_lines="${env_lines}          ANTHROPIC_DEFAULT_${family}_MODEL: ${id}"$'\n'
      fi
    done
    policies_yaml="${policies_yaml}    - match: { groups: [${team}] }
      cli:
        availableModels: [${avail}]
        enforceAvailableModels: true
        model: ${first_id}
        env:
${env_lines}          OTEL_METRIC_EXPORT_INTERVAL: \"300000\"
          CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: \"1\"
"
  done
  MODELS_YAML="$models_yaml"
  TEAM_POLICIES_YAML="$policies_yaml"
  ALLOWED_GROUPS="${groups}, gateway-admins"
  export MODELS_YAML TEAM_POLICIES_YAML ALLOWED_GROUPS
}
EOF
chmod 644 /srv/claude/config/gen-teams.sh
```

**You should see.** Nothing. Check the file exists: `ls -l /srv/claude/config/gen-teams.sh`.

**21.2 — Write the template.** The template holds the settings that don't change between teams. The lines that do change are placeholders: `${MODELS_YAML}`, `${TEAM_POLICIES_YAML}` and `${ALLOWED_GROUPS}`. The region and the upstream name come from the values file (`AWS_REGION` and `UPSTREAM`).

```bash
cat > /srv/claude/config/gateway.yaml.tmpl <<'EOF'
# Where the gateway listens. Caddy (HTTPS) sits in front of it.
listen:
  host: 172.30.0.1                   # the Docker network only. The server's own address doesn't answer on 8080
  port: 8080
  public_url: ${GW_URL}              # the address developers use
  trusted_proxies: [172.30.0.0/24]   # Caddy's container network

# Sign-in through Cognito (usernames; the email is only for password resets)
oidc:
  issuer: ${OIDC_ISSUER}
  client_id: ${CLIENT_ID}
  client_secret: ${file:/run/secrets/oidc_client_secret}
  scopes: [openid, profile]          # must match the app client's scopes (step 10)
  groups_claim: cognito:groups       # where Cognito puts group names
  email_claim: email
  allowed_groups: [${ALLOWED_GROUPS}]   # every team in TEAMS, plus gateway-admins; built from the values file

# Gateway sessions
session:
  jwt_secret: ${file:/run/secrets/jwt_secret}
  ttl_hours: 1                       # also how quickly a disabled user loses access

# Database
store:
  postgres_url: postgres://gateway@127.0.0.1:5432/gateway
  password: ${file:/run/secrets/pg_password}
  max_connections: 15

# How Bedrock is called. The label and the region come from the values file.
upstreams:
  - name: ${UPSTREAM}
    provider: bedrock
    region: ${AWS_REGION}
    auth: {}                         # the server's instance role, which may only call STS
    assume_role:
      role_arn: arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user
      session_name: sub              # the developer's Cognito ID. Use "email" with email_claim: cognito:username

# One line per team and model. Built from TEAMS and MODELS in the values file (step 21.1).
models:
${MODELS_YAML}auto_include_builtin_models: false

# One policy per team, built from TEAMS and MODELS (step 21.1), then the admin policy.
managed:
  policies:
${TEAM_POLICIES_YAML}    - match: { groups: [gateway-admins] }
      desktop: {}                    # lets admins sign in to Claude Desktop through the gateway [verified]

# Admin access and the message shown when a limit is hit
admin:
  write_keys: [ { id: ops, key: "${file:/run/secrets/admin_write_key}" } ]
  read_keys:  [ { id: reporting, key: "${file:/run/secrets/admin_read_key}" } ]
  admin_groups: [gateway-admins]
  blocked_message: "Spend limit reached. Contact the platform admin for an increase."

# If the database is down, block requests rather than allow uncounted spending
enforcement:
  fail_closed_on_error: true

# Usage numbers: totals only, sent to the collector on this server
telemetry:
  forward_to:
    # Plain http is allowed only to the gateway's own loopback, and only with
    # CLAUDE_GATEWAY_ALLOW_LOOPBACK=1 set for the gateway (step 24) [verified]
    - url: http://localhost:4318
      metrics: true
      logs: false
      traces: false
EOF
grep -c '\${' /srv/claude/config/gateway.yaml.tmpl
```

**You should see.** A count of `4` or more. The template has placeholders for the models, the team policies, the allowed groups, and the variables for the URL, the issuer and the client ID.

**21.3 — Fill in the values and write `gateway.yaml`.** Run this block after any change to the values file, or to the template. It keeps a dated copy of the old file. The block runs in a subshell, so an error stops it without closing the terminal.

```bash
(
  set -e
  source /root/claude-gw.env
  source /srv/claude/config/gen-teams.sh
  build_team_config
  cd /srv/claude/config
  mkdir -p backup
  [ -f gateway.yaml ] && cp gateway.yaml "backup/gateway.yaml.$(date +%F-%H%M%S)"
  VARS=$(grep -oE '^export [A-Z0-9_]+' /root/claude-gw.env | awk '{printf "${%s} ", $2}')
  VARS="$VARS\${MODELS_YAML} \${TEAM_POLICIES_YAML} \${ALLOWED_GROUPS}"
  envsubst "$VARS" < gateway.yaml.tmpl > gateway.yaml
  chown root:10001 gateway.yaml && chmod 640 gateway.yaml
  echo "gateway.yaml written"
)
```

- **Success:** `gateway.yaml written`.

**Compare with the previous file before you restart the gateway.** The backup from this run is the file the gateway was using. The differences should be only the model lines, the team policies and `allowed_groups`:

```bash
cd /srv/claude/config
diff "$(ls -t backup/gateway.yaml.* | head -n1)" gateway.yaml | head -n 60
```

If a difference appears in a section you didn't change, such as `oidc`, `store`, `admin` or `telemetry`, stop and check the template. Restore the backup with `cp` if you need to undo, and don't restart the gateway until the difference is explained.
- **If it fails:** a line starting with `MISSING P_...` names the profile to record. Run step 4 for that team and model, then run this block again. Other errors print the command that failed.

**21.4 — Check the result.**

```bash
source /root/claude-gw.env
grep -E '\$\{[A-Z0-9_]+\}' /srv/claude/config/gateway.yaml | grep -v 'file:/run/secrets' || echo "nothing left unfilled"
echo "expected profile lines: $(echo $TEAMS | wc -w) teams x $(echo $MODELS | wc -w) models = $(( $(echo $TEAMS | wc -w) * $(echo $MODELS | wc -w) ))"
echo "profile lines in gateway.yaml: $(grep -c 'arn:aws:bedrock' /srv/claude/config/gateway.yaml)"
grep -n 'allowed_groups' /srv/claude/config/gateway.yaml
```

- **Success:** `nothing left unfilled`, the two counts match, and `allowed_groups` lists every team plus `gateway-admins`.
- **If it fails:**
  - A `${...}` name is printed: that variable is missing from `/root/claude-gw.env`. Add it to the values file, copy the file to the server (section 5.5, step 5), then run 21.3 again.
  - The counts differ: a team or model in `TEAMS` or `MODELS` has no profile. Run step 4 for it, then 21.3 again.
  - `allowed_groups` is missing a team: check `TEAMS` in the values file.

The `${file:...}` references are left as they are on purpose. The gateway reads those files itself when it starts [verified].

**Why.** See [9.3](#93-calling-bedrock-in-each-developers-name) and [9.5](#95-spending-limits).

**Next:** [Step 22 — Write the HTTPS front end's configuration (Caddy)](#step-22--write-the-https-front-ends-configuration-caddy).

#### Step 22 — Write the HTTPS front end's configuration (Caddy)

**Purpose.** Tell Caddy to:
- Serve the gateway on port 443 with your certificate. Developers use this port.
- Serve the admin console on port 9443. The security group opens 9443 only to `ADMIN_CIDR` (steps 8 and 20.5). The console checks the Cognito sign-in itself (step 20.4), so Caddy does not ask for a password.
- Pass long answers through without cutting them off.

**Run on.** Gateway server, as root.

**22.1 — Write the Caddyfile.**

```bash
cat > /srv/claude/config/Caddyfile <<EOF
{
  auto_https off
  admin off
}
:443 {
  tls /certs/gw.crt /certs/gw.key
  handle {
    reverse_proxy 172.30.0.1:8080 {
      flush_interval -1
      transport http {
        read_timeout 1h
      }
    }
  }
}
:9443 {
  tls /certs/gw.crt /certs/gw.key
  handle /admin* {
    reverse_proxy admin-console:8501
  }
  handle {
    respond 404
  }
}
EOF
grep -c ':9443 {' /srv/claude/config/Caddyfile
grep -c 'basic_auth' /srv/claude/config/Caddyfile
```

**You should see.** `1`, then `0`. The second line is `0` because the console password is no longer used.

| Line | Meaning |
|---|---|
| `172.30.0.1:8080` | How Caddy, inside its container, reaches the gateway running on the server itself |
| `:9443` block | The admin console. Its address is `$ADMIN_URL`. Only `ADMIN_CIDR` can reach this port (step 20.5). The console checks Cognito sign-in itself (step 20) |
| `respond 404` | Anything on 9443 other than `/admin` gets a 404 |
| `flush_interval -1` | Pass on each piece of an answer as soon as it arrives |
| `read_timeout 1h` | Don't cut off long, quiet answers. The gateway sends a keep-alive about every 15 seconds [verified] |

Don't add any redirects, such as http to https. Claude Code's sign-in fails if it's redirected [verified].

**Clean up.** Steps 20 and 22 used to protect the console with a shared password, stored in `/srv/claude/secrets/console_password`. After step 20.6 passes, remove it:

```bash
rm -f /srv/claude/secrets/console_password
```

**You should see.** No output. `ls /srv/claude/secrets/console_password` then reports `No such file or directory`.

**Next:** [Step 23 — Write the usage collector's configuration](#step-23--write-the-usage-collectors-configuration).

#### Step 23 — Write the usage collector's configuration

**Purpose.** Tell the collector to receive usage numbers and save them to `/srv/claude/telemetry/metrics.jsonl`. It starts a new file at 50 MB and keeps files for 30 days. This is the per-session token record [mentioned by user: stored on EC2].

**Run on.** Gateway server, as root.

**Before you run.** To keep data longer or shorter, change `max_days`.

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
grep -c metrics.jsonl /srv/claude/config/otel.yaml
```

**You should see.** `1`

The `file` exporter accepts `path` and `rotation` with these keys [verified: OpenTelemetry fileexporter README]. It starts a new file at 50 MB. `max_days` only deletes old rotated files, and doesn't trigger rotation itself.

**Next:** [Step 24 — Describe the five containers (Docker Compose)](#step-24--describe-the-five-containers-docker-compose).

#### Step 24 — Describe the five containers (Docker Compose)

**Purpose.** Write the two files Docker Compose reads:
- `.env` holds the exact image versions.
- `docker-compose.yml` describes the five containers: what each runs, which folders and secrets it may use, and its safety settings.

**Run on.** Gateway server, as root.

**24.1 — Write `.env`.**

```bash
cd /srv/claude/config
{ cat images.env; echo "CLAUDE_VERSION=${CLAUDE_VERSION}"; echo "GW_PRIVATE_IP=${GW_PRIVATE_IP}";
  [ -f console.env ] && cat console.env; } > .env
grep -c '@sha256:' .env
```

You should see `5`.

**24.2 — Write the first half of `docker-compose.yml`:** the shared safety settings, the network, the secrets, the database and the gateway.

```bash
cat > docker-compose.yml <<'EOF'
name: claude

# Safety settings shared by every container
x-hardening: &hardening
  read_only: true                            # can't change its own files
  cap_drop: [ALL]                            # no special Linux powers
  security_opt: ["no-new-privileges:true"]   # can't gain powers later
  restart: unless-stopped                    # restarts after a crash
  logging:
    driver: json-file
    options: { max-size: "20m", max-file: "5" }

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
  postgres:
    <<: *hardening
    image: ${POSTGRES_IMAGE}
    user: "999:999"                          # run as postgres, so the start-up script needs no extra Linux powers
                                             # [verified: postgres image docs, "Arbitrary --user Notes"]. Stay on major 16:
                                             # from 18 the data folder moves [verified: docker-library/postgres]
    environment:
      POSTGRES_USER: gateway
      POSTGRES_DB: gateway
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
    secrets: [pg_password]
    volumes: [ "/srv/claude/pgdata:/var/lib/postgresql/data" ]
    tmpfs: [ /tmp, /var/run/postgresql ]
    ports: [ "127.0.0.1:5432:5432" ]         # only this server can connect
    networks: [internal]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U gateway -d gateway"]
      interval: 10s
      retries: 6

  gateway:
    <<: *hardening
    image: claude-gateway:${CLAUDE_VERSION}
    network_mode: host                       # the only container that can use the instance role
    user: "10001:10001"
    secrets: [pg_password, jwt_secret, oidc_client_secret, admin_write_key, admin_read_key]
    environment:
      CLAUDE_GATEWAY_ALLOW_LOOPBACK: "1"     # lets the gateway send usage data to the collector on localhost [verified]
      CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1"  # no auto-update, telemetry or error reports to Anthropic [verified: env-vars reference]. Test T19 checks the gateway's connections
    volumes: [ "/srv/claude/config/gateway.yaml:/etc/claude/gateway.yaml:ro" ]
    tmpfs: [ /tmp ]
    depends_on:
      postgres: { condition: service_healthy }
EOF
wc -l docker-compose.yml
```

You should see `57`.

**24.3 — Add the second half:** Caddy, the collector and the admin console.

```bash
cat >> docker-compose.yml <<'EOF'

  caddy:
    <<: *hardening
    image: ${CADDY_IMAGE}
    cap_add: [NET_BIND_SERVICE]              # may use port 443
    volumes:
      - /srv/claude/config/Caddyfile:/etc/caddy/Caddyfile:ro
      - /srv/claude/certs/gw.crt:/certs/gw.crt:ro
      - /srv/claude/certs/gw.key:/certs/gw.key:ro
    tmpfs: [ /tmp, /data, /config ]
    ports: [ "443:443", "9443:9443" ]        # 443 for developers; 9443 for the admin console, which the security group opens to ADMIN_CIDR only
    networks: [internal]
    depends_on: [gateway]

  otel-collector:
    <<: *hardening
    image: ${OTEL_IMAGE}
    user: "10001:10001"
    command: ["--config=/etc/otel.yaml"]
    volumes:
      - /srv/claude/config/otel.yaml:/etc/otel.yaml:ro
      - /srv/claude/telemetry:/data
    ports: [ "127.0.0.1:4318:4318" ]         # reachable only from this server, where the gateway runs
    networks: [internal]

  admin-console:
    <<: *hardening
    profiles: [console]                      # starts only when step 20 was done
    image: claude-admin-console:1
    user: "10002:10002"
    environment:
      GATEWAY_URL: http://172.30.0.1:8080
    secrets: [admin_write_key, admin_read_key]
    volumes: [ "/srv/claude/secrets/console-secrets.toml:/app/.streamlit/secrets.toml:ro" ]   # sign-in settings from step 20.4
    tmpfs: [ /tmp ]
    networks: [internal]
EOF
```

**24.4 — Check the file.**

```bash
docker compose config --quiet && echo "compose file ok"
docker compose config --services
```

**You should see.** `compose file ok`, then four service names: `postgres`, `gateway`, `caddy` and `otel-collector`. Add `admin-console` if you did step 20. The check lists only the services that will start.

**If it fails.** If `docker compose config` names a line, compare that line with the blocks above. Indentation matters in YAML. If the line is in the second half, the second half is the only part to redo: delete from the blank line before `  caddy:` to the end with `vi`, then run 24.3 again.

**Why.** The gateway is the only container on the host network. With hop limit 1, the other four can't get the instance role's credentials (test T7). See [9.7](#97-containers-and-the-instance-role).

**Next:** [Step 25 — Start everything, and start it at every boot](#step-25--start-everything-and-start-it-at-every-boot).

#### Step 25 — Start everything, and start it at every boot

**Purpose.** Create a system service that starts the containers whenever the server boots, then start it now.

**Run on.** Gateway server, as root.

**25.1 — Create the service.**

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
ExecStart=/usr/bin/docker compose up -d --remove-orphans
ExecStop=/usr/bin/docker compose down
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
```

**25.2 — Start it.**

```bash
systemctl enable --now claude-stack
sleep 20
cd /srv/claude/config && docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

**You should see.**

```text
SERVICE          STATUS
caddy            Up 15 seconds
gateway          Up 15 seconds
otel-collector   Up 15 seconds
postgres         Up 25 seconds (healthy)
```

`admin-console` is listed too if you did step 20.

**25.3 — Check that the gateway answers.** `/healthz` answers when the gateway is running, and `/readyz` answers when it can also reach the database [verified].

```bash
for p in healthz readyz; do echo "$p: $(curl -sk -o /dev/null -w '%{http_code}' https://127.0.0.1/$p)"; done
ss -tlnp | grep ':8080 '
curl -sk -o /dev/null -w 'admin page: %{http_code}\n' https://127.0.0.1:9443/admin/
```

You should see `healthz: 200` and `readyz: 200`. The `ss` line must show `172.30.0.1:8080` and no `0.0.0.0:8080`. The admin line must show `admin page: 200`. The page is served without a password; the sign-in check is in step 20.6. Any other code means Caddy can't reach the console: check the `admin-console` service in step 24 and the `:9443` block in step 22.

**25.4 — Check pricing, even if everything started.** The gateway prices each request from the team model ID, because the inference-profile ARN carries no model name. If it can't place an ID, it charges the "unknown-model" rate of $5 / $25 per million tokens, and logs a warning at boot and once per ID [verified: spend limits, "How requests are priced"]. That rate is higher than every model here, so limits would trip early.

```bash
docker logs claude-gateway-1 2>&1 | grep -i -E 'unknown.?model|pricing' || echo "no pricing warnings"
```

You should see `no pricing warnings`. If a warning names a team ID, add a `pricing.overrides` row for each team ID, with that model's list prices in USD per million tokens. All four rates are required [verified: configuration reference, `pricing`]. Then apply the change (section 5.7). The configuration reference shows the row format.

**25.5 — Stop the containers from reaching the internet.** Docker's default bridge network lets containers reach any address on the internet. Only the gateway needs internet access, and it runs on the host network, outside this rule. These rules block forwarding from the container network to addresses outside it. Traffic from the internet to ports 443 and 9443, and the replies to it, still pass. Containers can still reach the gateway at `172.30.0.1:8080`, because that traffic stays on the server.

```bash
cat > /srv/claude/config/egress.sh <<'EOF'
#!/usr/bin/env bash
# Blocks containers on 172.30.0.0/24 from reaching addresses outside that network. Safe to run again.
set -euo pipefail
iptables -C DOCKER-USER -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT 2>/dev/null \
  || iptables -I DOCKER-USER 1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -C DOCKER-USER -s 172.30.0.0/24 ! -d 172.30.0.0/24 -j DROP 2>/dev/null \
  || iptables -I DOCKER-USER 2 -s 172.30.0.0/24 ! -d 172.30.0.0/24 -j DROP
EOF
chmod 700 /srv/claude/config/egress.sh
/srv/claude/config/egress.sh
cat > /etc/systemd/system/claude-egress.service <<'EOF'
[Unit]
Description=Block container access to the internet
Requires=docker.service
After=docker.service
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/srv/claude/config/egress.sh
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now claude-egress
iptables -S DOCKER-USER
```

**You should see.** The last command lists `-A DOCKER-USER -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`, then `-A DOCKER-USER -s 172.30.0.0/24 ! -d 172.30.0.0/24 -j DROP`, then Docker's own rules. The rules come back after a reboot, because the `claude-egress` service runs at boot. Test T19 proves that containers can't reach the internet.

**If a container isn't up, or a check isn't 200.** Read the gateway's last messages first. It names the problem:

```bash
docker logs --tail 30 claude-gateway-1
```

| Message contains | Fix |
|---|---|
| `Unrecognized key(s)` or another configuration error | The named key is wrong. Fix it in `gateway.yaml.tmpl`, run 21.3, then `docker compose restart gateway` |
| `discovery` or `issuer` | The server can't reach Cognito. Check the subnet's NAT route, and `OIDC_ISSUER` |
| `postgres` or `connect` | Run `docker logs --tail 30 claude-postgres-1`. A permission error means `/srv/claude/pgdata` isn't owned by 999 (step 15) |
| `permission denied` on `/run/secrets/...` | A secret has the wrong owner. Compare with the table in step 17 |
| `cannot assign requested address` on 172.30.0.1 | The Docker network `claude_internal` isn't up yet. Run `docker network ls`. If it's missing, run `cd /srv/claude/config && docker compose up -d`, then `systemctl restart claude-stack` |
| Nothing, and `healthz` isn't `200` | Run `docker logs --tail 30 claude-caddy-1`. Check `Caddyfile` (step 22) |
| The collector keeps restarting | Run `docker logs claude-otel-collector-1`. If it rejects `rotation`, delete that line in `otel.yaml`, then `docker compose restart otel-collector` |

**Part D checkpoint.** Four containers (five with the console) are `Up`, and `readyz` is `200`.

**Next:** [Step 26 — Set the default spending limits](#step-26--set-the-default-spending-limits).

---

### Part E — Limits and scheduled jobs

#### Step 26 — Set the default spending limits

**Purpose.** Until a limit exists, spending is unlimited. Set each developer's default limits: $60 a day, $225 a week and $825 a month. The same few commands add, list and delete limits later (sections 5.3 and 5.13, and test T5).

How limits behave [verified]:
- Each period is checked separately. Going over any one of them blocks the developer.
- A default limit, or a team limit, applies to each person separately. It isn't shared across the team.
- When several limits apply, a personal limit wins. Otherwise the strictest team limit applies, and otherwise the default.
- Limits reset at 00:00 UTC (05:30 IST): daily every day, weekly on Mondays, monthly on the 1st.

**Run on.** Gateway server, as root. Amounts are in **US cents**: `6000` means $60. Section 7.1 explains how to choose them.

**26.1 — Set the two names the commands use.** Run these again in every new terminal that sets limits.

```bash
KEY=$(cat /srv/claude/secrets/admin_write_key)
API=${GW_URL}/v1/organizations/spend_limits
curl -sSk "$API?limit=1" -H "x-api-key: $KEY"; echo
```

You should see a JSON reply with `"data"`, with no `401` or `unauthorized` error. This check proves that the key and the address work, before you set anything.

**26.2 — Set the three defaults.** Each command prints the limit it created.

```bash
curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d '{"scope":{"type":"organization"},"amount":"6000","period":"daily"}'; echo
curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d '{"scope":{"type":"organization"},"amount":"22500","period":"weekly"}'; echo
curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d '{"scope":{"type":"organization"},"amount":"82500","period":"monthly"}'; echo
```

**26.3 — List the limits.**

```bash
curl -sSk "$API?limit=100" -H "x-api-key: $KEY" | jq -c '.data[]'
```

**You should see.** Three lines. Each names `organization` and one of `daily`, `weekly` or `monthly`. Each limit has an `id` starting with `spl_`, a `scope`, a `period` and an `amount` in cents, as a string [verified: spend limits, "Admin API reference"].

**Limit commands for later.** Use the names from 26.1. A personal limit needs the person's Cognito ID (section 5.2).

| You want to | Command |
|---|---|
| Set a personal limit | `curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d '{"scope":{"type":"user","user_id":"<id>"},"amount":"150000","period":"monthly"}'` |
| Set a team default (applies to each member) | `curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d '{"scope":{"type":"rbac_group","rbac_group_id":"team-b"},"amount":"4000","period":"daily"}'` |
| Delete a limit | `curl -sSk -X DELETE "$API/<limit-id>" -H "x-api-key: $KEY"` |

**If it fails.**

| Symptom | Fix |
|---|---|
| `401` or `unauthorized` | The gateway didn't load the admin keys. Check the `admin:` section in `gateway.yaml`, then `docker compose restart gateway` |
| `curl: (7) Failed to connect` | The stack isn't running. Go back to step 25 |
| A different error in the reply | The reply names the field. Check the request format in the table above |

**Next:** [Step 27 — Back up the database every week](#step-27--back-up-the-database-every-week).

#### Step 27 — Back up the database every week

**Purpose.** Copy the database to the S3 bucket every Sunday. If the server is lost, you lose at most one week of spending totals and limit changes. AWS's own cost and CloudTrail records are not affected.

**Run on.** Gateway server, as root. Then the workstation, to check.

**27.1 — Make one backup by hand, in two stages.** If it fails, the stage that failed tells you where to look.

```bash
command -v aws >/dev/null || dnf -y install awscli-2
docker exec claude-postgres-1 pg_dump -U gateway gateway | gzip -9 > /tmp/gateway.sql.gz
ls -l /tmp/gateway.sql.gz
```

You should see a file of a few kilobytes. A file of about 20 bytes means the dump failed: check that the stack runs (step 25).

```bash
aws s3 cp /tmp/gateway.sql.gz "s3://${BACKUP_BUCKET}/pgdump/gateway-$(date -u +%Y%m%dT%H%M%SZ).sql.gz" --only-show-errors && echo uploaded
rm /tmp/gateway.sql.gz
```

You should see `uploaded`.

**27.2 — Check from the workstation** (the server role can write backups but not list them).

```bash
aws s3 ls s3://$BACKUP_BUCKET/pgdump/
```

You should see one file of a few kilobytes.

**27.3 — Schedule it.** Save the two stages as a small script, run it once, then add the schedule. `30 1 * * 0` means Sundays at 01:30 UTC. Change it if you like.

```bash
cat > /srv/claude/config/backup.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
source /root/claude-gw.env
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
docker exec claude-postgres-1 pg_dump -U gateway gateway | gzip -9 | \
  aws s3 cp - "s3://${BACKUP_BUCKET}/pgdump/gateway-${STAMP}.sql.gz" --only-show-errors
echo "backup gateway-${STAMP}.sql.gz done"
EOF
chmod 700 /srv/claude/config/backup.sh
/srv/claude/config/backup.sh
```

You should see `backup gateway-<date>.sql.gz done`.

```bash
echo '30 1 * * 0 root /srv/claude/config/backup.sh >> /var/log/claude-backup.log 2>&1' > /etc/cron.d/claude-backup
chmod 644 /etc/cron.d/claude-backup
cat /etc/cron.d/claude-backup
```

**If it fails.**

| Symptom | Fix |
|---|---|
| `AccessDenied` | The host role's S3 permission names a different bucket. Check `BACKUP_BUCKET`, then redo step 5.2 |
| `Could not connect to the endpoint URL` | The server can't reach S3. Check the S3 endpoint and NAT route (step 7) |
| `No such container` | The stack isn't running (step 25) |

**Next:** [Step 28 — Summarise token usage per session every day](#step-28--summarise-token-usage-per-session-every-day).

#### Step 28 — Summarise token usage per session every day

**Purpose.** The raw usage file is hard to read. A daily job writes `session-summary-<date>.csv`, with one line per session, user, model and token type, and the number of tokens [mentioned by user: usage per session].

**Run on.** Gateway server, as root. The job runs at 00:15 UTC in a locked-down Python container with no network.

**28.1 — Write the summary program.**

```bash
cat > /srv/claude/config/session_summary.py <<'EOF'
#!/usr/bin/env python3
"""One CSV row per session/user/model/token type, from claude_code.token.usage."""
import csv, glob, json, sys
from collections import defaultdict
OUT = sys.argv[1]

def attrs(kv):
    return {a["key"]: next(iter(a.get("value", {}).values()), None) for a in kv or []}

delta, cumul, first, last = defaultdict(float), {}, {}, {}
for path in sorted(glob.glob("/data/metrics*.jsonl")):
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
python3 -c "import ast,sys; ast.parse(open('/srv/claude/config/session_summary.py').read()); print('syntax ok')"
```

You should see `syntax ok`. Amazon Linux 2023 includes `python3`. If the command isn't found, skip the check. 28.2 runs the program anyway.

**28.2 — Run it once by hand, the same way the schedule will.** With no usage data yet, it prints `0 rows`. That still proves the container, the folder and the program work.

```bash
source /srv/claude/config/images.env
docker run --rm --read-only --network none --user 10001:10001 -v /srv/claude/telemetry:/data \
  -v /srv/claude/config/session_summary.py:/s.py:ro ${PYTHON_IMAGE} python /s.py /data/session-summary-test.csv
rm -f /srv/claude/telemetry/session-summary-test.csv
```

**28.3 — Schedule it.**

```bash
cat > /etc/cron.d/claude-session-summary <<EOF
15 0 * * * root docker run --rm --read-only --network none --user 10001:10001 -v /srv/claude/telemetry:/data -v /srv/claude/config/session_summary.py:/s.py:ro ${PYTHON_IMAGE} python /s.py /data/session-summary-\$(date +\%F).csv
EOF
chmod 644 /etc/cron.d/claude-session-summary
cat /etc/cron.d/claude-session-summary
```

**You should see.** One line that starts with `15 0 * * * root docker run` and contains `python@sha256:`.

The metric name and its fields are [verified]. The collector writes one line of OTLP JSON per batch, with `resourceMetrics`, `scopeMetrics`, `metrics` and `sum.dataPoints` [verified: OpenTelemetry fileexporter README and OTLP JSON encoding]. Times and `asInt` values are strings in this format, which the script converts. Test T9 checks the summary once developers have used Claude Code.

**Part E checkpoint.** Step 26.3 lists three limits, `/etc/cron.d` has `claude-backup` and `claude-session-summary`, and `aws s3 ls` on the workstation shows a backup.

**Next:** [Step 29 — The developer EC2 (Linux, setup 1 only)](#step-29--the-developer-ec2-linux-setup-1-only).

---

### Part F — Developers

This part sets up each developer's machine. Pick **one** setup below. Each setup has its own steps, and you don't need the others.

| Setup | Where Claude Code runs | Where you sign in | Read |
|---|---|---|---|
| **1. Laptop with VS Code, connected to the EC2** (Windows or Linux laptop) | The developer EC2 (Linux) | The laptop's browser | Steps 29, 30, 31 |
| **2. Claude Code on a Windows laptop** (the CLI, and the VS Code extension) | The Windows laptop | The laptop's browser | Steps 30, 31b |
| **3. Claude Code on a Linux laptop** (the CLI, and the VS Code extension) | The Linux laptop | The laptop's browser | Steps 30, 31c |

**Each setup uses the gateway's address and CA file.** Collect them once:

- **`GW_URL`:** the gateway address, such as `https://10.0.0.9`. It's the value of `GW_URL` in `~/claude-gw.env`.
- **`ca.crt`:** the private certificate authority from step 16. Copy it from the server to the laptop or EC2. On the server, run `cat /srv/claude/certs/ca.crt`, and save the text from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----` as a file named `ca.crt`. Don't copy `claude-gateway.crt` or `gw.crt`. Those are the server's own certificate, which can't be trusted on its own.

**Why this is needed.** The gateway presents a certificate that only your private CA can vouch for. Claude Code, the browser and curl all check the chain against the machine's trust store, so each machine that signs in must trust `ca.crt`. [verified: Claude apps gateway, "HTTPS" prerequisite; test in this guide on Windows, curl returned `SEC_E_UNTRUSTED_ROOT` until the CA was imported]

---

#### Step 29 — The developer EC2 (Linux, setup 1 only)

**Purpose.** Prepare the EC2 where Claude Code runs in setup 1. Setups 2 and 3 skip this step.

**Run on.** The developer EC2, as root for 29.1 and 29.2, and as the developer for 29.3.

**29.1 — Trust the CA.** Copy `ca.crt` to `/tmp/ca.crt` first, for example by pasting it into `vi /tmp/ca.crt`. Then choose the line for your system:

```bash
# Amazon Linux or RHEL:
cp /tmp/ca.crt /etc/pki/ca-trust/source/anchors/claude-gateway-ca.crt && update-ca-trust
# Ubuntu or Debian:
cp /tmp/ca.crt /usr/local/share/ca-certificates/claude-gateway-ca.crt && update-ca-certificates
```

Check that the server is trusted:

```bash
curl -sS -o /dev/null -w 'gateway: %{http_code}\n' https://10.0.0.9/healthz
```

You should see `gateway: 200`. [verified: this check ran on Windows with the same CA, returning `200`. The Linux `cp` and update commands are standard distribution commands and weren't checked against a vendor page here.]

**29.2 — Managed settings.** This file tells Claude Code to sign in through the gateway. The file path and keys are from the Claude Code documentation: `/etc/claude-code/managed-settings.json` on Linux [verified: managed settings docs, file paths].

```bash
GW_URL=https://10.0.0.9
install -d /etc/claude-code
cat > /etc/claude-code/managed-settings.json <<EOF
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "${GW_URL}",
  "parentSettingsBehavior": "merge",
  "env": { "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1", "DISABLE_UPDATES": "1" }
}
EOF
cat /etc/claude-code/managed-settings.json
```

Replace the `GW_URL` line with your address. `DISABLE_UPDATES` keeps the EC2 on the pinned version, and `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` turns off updates, telemetry and error reports [verified: env-vars reference].

**29.3 — Install Claude Code at the pinned version.** As the developer, not root:

```bash
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.330
claude --version
```

Replace `2.1.330` with `CLAUDE_VERSION` from `~/claude-gw.env`. The `bash -s <version>` form is from the setup page [verified: Claude Code setup, "Install a specific version"]. The installer adds Claude Code to `~/.local/bin`, so open a new shell if `claude` isn't found.

**Amazon Linux 2023 isn't on the list of supported systems** in the Claude Code requirements, which name Ubuntu 20.04+, Debian 10+ and Alpine 3.19+ [verified: setup page, "System requirements"]. RHEL is named for the package-manager install [verified: setup page]. Run `claude doctor` after installing. If it reports a problem with the OS, tell your administrator before going on.

**Session Manager access.** Setup 1 connects to this EC2 through Session Manager (section 31.3). The instance needs SSM agent 2.3.672.0 or later [verified: Session Manager SSH setup page]. It also needs an instance role that allows Session Manager. Step 5 uses the managed policy `AmazonSSMManagedInstanceCore` for the gateway's role, and the same policy should work for a developer EC2 [not verified in this session; check the policy name in the IAM console].

**If it fails.** `claude --version` not found: open a new terminal. Installer errors: copy the message into a ticket, since the installer's error page is the reference (`troubleshoot-install`).

---

#### Step 30 — Trust the CA on the laptop (all setups)

**Purpose.** The sign-in page opens in the laptop's browser, and in setups 2 and 3 the CLI runs there too. Both must trust `ca.crt`.

**Windows (setups 1 and 2).** Open PowerShell **as Administrator**:

```powershell
Import-Certificate -FilePath "$env:USERPROFILE\Downloads\ca.crt" -CertStoreLocation Cert:\LocalMachine\Root
curl.exe --ssl-no-revoke -sS -o NUL -w "gateway: %{http_code}\n" https://10.0.0.9/healthz
```

You should see `gateway: 200`. `--ssl-no-revoke` is needed only for this curl check, because the private CA publishes no revocation list. The check that failed earlier was `CRYPT_E_NO_REVOCATION_CHECK` [verified: this session]. Whether the browser also needs a change is still open: open `https://10.0.0.9/healthz` in Edge and note any warning.

**Linux (setup 3).** Use the line for your system, as in step 29.1 (`update-ca-trust` on Fedora and RHEL, `update-ca-certificates` on Ubuntu). Then check the server:

```bash
curl -sS -o /dev/null -w 'gateway: %{http_code}\n' https://10.0.0.9/healthz
```

Firefox keeps its own certificate store [not verified in this session; check Firefox's help page]. In Firefox, open **Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import** and choose `ca.crt`, then tick trust for websites.

---

#### Step 31 — Setup 1: VS Code on the laptop, connected to the EC2

**Purpose.** VS Code runs on the laptop, and the Claude Code extension runs on the EC2. The EC2 does the work, and the laptop shows the screen and sends keystrokes [verified: VS Code Remote-SSH, "extension runs commands and other extensions directly on the remote machine"].

**31.1 — Install the tools on the laptop.**

- VS Code.
- The **Remote - SSH** extension.
- An OpenSSH client. Check it with `ssh -V` in PowerShell (Windows) or a terminal (Linux). [verified: VS Code Remote-SSH, "system requirements" requires an OpenSSH compatible client]
- The **AWS CLI** and the **Session Manager plugin** (version 1.1.23.0 or later) [verified: Session Manager SSH setup page].

**31.2 — Get the EC2's key pair file.** This is the `.pem` file from when the EC2 was launched. Session Manager's SSH needs it, and it must be the key pair already associated with the EC2 [verified: Session Manager SSH setup page]. Save it in `%USERPROFILE%\.ssh\` on Windows or `~/.ssh/` on Linux. Make sure only your user can read it.

**31.3 — Add the EC2 to the SSH configuration.** The config file uses Session Manager as the connection. The Windows text is from the AWS page [verified: Session Manager SSH setup page, Windows example]. Replace `i-0123456789abcdef0` with the EC2's instance ID, and `mydev-key.pem` with your key file's name.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
@'
Host claude-dev
    HostName i-0123456789abcdef0
    User ec2-user
    IdentityFile ~/.ssh/mydev-key.pem
    ProxyCommand C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p"
'@ | Add-Content -Encoding ASCII "$env:USERPROFILE\.ssh\config"
```

Linux:

```bash
mkdir -p ~/.ssh && cat >> ~/.ssh/config <<'EOF'
Host claude-dev
    HostName i-0123456789abcdef0
    User ec2-user
    IdentityFile ~/.ssh/mydev-key.pem
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"
EOF
```

The AWS page gives the Linux `ProxyCommand` in the same form [verified: Session Manager SSH setup page, Linux and macOS example]. `User ec2-user` is the default user on Amazon Linux [verified: the same page uses `ec2-user`].

**31.4 — Test the SSH path.** In PowerShell or a terminal:

```bash
ssh claude-dev
```

You should get a shell prompt on the EC2. If you're asked for a password or fingerprint, answer as the prompt says. If it fails, see the table at the end of this part.

**31.5 — Connect VS Code.** In VS Code, press **Ctrl+Shift+P**, choose **Remote-SSH: Connect to Host**, and pick `claude-dev` [verified: VS Code Remote-SSH, "Connect to a remote host"]. VS Code installs its server on the EC2 the first time. Then choose **File → Open Folder** and open a project on the EC2.

**31.6 — Install Claude Code in the remote window.** In the Extensions view, search **Claude Code**, then install it while the window is connected to `claude-dev`, so it installs on the EC2. VS Code runs extensions on the remote machine, so this copy is the one that uses the EC2's settings and files [verified: VS Code Remote-SSH, "install any extensions you want to use when connected to the host"]. The EC2 also needs the Claude Code CLI from step 29.3.

**31.7 — Sign in.** The Claude Code panel must be v2.1.316 or later for gateway sign-in [verified: Claude Code VS Code doc, "Sign in to a Claude apps gateway"]:

1. In the panel, type `/` and choose **Sign in to Cloud gateway**. If it isn't listed, choose **Switch account** first.
2. Click **Cloud gateway**, then **Sign in** for the URL, and **Yes, trust this gateway** for the fingerprint, after checking both match your administrator's values.
3. On the browser page, check that its code matches the panel. If it matches, sign in with your work account.

If the panel says `Login is managed by your organization and must be completed in the terminal`, update the extension. Or open the VS Code terminal, run `claude`, and then `/login` [verified: same page].

---

#### Step 31b — Setup 2: Claude Code on a Windows laptop

**Purpose.** Claude Code and the extension both run on the laptop. The EC2 isn't used.

**Run on.** The Windows laptop.

**31b.1 — Install Claude Code.** Open PowerShell (not as Administrator) and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

To pin the version (the same `CLAUDE_VERSION` as the gateway), use this form instead:

```powershell
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) 2.1.330
```

Open a new PowerShell window and run `claude --version`. [verified: Claude Code setup page, "Install a specific version" and "Set up on Windows"]

**31b.2 — Optional: Git for Windows.** Claude Code uses Git Bash for the Bash tool if Git for Windows is installed. Without it, Claude Code uses PowerShell [verified: Claude Code setup page, "Install on native Windows"].

**31b.3 — Managed settings.** Create the file in the system folder, as Administrator. The path is from the Claude Code docs: `C:\Program Files\ClaudeCode\managed-settings.json`. The legacy `C:\ProgramData\ClaudeCode\` path is not read [verified: managed settings docs, file paths].

```powershell
New-Item -ItemType Directory -Force "C:\Program Files\ClaudeCode" | Out-Null
@'
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "https://10.0.0.9",
  "parentSettingsBehavior": "merge",
  "env": { "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1", "DISABLE_UPDATES": "1" }
}
'@ | Set-Content -Encoding UTF8 "C:\Program Files\ClaudeCode\managed-settings.json"
```

Replace `10.0.0.9` with your gateway address.

**31b.4 — Trust the CA.** Do step 30, Windows.

**31b.5 — VS Code extension.** In VS Code on the laptop, install **Claude Code** from the Extensions view, as in step 31.6, but choose the local install (no SSH host). The extension runs the CLI on this laptop, so it reads the managed file from step 31b.3.

**31b.6 — Check the policy and sign in.** In a new Claude Code session, run `/status`. The **Setting sources** line must show `Enterprise managed settings (file)` [verified: managed settings docs, "Confirm the policy applied"]. Then sign in with the panel, as in step 31.7, or run `/login` in the terminal.

---

#### Step 31c — Setup 3: Claude Code on a Linux laptop

**Purpose.** The same as setup 2, on a Linux laptop.

**31c.1 — Install Claude Code.** In a terminal, pinned to the gateway version:

```bash
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.330
claude --version
```

[verified: Claude Code setup page, "Install a specific version"]

**31c.2 — Managed settings.** As root:

```bash
sudo install -d /etc/claude-code
sudo tee /etc/claude-code/managed-settings.json >/dev/null <<'EOF'
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "https://10.0.0.9",
  "parentSettingsBehavior": "merge",
  "env": { "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1", "DISABLE_UPDATES": "1" }
}
EOF
```

Replace `10.0.0.9` with your gateway address. The path is from the managed settings docs [verified: `/etc/claude-code/managed-settings.json` on Linux].

**31c.3 — Trust the CA.** Do step 30, Linux.

**31c.4 — VS Code extension and sign-in.** Install the extension locally, as in step 32.5, then check `/status` and sign in as in step 32.6.

---

#### Troubleshooting for every setup

| What you see | Cause | Fix |
|---|---|---|
| `Could not verify the gateway's TLS certificate ... unable to verify the first certificate` | This machine doesn't trust `ca.crt` | Do step 30 on this machine. Check with `curl.exe -v https://10.0.0.9/healthz` (Windows) or `curl -v` (Linux). [verified: this session] |
| `SEC_E_UNTRUSTED_ROOT` from curl on Windows | The CA isn't in `Cert:\LocalMachine\Root` | Run the `Import-Certificate` line in step 30, from an Administrator PowerShell [verified: this session] |
| `CRYPT_E_NO_REVOCATION_CHECK` from curl on Windows | Windows checks revocation, and the private CA publishes no revocation list | For curl tests, add `--ssl-no-revoke`. The browser behaviour is still being checked |
| `Login is managed by your organization and must be completed in the terminal` | The extension is too old | Update the extension to match Claude Code 2.1.316 or later, or sign in with `/login` in a terminal [verified: VS Code doc] |
| `This sign-in link has expired` | The sign-in code is valid for 10 minutes, and it can be used once | Run `/login` again, and open the new link right away [verified: gateway deploy page, "user code ... expires after 10 minutes"] |
| `API Error: 400 model ... is not available on bedrock` | The gateway's model entry points at the wrong region or profile | Ask your administrator to check the region in `gateway.yaml` [verified: this session] |
| `API Error: 403 upstream denied the request` | The Bedrock role's policy lacks the model's profile ARN | Ask your administrator to rerun step 5.4 [verified: this session] |

**Not covered here:** macOS laptops, and Amazon Linux as a developer machine for the CLI. The Claude Code requirements don't list Amazon Linux [verified: setup page]. Setup 1 uses Amazon Linux for the EC2 because the rest of the guide does. Check `claude doctor` on that EC2 before relying on it.

**Next:** [Step 32 — Turn on the team cost tags in Billing](#step-32--turn-on-the-team-cost-tags-in-billing).

#### Step 32 — Turn on the team cost tags in Billing

**Purpose.** Tags only appear in Cost Explorer after you activate them [verified].

**Run on.** AWS Console → **Billing and Cost Management → Cost allocation tags**.

**Before you run.** Each team must have made at least one request (step 31). The tag keys can take up to 24 hours to appear in the list [verified: AWS Billing, "Activating user-defined cost allocation tags"].

1. Under **User-defined cost allocation tags**, select `team` and `app`.
2. Choose **Activate**.

**You should see.** Both tags with status **Active**.
- New tag keys can take up to 24 hours to appear in the list, and activation can take up to another 24 hours [verified: AWS Billing, "Activating user-defined cost allocation tags"].
- Costs from before activation aren't tagged, unless you use **Backfill tags** on the same page. Backfill can apply the tags up to 12 months back [verified: AWS Billing, "Backfill cost allocation tags"].

**Next:** [Section 4 — Test everything](#4-test-everything).

---

## 4. Test everything

Run these tests once setup is done, and again after every upgrade or change. Each test says where to run it and what a pass looks like. If a test fails, the last column says where to look.

Commands marked *server* run on the gateway server as root after `source /root/claude-gw.env`. Commands marked *workstation* run after `source ~/claude-gw.env`.

Each test is independent, except that T5 and T2 create and delete their own test data, and T15 restarts the server. Run them in number order, and stop at the first test that fails. Its "If not" line names the section to read.

#### T1 — Sign-in works end to end

Step 31 completed for at least one developer in each team. **Pass:** Claude Code answers a prompt. **If not:** section 6.1.

#### T2 — Only people in a group can sign in

*Workstation:*

```bash
source ~/claude-gw.env
aws cognito-idp admin-create-user --user-pool-id $POOL_ID --username nogroup-test \
  --temporary-password 'Tmp-test-1234-A1!' --message-action SUPPRESS >/dev/null && echo created
```

Sign in as `nogroup-test` (step 31). **Pass:** sign-in is refused. Then delete the user: `aws cognito-idp admin-delete-user --user-pool-id $POOL_ID --username nogroup-test`. **If not:** check `allowed_groups` in `gateway.yaml.tmpl`.

#### T3 — Each team sees only its own models

As a team-a developer, type `/model team-b-claude-sonnet-5-5` in Claude Code. **Pass:** the request is refused, because the gateway enforces each team's model list [verified: Claude apps gateway, "Availability and limitations"]. Then type `/model team-a-claude-opus-5-5`, which should be accepted. **If not:** section 6.2.

The `/model` picker might not list the custom team IDs as rows. In gateway sessions, the picker adds rows only for "an Anthropic model ID you list" [verified: model-config doc, "Restrict model selection"], and IDs like `team-a-claude-sonnet-5-5` may not count (open question V18). Missing rows don't change which models a team can use. To show them, add a `modelPicker` lineup to each team's `cli` block (the [`modelPicker` setting](https://code.claude.com/docs/en/settings-reference#modelpicker)) [verified: the setting exists].

#### T4 — AWS records each developer's name

AWS Console → **CloudTrail → Event history** (region Mumbai) → filter **Event source** = `bedrock.amazonaws.com`. Open an `InvokeModel...` event from the last hour.

**Pass:** **User name** is `claude-gateway-bedrock-user/<id>`, where `<id>` is the developer's Cognito ID (`uuid`) or username (`username`).

To match a Cognito ID to a username, run on the *workstation*:

```bash
source ~/claude-gw.env
aws cognito-idp list-users --user-pool-id $POOL_ID --filter "sub = \"<id>\"" --query 'Users[0].Username' --output text
```

**If not:**
- **No Bedrock events at all.** Invoke calls may not appear in Event history (open question V4, [9.13](#913-open-questions)). Check CloudWatch → Metrics → `AWS/Bedrock` → `Invocations` instead.
- **Sign-in or requests fail with `username`.** The gateway may not accept a username where it expects an email. Switch back to `uuid` (section 5.9).

#### T5 — A limit blocks requests

*Workstation:* find the test developer's Cognito ID. The server role has no Cognito permission, so this runs on the workstation.

```bash
source ~/claude-gw.env
aws cognito-idp admin-get-user --user-pool-id $POOL_ID --username dev1 --query "UserAttributes[?Name=='sub'].Value" --output text
```

*Server:* set a $0 limit on that ID:

```bash
SUB=<the value printed above>
KEY=$(cat /srv/claude/secrets/admin_write_key); API=${GW_URL}/v1/organizations/spend_limits
curl -sSk "$API" -H "x-api-key: $KEY" -H "Content-Type: application/json" -d "{\"scope\":{\"type\":\"user\",\"user_id\":\"$SUB\"},\"amount\":\"0\",\"period\":\"daily\"}"; echo
```

Ask `dev1` to send a prompt. **Pass:** they see "Spend limit reached..." [verified]. Then remove the limit:

```bash
curl -sSk "$API?limit=100" -H "x-api-key: $KEY" | jq -c '.data[]' | grep "$SUB"      # note its id
curl -sSk -X DELETE "$API/<id>" -H "x-api-key: $KEY"
```

**If not:** section 6.3.

#### T6 — Requests are blocked while the database is down

*Server:* `docker stop claude-postgres-1`. A developer sends a prompt. Then `docker start claude-postgres-1`. **Pass:** the developer sees "spend limit unavailable" [verified], and work resumes after the start. **If not:** check `enforcement.fail_closed_on_error: true`.

#### T7 — Containers can't get the instance role's credentials

*Server:*

```bash
source /srv/claude/config/images.env
docker run --rm --network claude_internal "$PYTHON_IMAGE" python -c "
import urllib.request as u
r=u.Request('http://169.254.169.254/latest/api/token',method='PUT',headers={'X-aws-ec2-metadata-token-ttl-seconds':'60'})
try: u.urlopen(r,timeout=3); print('REACHABLE (fail)')
except Exception as e: print('blocked (pass):', type(e).__name__)"
```

**Pass:** `blocked (pass): ...`. **If not:** the hop limit isn't 1. Repeat B2 of step 12 (Option B) on any instance.

#### T8 — Usage data arrives

After a developer has worked for 10 minutes, run on the *server*: `tail -n1 /srv/claude/telemetry/metrics.jsonl | jq -c '.resourceMetrics[0].scopeMetrics[0].metrics[].name'`. **Pass:** the list includes `"claude_code.token.usage"`. **If not:** section 6.4.

#### T9 — The daily summary works

*Server:* run the same command the schedule runs, once:

```bash
source /srv/claude/config/images.env
docker run --rm --read-only --network none --user 10001:10001 \
  -v /srv/claude/telemetry:/data -v /srv/claude/config/session_summary.py:/s.py:ro \
  "$PYTHON_IMAGE" python /s.py /data/session-summary-$(date +%F).csv
head -n3 /srv/claude/telemetry/session-summary-$(date +%F).csv
```

**Pass:** `<n> rows -> ...`, then a header line and at least one data line. **If not:** section 6.4.

#### T10 — Cost is split by team

24–48 hours after step 32: AWS Console → **Cost Explorer** → filter **Service** = Amazon Bedrock → **Group by** Tag `team`. **Pass:** separate amounts for each team. **If not:** section 6.5.

#### T11 — A backup can be restored

*Workstation:* make a 10-minute download link for the newest backup:

```bash
source ~/claude-gw.env
KEY=$(aws s3 ls s3://$BACKUP_BUCKET/pgdump/ | sort | tail -n1 | awk '{print $4}')
aws s3 presign s3://$BACKUP_BUCKET/pgdump/$KEY --expires-in 600
```

*Server:* restore it into a throwaway database:

```bash
source /srv/claude/config/images.env
curl -fsS -o /tmp/latest.sql.gz '<paste the link>'
docker run -d --name pg-scratch -e POSTGRES_PASSWORD=scratch "$POSTGRES_IMAGE" >/dev/null && sleep 10
gunzip -c /tmp/latest.sql.gz | docker exec -i pg-scratch psql -q -U postgres >/dev/null
docker exec pg-scratch psql -U postgres -Atc "select count(*) from information_schema.tables where table_schema='public'"
docker rm -f pg-scratch >/dev/null && rm /tmp/latest.sql.gz
```

**Pass:** a number greater than 0, which is the count of restored tables. **If not:** check that step 27 created a backup.

#### T12 — Developer EC2s can't call Bedrock directly

*Developer EC2* (skip if it has no IAM role):

```bash
aws bedrock-runtime converse --region ap-south-1 --model-id global.anthropic.claude-sonnet-5-5 \
  --messages '[{"role":"user","content":[{"text":"hi"}]}]'
```

**Pass:** `AccessDeniedException`. **If not:** repeat step 6, and remove any other policy that allows Bedrock.

#### T13 — The admin console works (if step 20 was done)

Browser on a machine inside `ADMIN_CIDR` (an admin's machine): open `$ADMIN_URL`. **Pass:** a sign-in button. After you sign in as a member of `gateway-admins`, the spending page appears. **Also pass:** a user who is only in `u-1` sees "Your account is not in the admin group" and no spend data. **Also pass:** on a developer EC2, `curl -sk --max-time 5 $ADMIN_URL` gets no answer, because the security group blocks port 9443 there. **If not:** run `docker logs claude-admin-console-1` on the server.

#### T14 — Containers can't change their own files

*Server:* `docker exec claude-gateway-1 touch /usr/local/bin/x`. **Pass:** `Read-only file system`.

#### T15 — Everything comes back after a restart

*Server:* `reboot`. Wait two minutes, reconnect (step 13), and rerun 25.2 and 25.3 of step 25. **Pass:** all containers are up, and both checks print `200`.

#### T16 — A developer can reset a forgotten password

During `/login`, on the Cognito page, choose **Forgot your password?** and enter the username. **Pass:** a code arrives at the account's work email, the new password works, and the authenticator code is still asked for. **If not:** check that the account has `email_verified` set to `true` (section 5.2, "Change a developer's email"), and that step 9 used `verified_email`.

#### T17 — Prompt caching works

**Why.** If caching breaks, each turn re-sends the whole conversation as full-price input. On Sonnet 5.5 that's $2 per million tokens instead of $0.10, a 20× difference [verified: pricing]. Nothing shows an error: only the bill goes up.

**Run on.** A developer EC2, as a developer signed in through the gateway. Claude Code v2.1.251 or later is needed [verified].

1. Start `claude` in a project folder, and keep the same model and effort level for the whole test.
2. Send at least five prompts within a few minutes, for example asking Claude to read and explain a few files.
3. Type `/usage`.

**Pass:** the Session block has a `Prompt cache (main)` line, and its hit ratio stays high after the first turn [verified: Claude Code prompt-caching doc, "Check cache performance"]. For a team-wide view, compare cache-read tokens with input tokens in the session summary CSV (test T9). The CSV's `token_type` column holds the metric's `type` values, including `cacheRead` and `input` [verified: monitoring-usage, token counter].

**If not:**
- From v2.1.260, the `Prompt cache (main)` line names the likely cause of the last miss, such as `tool definitions changed` [verified]. Section 7.4 lists the usual causes.
- If cache reads are zero on every turn, run on the *server*: `docker logs --tail 100 claude-gateway-1 | grep -i cache_control`. A `400` there means the upstream rejected a cache marker. Claude Code retries with the marker moved [verified: LLM gateway protocol, "Automatic retry"].

#### T18 — Task-based models work (subagents and `opusplan`)

**Why.** Section 7.4 recommends running searches on Haiku and planning on Opus, while the main conversation stays on Sonnet. This test checks that the model aliases resolve to the team's IDs through the gateway (open questions V16 and V17).

**Run on.** A developer EC2, as a team-a developer, in a test repository. Claude Code v2.1.242 or later is needed for `/tasks` to show a subagent's model [verified].

1. Create the subagent file:

   ```bash
   mkdir -p .claude/agents && cat > .claude/agents/explore.md <<'EOF'
   ---
   name: Explore
   description: Fast read-only search of the codebase. Use for finding files, symbols and usages.
   tools: Read, Grep, Glob
   model: haiku
   ---
   Search the codebase and report file paths and short findings. Don't edit files.
   EOF
   ```

   A project subagent named `Explore` replaces the built-in one and keeps its own `model` field [verified: subagents doc].
2. Start `claude` and ask: `Find every place this repository reads an environment variable`. While it works, type `/tasks`. The Explore row should name the Haiku model.
3. When it finishes, type `/usage`. Under "Usage by model", look for `team-a-claude-haiku-5-5` next to `team-a-claude-sonnet-5-5`. Also check that the `Prompt cache (main)` hit ratio stays high, because a subagent keeps its own cache [verified].
4. Type `/model opusplan`, press Shift+Tab until plan mode is on, and ask for a plan for a small change. Then type `/usage` again and look for `team-a-claude-opus-5-5`.

**Pass:** steps 2–4 show the team's Haiku and Opus IDs, and no warning that a model was substituted.

**If not:**
- **Step 2 or 3 shows a substitution warning, or the Sonnet ID for Explore.** The `haiku` alias didn't pass the team's model list. If a subagent's model is blocked, Claude Code runs it on a fallback model and warns you [verified: model-config doc]. Fix: replace `model: haiku` with the full ID `model: team-a-claude-haiku-5-5`. The field accepts a full model ID [verified: subagents doc, "Choose a model"]. Each team then needs its own copy of the file.
- **Step 4 shows no Opus usage.** Planning stayed on Sonnet, because Claude Code skips the plan-mode switch when no permitted Opus version exists [verified: model-config doc, "Restrict model selection"]. Don't offer `opusplan` to developers. Use an Opus subagent for planning instead (section 7.4).

Delete `.claude/agents/explore.md` afterwards, unless the team decides to keep it.

#### T19 — Only the gateway reaches the internet

*Server, containers:* a container on the stack's network must not reach the internet, but must reach the gateway.

```bash
source /srv/claude/config/images.env
docker run --rm --network claude_internal --user 10002 "$PYTHON_IMAGE" python -c "
import socket
try:
    socket.create_connection(('1.1.1.1', 443), 5); print('internet reachable (fail)')
except OSError as e:
    print('blocked (pass):', type(e).__name__)"
docker run --rm --network claude_internal --user 10002 "$PYTHON_IMAGE" python -c "
import socket
socket.create_connection(('172.30.0.1', 8080), 5); print('gateway reachable (pass)')"
```

**Pass:** `blocked (pass): ...` and `gateway reachable (pass)`. **If not:** run `iptables -S DOCKER-USER` and check step 25.5.

*Server, gateway:* while someone signs in (T1) and sends one request (T5), list where the gateway connects. The gateway runs on the host network, so its connections are visible here.

```bash
ss -Htn state established '( dport = :443 )' | awk '{print $NF}' | sort -u
```

For each address, check the owner. `dnf -y install whois` installs the tool if it's missing.

```bash
for ip in $(ss -Htn state established '( dport = :443 )' | awk '{print $NF}' | sed 's/:443$//' | sort -u); do
  echo "$ip  $(whois "$ip" | grep -i -m1 -E '^(OrgName|org-name|descr):' )"
done
```

**Pass:** every address belongs to Amazon (AWS serves Cognito, Bedrock and STS). **If not:** stop the gateway (`docker stop claude-gateway-1`) and report the address to your security team. Then read section 6.

This test is a snapshot. Repeat it after each upgrade, because a new version may reach new hosts. The setting `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` (step 24) should keep telemetry and update hosts out of this list. If an address that isn't Amazon's appears, that setting didn't reach the gateway process, and the gateway's outbound traffic needs a fix before go-live.

| Date | Version | Tester | Tests passed | Notes |
|---|---|---|---|---|
| | | | | |

### 4.1 Confirm the open questions

The official docs couldn't settle these items, so this run settles them. Each item gives:
- **Test**: the command or action, and where to run it.
- **You should see**: the output of a pass. `<...>` values differ for you.
- **Pass when**: the condition that closes the item.
- **If it fails**: the fallback, which is already in this guide.

Run them during your first setup, in a sandbox account if you have one. Then fill in the record table at the end. An item is closed only when its row says **Pass** or **Fallback applied**.

Commands marked *workstation* run after `source ~/claude-gw.env`. Commands marked *server* run on the gateway server as root, after `source /root/claude-gw.env`.

#### V1 — A plain IP works as the gateway address

**Test.** *Workstation*, after step 10:

```bash
aws cognito-idp describe-user-pool-client --user-pool-id $POOL_ID --client-id $CLIENT_ID \
  --query 'UserPoolClient.CallbackURLs' --output text
```

Then do test T1 (step 31) with one developer.

**You should see.** `https://<GW_PRIVATE_IP>/oauth/callback`, and T1 ends with Claude Code answering a prompt.

**Pass when.** Both happen, with no `redirect_mismatch` and no "private network" error.

**If it fails.** Switch to the name `claude-gw.internal` (section 5.9).

#### V2 — The gateway reads each user's team from Cognito

**Test.** As a team-a developer, after T1:
1. `/model team-a-claude-opus-5-5`, then send `hello`.
2. `/model team-b-claude-sonnet-5-5`.

**You should see.** Step 1 answers. Step 2 is refused.

**Pass when.** Both behave as described. That proves the gateway matched the user to the `team-a` policy using `cognito:groups`.

**If it fails.** If every request is refused, turn on debug logging (section 6.0). Debug logging lists the claim names in each sign-in token [verified]. If `cognito:groups` is missing from that list, add the pre-token-generation Lambda (section 6.2).

#### V3 — The Haiku 5.5 profile name

**Test.** Step 3's first command.

**You should see.** A line `global.anthropic.claude-haiku-5-5 | ACTIVE`.

**Pass when.** That line is present.

**If it fails.** Append a corrected `MODELS` line, with the Haiku name the table shows, to `~/claude-gw.env` before step 4. The last line wins.

#### V4 — Bedrock calls appear in CloudTrail under each developer

**Test.** *Workstation*, 15 minutes after a developer sent prompts. CloudTrail events usually take a few minutes to appear [assumed by ai].

```bash
aws cloudtrail lookup-events --max-results 20 \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=bedrock.amazonaws.com \
  --query 'Events[].CloudTrailEvent' --output text \
  | jq -r '[.eventName, .userIdentity.arn] | @tsv' | sort | uniq -c
```

**You should see.** Lines such as:

```text
  12 InvokeModelWithResponseStream  arn:aws:sts::<account>:assumed-role/claude-gateway-bedrock-user/<developer id>
```

**Pass when.** Bedrock calls are listed, and the ARN ends with the developer's Cognito ID (`uuid` mode) or username (`username` mode).

**If it fails.**
- **No lines at all.** Event history doesn't show these calls. Use the gateway's per-developer spending (section 5.4) and CloudWatch's `AWS/Bedrock` metrics instead. A CloudTrail trail with data events would show them, but it costs money and was ruled out by R11.
- **Lines whose ARN ends in `claude-apps-gateway`.** These are the gateway's token counts for requests a client abandoned, and they're expected [verified: gateway configuration, "Per-developer AWS cost attribution"].

#### V5 — A Claude Code build exists for your processor type

**Test.** Step 19.

**You should see.** `claude: OK`, then `<CLAUDE_VERSION> (Claude Code)`.

**Pass when.** Both lines appear.

**If it fails.** Choose another version, set `CLAUDE_VERSION` in both values files, then repeat step 19.

#### V6 — Usage is reported every 5 minutes

**Test.** *Server*, after a developer has worked for 20 minutes:

```bash
jq -r '.resourceMetrics[].scopeMetrics[].metrics[] | select(.name=="claude_code.token.usage")
       | .sum.dataPoints[0].timeUnixNano' /srv/claude/telemetry/metrics.jsonl \
  | sort -u | tail -n 4 | awk 'NR>1{printf "%d s\n", ($1-p)/1e9} {p=$1}'
```

**You should see.** Gaps close to `300 s`.

**Pass when.** Most gaps are 240–360 seconds. Several developers or sessions can produce shorter gaps between their own reports, so judge by the most common value.

**If it fails.** Gaps close to `60 s` mean the setting isn't applied. Accept it (the data stays small), or check that `OTEL_METRIC_EXPORT_INTERVAL` is in every team policy and apply the change (section 5.7).

#### V7 — The VS Code extension signs in through the gateway

**Test.** On a developer EC2, in the VS Code Claude Code panel, type `/` and choose **Sign in to Cloud gateway**, then complete the browser sign-in.

**You should see.** The panel answers a prompt. The extension's version is 2.1.316 or later [verified: Claude Code VS Code doc].

**Pass when.** The panel answers without asking for any other sign-in.

**If it fails.** If you see "Login is managed by your organization and must be completed in the terminal", update the extension, or sign in with `claude` then `/login` in VS Code's terminal.

#### V9 — Bedrock quotas are enough

**Test.** *Workstation*, at the end of a working day with all developers active:

```bash
aws cloudwatch get-metric-statistics --namespace AWS/Bedrock --metric-name InvocationThrottles \
  --start-time $(date -u -d '-1 day' +%FT%TZ) --end-time $(date -u +%FT%TZ) \
  --period 86400 --statistics Sum --query 'Datapoints[].Sum' --output text
```

**You should see.** Nothing, or `0.0`.

**Pass when.** There were no throttled calls on a normal day.

**If it fails.** Request a quota increase (section 7.6).

#### V10 and V15 — Gateway figures match the bill

**Test.** After two weeks of use, compare:
- Cost Explorer: Service = Amazon Bedrock, grouped by tag `team`.
- The gateway's spending for the same days, summed per team (section 7.1 command).

**You should see.** Two totals per team.

**Pass when.** They differ by less than 15% [assumed by ai: a practical threshold for a spending guard, not an AWS figure].

**If it fails.** Set `pricing.multiplier` to the bill divided by the gateway figure (section 7.2). A consistent gap also covers the rare rejected requests in V15.

#### V11 — Usage data arrives from developers

**Test.** *Server*, 10 minutes after a developer accepted the organization settings at sign-in:

```bash
grep -c claude_code.token.usage /srv/claude/telemetry/metrics.jsonl
jq -r '.resourceMetrics[].resource.attributes[]? | select(.key=="user.id") | .value.stringValue' \
  /srv/claude/telemetry/metrics.jsonl | sort -u
```

**You should see.** A count above 0, then one line per developer who has worked, showing their Cognito ID.

**Pass when.** Both appear.

**If it fails.** Section 6.4. Check the gateway log for `ECONNREFUSED_SSRF` first.

`user.id` is a standard attribute set from the gateway sign-in [verified: monitoring-usage and gateway configuration, `telemetry`]. If it appears on data points rather than on the resource, change `.resource.attributes[]?` to `.scopeMetrics[].metrics[].sum.dataPoints[].attributes[]?`.

#### V12 — `username` mode works (only if you chose it)

**Test.** With the `username` setting from step 21.2, do T1, then V4.

**You should see.** T1 passes, and the V4 ARN ends with the username, such as `/dev1`.

**Pass when.** Both happen.

**If it fails.** If requests fail, or the gateway log says a token lacks the claim and suggests switching to `sub`, switch to `uuid` (section 5.9) [verified: the gateway logs this case].

#### V14 — Bedrock and mid-conversation system messages

**Test.** *Server*, after test T17:

```bash
docker logs claude-gateway-1 2>&1 | grep -i -E '"system"|role.*system' | tail -n 5 || echo "none"
```

**You should see.** `none`, or a few `400` lines.

**Pass when.** Developers saw no error during T17. A `400` here followed by normal answers means Claude Code retried by itself [verified], which also passes.

**If it fails.** If developers do see errors, set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS: "1"` in the team policy's `env`, then apply the change (section 5.7) [verified: LLM gateway protocol, "Disable pre-release capabilities"].

#### V16, V17 — Task-based models

**Test.** Test T18.

**You should see.** As described in T18.

**Pass when.** T18 passes.

**If it fails.** Use the fallbacks in T18.

#### V18 — The model picker lists the team models

**Test.** As a team-a developer, type `/model`.

**You should see.** Rows for `team-a-claude-sonnet-5-5`, `team-a-claude-opus-5-5` and `team-a-claude-haiku-5-5`.

**Pass when.** The three rows appear.

**If it fails.** This is cosmetic: developers can still type the ID, as in V2. To show the rows, add a `modelPicker` list to the team policy [verified: the setting exists] and apply the change.

#### Other assumptions these tests settle

| Assumption | Settled by | Pass when |
|---|---|---|
| Hop limit 1 blocks containers but not the host-network gateway | T7, plus any successful prompt | T7 prints `blocked (pass)`, and prompts are answered |
| The gateway reaches the collector on `localhost` | V11 | V11 passes, and there's no `ECONNREFUSED_SSRF` in the gateway log |
| Caddy passes long answers through | Ask Claude to write a 300-line file in one answer | It arrives complete, with no "response may be incomplete" message |
| The `team-a-` IDs match the gateway's price table | Step 25's pricing check | `no pricing warnings` |
| Secrets are readable inside the containers | Step 25 | All containers `Up`, and `readyz: 200` |
| Postgres runs as user 999 with a read-only file system | Step 25 | `postgres` shows `(healthy)` |

#### Record

| Item | Date | Result (Pass / Fallback applied / Fail) | What you saw | Fallback used |
|---|---|---|---|---|
| V1 | | | | |
| V2 | | | | |
| V3 | | | | |
| V4 | | | | |
| V5 | | | | |
| V6 | | | | |
| V7 | | | | |
| V9 | | | | |
| V10, V15 | | | | |
| V11 | | | | |
| V12 | | | | |
| V14 | | | | |
| V16, V17 | | | | |
| V18 | | | | |
| Other assumptions | | | | |

### 4.2 Test the admin console

These tests check the admin console (step 20) without AWS, the gateway or the server. They run `app.py` through Streamlit's test harness against a stub of the gateway's admin API. The stub checks the admin keys, and records each request.

**Run this before step 20 goes live, and after every change to `app.py` or `requirements.txt`.**

**What the tests check** [verified: the test run on Windows with Python 3.12 and the locked requirements]:
- The Dashboard, Spend Limits and Audit Log pages render, and call only the gateway's admin addresses.
- Set and block send the right requests, with the write key. Delete works the same way.
- Names from the gateway can't inject Markdown into the page.
- A gateway error shows only a status code on the screen. The full reply goes to the container log.
- A wrong key, a missing secret file and a missing `GATEWAY_URL` each give a clear message, and the page doesn't crash.
- The console opens no connection and makes no DNS lookup except to the gateway address.

They don't test the real gateway, Caddy's password check, the browser, or the Docker network. Steps 22, 25 and T19 cover those.

**Run on.** Any machine with Docker. A workstation is simplest. On the server, `$PYTHON_IMAGE` (step 18) is the same Python image.

**4.2.1 — Write the stub gateway and the test.** Both files are in this guide's workspace as `stub_gateway.py` and `test_app.py`.

```bash
mkdir -p ~/gw-admin-tests && cd ~/gw-admin-tests
cat > stub_gateway.py <<'EOF'
"""Stub of the gateway admin API, for testing the admin console only."""
import json
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

READ_KEY = open(sys.argv[2]).read().strip()
WRITE_KEY = open(sys.argv[3]).read().strip()
LOG = sys.argv[4]
PORT = int(sys.argv[1])

EFFECTIVE = {"data": [
    {"scope": {"type": "user", "user_id": "sub-1"}, "period": "monthly",
     "actor": {"name": "**Asha** [link](http://evil.example) $x$", "email_address": "asha@example.com"},
     "groups": ["team-a"], "period_to_date_spend": "1234", "amount": "20000",
     "source": "user", "spend_limit_id": "spl_1"},
    {"scope": {"type": "user", "user_id": "sub-2"}, "period": "daily",
     "actor": {"name": "Ravi", "email_address": "ravi@example.com"},
     "groups": ["team-b"], "period_to_date_spend": "9500", "amount": "10000",
     "source": "group", "spend_limit_id": "spl_2"},
]}
LIMITS = {"data": [{"id": "spl_1", "scope": {"type": "user", "user_id": "sub-1"},
                    "period": "monthly", "amount": "20000"}]}
AUDIT = {"data": [{"created_at": "2026-05-01T10:00:00Z", "action": "spend_limit.create",
                   "actor_key_id": "ops"}]}


def record(entry):
    with open(LOG, "a") as fh:
        fh.write(json.dumps(entry) + "\n")


class H(BaseHTTPRequestHandler):
    def log_message(self, *a):
        pass

    def _reply(self, code, body):
        raw = json.dumps(body).encode() if not isinstance(body, bytes) else body
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)

    def _key_ok(self, need_write):
        key = self.headers.get("x-api-key", "")
        if need_write:
            return key == WRITE_KEY
        return key in (READ_KEY, WRITE_KEY)

    def do_GET(self):
        u = urlparse(self.path)
        record({"method": "GET", "path": u.path, "query": u.query,
                "key_ok": self._key_ok(False)})
        if not self._key_ok(False):
            return self._reply(401, {"error": "unauthorized"})
        if u.path.endswith("/effective"):
            return self._reply(200, EFFECTIVE)
        if u.path.endswith("/audit"):
            return self._reply(200, AUDIT)
        if u.path == "/v1/organizations/spend_limits":
            return self._reply(200, LIMITS)
        return self._reply(404, {"error": "not found"})

    def _body(self):
        n = int(self.headers.get("Content-Length", 0) or 0)
        return json.loads(self.rfile.read(n) or b"{}")

    def do_POST(self):
        body = self._body()
        ok = self._key_ok(True)
        record({"method": "POST", "path": self.path, "body": body, "key_ok": ok})
        if not ok:
            return self._reply(401, {"error": "unauthorized"})
        if body.get("amount") == "99900":
            return self._reply(500, b"SECRET-INTERNAL-DETAIL stack trace")
        return self._reply(201, {"id": "spl_new", "amount": body.get("amount")})

    def do_DELETE(self):
        record({"method": "DELETE", "path": self.path, "key_ok": self._key_ok(True)})
        if not self._key_ok(True):
            return self._reply(401, {"error": "unauthorized"})
        return self._reply(200, {"deleted": True})


ThreadingHTTPServer(("127.0.0.1", PORT), H).serve_forever()
EOF
cat > test_app.py <<'EOF'
"""Runs the admin console through Streamlit's test harness against the stub gateway."""
import json
import os
import subprocess
import sys
import time
import urllib.request

import socket  # noqa: E402

CONNECTS = []
LOOKUPS = []
_orig_connect = socket.socket.connect
_orig_getaddrinfo = socket.getaddrinfo


def _recording_connect(self, address):
    CONNECTS.append(address)
    return _orig_connect(self, address)


def _recording_getaddrinfo(host, *args, **kwargs):
    LOOKUPS.append(host)
    return _orig_getaddrinfo(host, *args, **kwargs)


socket.socket.connect = _recording_connect
socket.getaddrinfo = _recording_getaddrinfo

HERE = os.path.dirname(os.path.abspath(__file__))
APP = os.environ.get("APP_PATH", os.path.join(HERE, "app.py"))
LOG = os.path.join(HERE, "stub_log.jsonl")
SECRETS = os.path.join(HERE, "secrets")
BAD_SECRETS = os.path.join(HERE, "secrets_bad")

# The stub gateway must be started with the same keys as ./secrets (README 4.2).
if not os.path.exists(os.path.join(SECRETS, "admin_read_key")):
    sys.exit("missing ./secrets/admin_read_key: create the keys first (README section 4.2)")

# Keys that the stub will refuse, to test how the console handles a wrong key.
os.makedirs(BAD_SECRETS, exist_ok=True)
for _name, _value in (("admin_read_key", "wrong-read"), ("admin_write_key", "wrong-write")):
    with open(os.path.join(BAD_SECRETS, _name), "w") as _fh:
        _fh.write(_value)
PORT = 18080
URL = f"http://127.0.0.1:{PORT}"

from streamlit.testing.v1 import AppTest  # noqa: E402

results = []


def check(name, cond, detail=""):
    results.append((name, bool(cond), detail))
    print(("PASS " if cond else "FAIL ") + name + (f"  [{detail}]" if detail and not cond else ""))


def log_lines():
    if not os.path.exists(LOG):
        return []
    return [json.loads(x) for x in open(LOG) if x.strip()]


def clear_log():
    if os.path.exists(LOG):
        os.remove(LOG)


def all_text(at):
    parts = []
    for el in at.get("markdown"):
        parts.append(el.value)
    for el in at.get("expander"):
        parts.append(str(getattr(el, "label", "")))
    for el in at.get("caption"):
        parts.append(el.value)
    for el in at.get("alert"):
        parts.append(el.value)
    return "\n".join(str(p) for p in parts)


# The signed-in user the tests use by default: a member of the admin group.
ADMIN_USER = {"is_logged_in": True, "email": "admin1@example.com", "cognito:groups": ["gateway-admins"]}


def new_app(env, user=ADMIN_USER):
    os.environ.pop("GATEWAY_URL", None)
    os.environ.pop("GW_SECRET_DIR", None)
    os.environ.update(env)
    at = AppTest.from_file(APP, default_timeout=60)
    at.user = dict(user)  # the value st.user returns in this run (Streamlit 1.67 AppTest.user)
    at.run()
    return at


def button(at, label_start):
    for b in at.button:
        if b.label.startswith(label_start):
            return b
    raise KeyError(label_start)


def go_limits(at):
    at.sidebar.radio[0].set_value("💰 Spend Limits").run()


# ---------- 0. Sign-in gate: only gateway-admins reach the console ----------
GATE_ENV = {"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS}

clear_log()
at = new_app(GATE_ENV, user={"is_logged_in": False})
check("signed-out user sees the sign-in page without exception", not at.exception, str(at.exception))
check("signed-out user sees no dashboard", not any(m.label == "Users with spend" for m in at.metric))
check("signed-out user causes no gateway call", not log_lines(), str(log_lines()[:2]))

clear_log()
at = new_app(GATE_ENV, user={"is_logged_in": True, "email": "dev1@example.com", "cognito:groups": ["u-1"]})
check("member of u-1 only is refused",
      any("not in the admin group" in str(a.value) for a in at.error), str([a.value for a in at.error]))
check("refused user causes no gateway call", not log_lines(), str(log_lines()[:2]))

clear_log()
at = new_app(GATE_ENV, user={"is_logged_in": True, "email": "x@example.com", "cognito:groups": ["gateway-admins-old"]})
check("lookalike group name is refused",
      any("not in the admin group" in str(a.value) for a in at.error))

clear_log()
at = new_app(GATE_ENV, user={"is_logged_in": True, "email": "x@example.com", "cognito:groups": "gateway-admins"})
check("single string group claim is accepted",
      any(m.label == "Users with spend" for m in at.metric), str([a.value for a in at.error]))

clear_log()
at = new_app(GATE_ENV, user={"is_logged_in": True, "email": "x@example.com"})
check("signed-in user with no groups claim is refused",
      any("not in the admin group" in str(a.value) for a in at.error))

# ---------- 1. Dashboard renders and reads from the stub ----------
clear_log()
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS})
check("dashboard renders without exception", not at.exception, str(at.exception))
check("two users with spend", any(m.label == "Users with spend" and m.value == "2" for m in at.metric))
reads = [l for l in log_lines() if l["method"] == "GET"]
check("dashboard calls only the gateway (read key accepted)",
      reads and all(l["key_ok"] for l in reads), str(reads[:2]))

# ---------- 2. Names from the gateway are shown as literal text ----------
text = all_text(at)
check("markdown in a name is escaped", "\\*\\*Asha\\*\\*" in text, text[:300])
check("link in a name is escaped", "\\[link\\]" in text)
check("no raw bold from the name", "**Asha**" not in text)

# ---------- 3. Set a group limit ----------
clear_log()
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS})
go_limits(at)
check("spend limits page renders", not at.exception, str(at.exception))
button(at, "💾 Set enabled limits").click().run()
posts = [l for l in log_lines() if l["method"] == "POST"]
check("set limit sends one POST for the enabled period", len(posts) == 1, str(posts))
if posts:
    p = posts[0]
    check("POST uses the write key", p["key_ok"])
    check("POST body is group team-a, monthly, 20000 cents",
          p["body"] == {"scope": {"type": "rbac_group", "rbac_group_id": "team-a"},
                        "amount": "20000", "period": "monthly"}, str(p["body"]))

# ---------- 4. Block a scope ----------
clear_log()
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS})
go_limits(at)
button(at, "🚫 Block").click().run()
posts = [l for l in log_lines() if l["method"] == "POST"]
check("block sends three $0 limits", len(posts) == 3 and all(p["body"]["amount"] == "0" for p in posts),
      str(posts))
check("block covers all three periods",
      sorted(p["body"]["period"] for p in posts) == ["daily", "monthly", "weekly"], str(posts))

# ---------- 5. Gateway error: screen gets a short message, not the raw reply ----------
clear_log()
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS})
go_limits(at)
at.number_input(key="la_monthly").set_value(999.0).run()
button(at, "💾 Set enabled limits").click().run()
text = all_text(at)
errs = "\n".join(e.value for e in at.error)
check("gateway error shows status, not the raw reply",
      "gateway status 500" in errs and "SECRET-INTERNAL-DETAIL" not in errs + text, errs[:300])

# ---------- 6. Audit log ----------
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": SECRETS})
at.sidebar.radio[0].set_value("📋 Audit Log").run()
check("audit page renders", not at.exception, str(at.exception))
check("audit entry shown", "spend\\_limit.create" in all_text(at), all_text(at)[:200])

# ---------- 7. Wrong key: the page reports it and does not crash ----------
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": BAD_SECRETS})
check("wrong key does not crash the page", not at.exception, str(at.exception))

# ---------- 8. Missing secret file: clear message, no crash ----------
EMPTY = os.path.join(HERE, "secrets_none")
os.makedirs(EMPTY, exist_ok=True)
at = new_app({"GATEWAY_URL": URL, "GW_SECRET_DIR": EMPTY})
errs = "\n".join(e.value for e in at.error)
check("missing secret file gives a clear error", "Missing secret file" in errs, errs[:200])

# ---------- 9. Missing GATEWAY_URL: stops with a message ----------
at = new_app({"GW_SECRET_DIR": SECRETS})
errs = "\n".join(e.value for e in at.error)
check("missing GATEWAY_URL gives a clear error", "GATEWAY_URL is not set" in errs, errs[:200])

# ---------- 10. Only the stub gateway was contacted ----------
hosts = {l.get("path") for l in log_lines()}
check("app only used gateway paths", all(p and p.startswith("/v1/organizations") for p in hosts), str(hosts))

# ---------- 11. Every socket the app opened went to the stub gateway only ----------
dests = sorted({str(a) for a in CONNECTS})
# Windows builds socketpair() on loopback TCP, so local ephemeral ports appear here too.
# The rule is: loopback only, and the stub's port must be among them.
check("app opened connections only to loopback (incl. the stub gateway)",
      bool(dests) and all(isinstance(a, tuple) and a[0] == "127.0.0.1" for a in CONNECTS)
      and any(a[1] == PORT for a in CONNECTS if isinstance(a, tuple)),
      str(dests))
names = sorted({str(h) for h in LOOKUPS})
check("app made no DNS lookups for outside names",
      all(h in ("127.0.0.1", "localhost") for h in LOOKUPS), str(names))
print("connections seen:", dests)
print("name lookups seen:", names)

failed = [r for r in results if not r[1]]
print(f"\n{len(results) - len(failed)} passed, {len(failed)} failed")
sys.exit(1 if failed else 0)
EOF
```

**4.2.2 — Copy the console files from step 20.** On the server, run `cp /srv/claude/images/admin-console/app.py /srv/claude/images/admin-console/requirements.txt ~/gw-admin-tests/`. The tests must use the same files that the image is built from.

```bash
ls -l ~/gw-admin-tests/app.py ~/gw-admin-tests/requirements.txt
```

**4.2.3 — Create the test keys.** The stub reads these and refuses any other key.

```bash
cd ~/gw-admin-tests
mkdir -p secrets
openssl rand -hex 32 > secrets/admin_read_key
openssl rand -hex 32 > secrets/admin_write_key
ls -l secrets
```

**4.2.4 — Run the tests.** The container runs as your user. It installs the locked packages with hash checking, starts the stub on port 18080, then runs the tests.

```bash
cd ~/gw-admin-tests
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/work -w /work \
  "${PYTHON_IMAGE:-python:3.12-slim}" bash -c '
    python -m venv /tmp/v && /tmp/v/bin/pip install -q --require-hashes -r requirements.txt && \
    (/tmp/v/bin/python stub_gateway.py 18080 secrets/admin_read_key secrets/admin_write_key stub_log.jsonl &) && \
    sleep 2 && APP_PATH=/work/app.py /tmp/v/bin/python test_app.py'
echo "exit code $?"
```

**You should see.** One `PASS` line per check, then `29 passed, 0 failed` and `exit code 0`. The number can change as tests are added. The test folder now also holds `stub_log.jsonl`, `secrets_bad/` and `secrets_none/`, which the tests create.

**If it fails.**

| Symptom | Fix |
|---|---|
| `missing ./secrets/admin_read_key` | Run 4.2.3 in `~/gw-admin-tests` |
| `Could not find a version that satisfies` or `hash ... does not match` | `requirements.txt` isn't the locked file from step 20. Copy it again. Don't edit it by hand |
| `Address already in use` on 18080 | Another process holds the port. Stop it, or change `18080` in both the stub and `PORT` in `test_app.py` |
| `FAIL markdown in a name is escaped` or `FAIL no raw bold` | `app.py` no longer escapes names. Compare it with step 20 |
| `FAIL gateway error shows status, not the raw reply` | The screen shows gateway text. Check `gw_error_text` in `app.py` |
| `FAIL app opened connections only to loopback` | The console contacted an address other than the stub. Don't deploy until you know why. Look at the `connections seen` line in the output |
| Streamlit exception on a page | Check the traceback. Usually a changed Streamlit API, which means the pins in `requirements.txt` changed |

**Why.** These tests catch the regressions this guide has already had to fix: Markdown injection from names, gateway error text on screen, and unexpected outbound connections. See [9.5](#95-spending-limits) for the limits the page manages.

---

## 5. Everyday tasks

Commands marked *workstation* run after `source ~/claude-gw.env`. Commands marked *server* run on the gateway server as root after `source /root/claude-gw.env`.

### 5.1 For developers

Give this section to each developer.

| You want to | Do this |
|---|---|
| Start working | Open Claude Code in VS Code, or run `claude`. The default model is Sonnet 5.5 |
| Use Opus or Haiku | Type `/model` and pick from your team's list |
| See your spending | Type `/usage`. You're also warned at 75% and 95% of a limit (Claude Code v2.1.225 or later on both sides) [verified: spend limits, "Usage warnings in Claude Code"] |
| Know when a limit resets | The "limit reached" message shows the date. Limits reset at 05:30 IST [verified] |
| Sign in again | When asked, about once a day, type `/login` |
| Keep costs down | Choose the model and the effort level at the start of a session, and don't change them mid-task. Through the gateway, both changes discard the prompt cache, and the next turn re-reads the whole conversation at full price [verified: Claude Code prompt-caching doc]. Connecting or removing MCP servers mid-session can do the same. Start a new session (`/clear`) for a new task instead |
| See whether caching works | Type `/usage` and check the `Prompt cache (main)` line [verified] |

Gateway sessions don't offer WebSearch, Remote Control, `/design-sync`, `/design-login`, or `/import` [verified: Claude apps gateway, "Availability and limitations"].

| If you see | It means | Do this |
|---|---|---|
| "Not signed in to the Cloud gateway — run /login" | Your session ended | Type `/login` |
| "Could not resolve gateway host", or a timeout | You're not on the VPN | Connect to the VPN |
| "Spend limit reached" | You've hit a limit | Wait for the reset, or ask an admin |
| "spend limit unavailable" | The gateway's database is down | Tell the admin |
| You forgot your password | You can't sign in | During `/login`, choose **Forgot your password?** on the sign-in page, enter your username, and type the code sent to your work email. Your authenticator code is still needed afterwards |
| You lost your phone or authenticator app | You can't produce a code | Ask an admin to reset it (section 5.2). You set up a new app at your next sign-in |
| You got a new phone and still have the old one | — | Ask an admin to reset it, then register the new phone at your next sign-in |

### 5.2 Manage developer accounts

All of these run on the *workstation*.

| Task | Command |
|---|---|
| Add a developer | Run step 11.2 with their username, team and work email. Give them the printed temporary password, then do steps 29–31c for them |
| Change a developer's email | `aws cognito-idp admin-update-user-attributes --user-pool-id $POOL_ID --username <u> --user-attributes Name=email,Value=<new> Name=email_verified,Value=true` |
| Move to another team | `aws cognito-idp admin-remove-user-from-group --user-pool-id $POOL_ID --username <u> --group-name <old>` then `aws cognito-idp admin-add-user-to-group --user-pool-id $POOL_ID --username <u> --group-name <new>`. The change takes effect at the developer's next silent renewal, within `session.ttl_hours` (1 hour here). `/login` applies it at once [verified: gateway configuration, "Group changes during an open session"] |
| Reset a forgotten password (the user can also do it: section 5.1) | Either send a reset code to their email: `aws cognito-idp admin-reset-user-password --user-pool-id $POOL_ID --username <u>` [verified: the API sends a code like **Forgot your password?**]. Or set a temporary password yourself: `aws cognito-idp admin-set-user-password --user-pool-id $POOL_ID --username <u> --password 'Tmp-<random>-A1!' --no-permanent` [verified: the API sets a temporary or permanent password] |
| Reset a lost authenticator | `aws cognito-idp admin-delete-software-token --user-pool-id $POOL_ID --username <u>`. Because MFA is required, they register a new app at their next sign-in [verified: Cognito TOTP MFA, "Remove the TOTP token", and the CLI reference] |
| Disable a developer | `aws cognito-idp admin-disable-user --user-pool-id $POOL_ID --username <u>`. They lose access within one hour [verified]. Then section 5.13 |
| Find a username from the ID in CloudTrail | `aws cognito-idp list-users --user-pool-id $POOL_ID --filter "sub = \"<id>\"" --query 'Users[0].Username' --output text` |
| Find the ID of a username | `aws cognito-idp admin-get-user --user-pool-id $POOL_ID --username <u> --query "UserAttributes[?Name=='sub'].Value" --output text` |

### 5.3 Change a spending limit

Run on the *server*. Changes apply to the next request, with no restart [verified]. Amounts are in US cents. Start with the first command of step 26.1, which sets `KEY` and `API`.

| You want to | Command |
|---|---|
| Change everyone's default | Delete the old default (list the limits with step 26.3, then delete it with the command in step 26), then set a new one as in step 26.2. For example, `"amount":"8000"` sets $80 a day |
| Set a default for one team (applies to each member) | "Set a team default" in the table in step 26 |
| Set a personal limit | "Set a personal limit" in the table in step 26. Find `<id>` with section 5.2 |
| Remove a limit | List the limits (step 26.3), then delete one with the command in step 26 |
| Block a developer completely | Set a personal limit with `"amount":"0"` and `"period":"daily"`. A `0` limit blocks everything and doesn't reset by itself [verified] |

### 5.4 See spending and usage

| Question | Where to look |
|---|---|
| Cost per team (the real bill) | Cost Explorer → Service = Amazon Bedrock → Group by Tag `team`. Up to 24 hours late [verified] |
| Spending per developer, and who is near a limit | Admin console at `$ADMIN_URL` (from a machine in `ADMIN_CIDR`), or on the *server*: `curl -sSk "$GW_URL/v1/organizations/spend_limits/effective?period[]=daily&sort=spend_desc" -H "x-api-key: $(cat /srv/claude/secrets/admin_read_key)" \| jq .` |
| Who changed a limit | *Server:* `curl -sSk "$GW_URL/v1/organizations/spend_limits/audit" -H "x-api-key: $(cat /srv/claude/secrets/admin_read_key)" \| jq .` [verified] |
| Tokens per session | *Server:* `/srv/claude/telemetry/session-summary-<date>.csv` |
| Who called Bedrock, and when | CloudTrail → Event history. User name `claude-gateway-bedrock-user/<id or username>` |
| Admin screen in Claude Desktop | On an admin's laptop, set Claude Desktop's `bootstrapUrl` to `<GW_URL>/user/bootstrap`, then sign in as a member of `gateway-admins`. Needs Claude Desktop 4.23118.0 or later, and the admin screen manages spend limits only [verified: Claude apps gateway, "Connect Claude Desktop" and "Availability and limitations"] |

### 5.5 Onboard a new team

This example adds `team-c`. Use your own team name wherever `team-c` appears. A team name appears in five places, and the generator (step 21) writes four of them from `TEAMS`: the model lines, the team's policy, the allowed groups, and the team's Cognito group. The fifth is the Cognito group, which you create by hand (step 4).

**Before you start.** Check the region of your profiles. The profiles are created in `AWS_REGION`, and the gateway calls that region. A mismatch shows up later as `model id ... is invalid`.

```bash
source ~/claude-gw.env
echo "teams=$TEAMS region=$AWS_REGION upstream=$UPSTREAM"
```

- **Success:** your existing teams, and the region and upstream label of this deployment.
- **If it fails:** a value is empty. Add it to the values file, as in step 2.2.

**1. Workstation: add the team to the values file.**

```bash
echo 'export TEAMS="team-a team-b team-c"' >> ~/claude-gw.env
source ~/claude-gw.env && echo "$TEAMS"
```

The last `TEAMS` line in the file is the one used. Keep all the existing teams in the list.

- **Success:** the output lists all the teams.
- **If it fails:** the output is missing a team. Run `grep -n '^export TEAMS' ~/claude-gw.env` and delete any line you don't want.

**2. Workstation: create the team's inference profiles.** Run step 4.3, Option B, from the README. It skips the profiles already recorded and creates the missing ones. Then check:

```bash
T=team-c; V=$(echo $T | tr 'a-z-' 'A-Z_')
source ~/claude-gw.env
grep "^export P_${V}_" ~/claude-gw.env
```

- **Success:** one `export P_TEAM_C_...` line per model in `MODELS`, and the loop printed `created` for each.
- **If it fails:**
  - `AccessDeniedException ... not available for this account`: the account has no access to that model in this region. Run section 5.6, step 0.
  - `ResourceNotFoundException` or `ValidationException`: a model name in `MODELS` is wrong. Check it against step 3 of the README.
  - `STOP: ... tagged team=...`: a reused profile belongs to another team. Remove its `P_` line, then run the loop again.

**3. Workstation: allow the Bedrock role to use the new profiles.** Run the block in step 5.4 again. It includes every `P_` profile in the values file.

```bash
cd ~/claude-gw
aws iam get-role-policy --role-name claude-gateway-bedrock-user --policy-name bedrock \
  --query 'PolicyDocument.Statement[0].Resource' --output text | tr '\t' '\n' | grep -c 'application-inference-profile'
grep -c '^export P_' ~/claude-gw.env
```

- **Success:** the two counts are equal, and each is the number of teams times the number of models.
- **If it fails:** the counts differ, so the policy is out of date. Run step 5.4 again. A later `403 upstream denied` in the gateway log means the same thing.

**4. Workstation: create the Cognito group and the accounts.** Use the region of your user pool. In this deployment that is `AWS_REGION`.

```bash
aws cognito-idp create-group --user-pool-id $POOL_ID --group-name team-c --region $AWS_REGION
```

Then run step 11.2 for each person, with `G=team-c`, and check the members:

```bash
aws cognito-idp list-users-in-group --user-pool-id $POOL_ID --group-name team-c --region $AWS_REGION --query 'Users[].Username' --output text
```

- **Success:** the usernames you created are listed.
- **If it fails:**
  - `GroupExistsException`: the group already exists. Carry on.
  - `AccessDeniedException`: run the command from the workstation. The gateway server's role has no Cognito permission.
  - A user is missing from the list: run step 11.2 for that person.

**5. Copy the values file to the server.** Run the `base64` line from step 13.1 on the workstation, paste it into the server's root terminal, and check:

```bash
grep '^export TEAMS' /root/claude-gw.env
```

- **Success:** the line lists `team-c`.
- **If it fails:** the paste was cut short (`base64: invalid input`). Copy the line again in full.

**6. Server: write the new gateway configuration.** Run step 21.3, then step 21.4. You don't edit the template. The generator writes the new team's model lines, its policy and its entry in `allowed_groups`.

- **Success:** step 21.4 reports that the counts match, and `allowed_groups` lists `team-c`.
- **If it fails:** follow the messages in step 21.3 and 21.4.

**7. Server: restart the gateway and check it.**

```bash
cd /srv/claude/config && docker compose restart gateway && sleep 10
curl -sk -o /dev/null -w 'readyz: %{http_code}\n' https://127.0.0.1/readyz
docker logs --since 30s claude-gateway-1 2>&1 | grep -iE 'allowed groups|unknown upstream|error|references' | tail -n 10
```

- **Success:** `readyz: 200`, the `allowed groups` line includes `team-c`, and there are no `unknown upstream` or `error` lines.
- **If it fails:**
  - `readyz` isn't `200`: run `docker logs --tail 40 claude-gateway-1`. The first error line names the file or key at fault.
  - `unknown upstream`: the `UPSTREAM` value in the values file doesn't match the template. Check `grep UPSTREAM /root/claude-gw.env` and `grep -n 'name:' /srv/claude/config/gateway.yaml.tmpl`.
  - To undo: restore the newest backup and restart. The backup is taken by step 21.3.

    ```bash
    cp "$(ls -t /srv/claude/config/backup/gateway.yaml.* | head -n1)" /srv/claude/config/gateway.yaml
    cd /srv/claude/config && docker compose restart gateway
    ```

    Then remove the new team from `TEAMS` in the values file, so the next render doesn't put it back.

**8. Developers.** Run steps 29–31c for each new developer. A developer who is already signed in keeps the old groups until the session expires (`session.ttl_hours`, one hour). They should sign out and run `/login` again.

**9. Test.**

- **Model access:** a team-c developer runs `/model`. The list shows only `team-c-...` models.
  - **Success:** the list matches the `team-c` policy.
  - **If it fails:** the list is empty or shows another team's models. Check the developer's group (step 4), then have them sign in again (step 8).
- **Profile tag:** the new profile carries `team=team-c`.

  ```bash
  source ~/claude-gw.env
  aws bedrock list-tags-for-resource --resource-arn "$(grep "^export P_${V}_SONNET_5_5=" ~/claude-gw.env | cut -d= -f2-)" \
    --query "tags[?key=='team'].value" --output text
  ```

  - **Success:** `team-c`.
  - **If it fails:** the profile was created without the tag. Add it with `aws bedrock tag-resource`, then run this check again.
- **Cost:** after about 24 hours, `team-c` appears in Cost Explorer (step 32). If it doesn't, check that the `team` tag key is active (step 32).

### 5.6 Onboard a new model

This example adds Sonnet 4.6, which this deployment added. Substitute your model. A model is added to `MODELS` in the values file. The generator then adds one model line per team, and one entry in each team's policy. The new model isn't made the default: the default for each team is the first model of its family in `MODELS`.

**0. Workstation: check that the account can use the model in this region.** Use the model's global profile name:

```bash
source ~/claude-gw.env
aws bedrock-runtime converse --region "$AWS_REGION" --model-id global.anthropic.claude-sonnet-4-6 \
  --messages '[{"role":"user","content":[{"text":"hi"}]}]' \
  --query 'output.message.content[0].text' --output text
```

- **Success:** the command prints a reply.
- **If it fails:**
  - `AccessDeniedException ... not available for this account`: the account hasn't been given access to the model. In the Bedrock console, open **Model catalog**, choose an Anthropic model, and submit the use-case form (step 3). Wait for approval, then run this check again. This happened in this deployment for Sonnet 5.5 until the form was approved.
  - Any other error: check `AWS_REGION` and the model name (step 2 below).

**1. Pricing.** A model the gateway doesn't know is priced at the unknown-model rate of $5 / $25 per million tokens, and the gateway logs a warning [verified: gateway spend-limits docs, "How requests are priced"]. Check after step 7.

- **Success:** no `unknown` lines in the gateway log.
- **If it fails:** add a `pricing.overrides` row for the model in the template (configuration reference), then run step 21.3 and restart.

**2. Workstation: find the global profile name.**

```bash
aws bedrock list-inference-profiles --region "$AWS_REGION" --type-equals SYSTEM_DEFINED \
  --query "inferenceProfileSummaries[?starts_with(inferenceProfileId,'global.anthropic')].inferenceProfileId" --output text | tr '\t' '\n'
```

- **Success:** the name you need is listed, such as `global.anthropic.claude-sonnet-4-6`.
- **If it fails:** the name isn't offered in `AWS_REGION`. Check the spelling, then whether the model is offered in that region at all.

**3. Workstation: add the model to `MODELS`.** Append a new `MODELS` line with the existing entries kept:

```bash
echo 'export MODELS="sonnet-5-5=global.anthropic.claude-sonnet-5-5 opus-5-5=global.anthropic.claude-opus-5-5 haiku-5-5=global.anthropic.claude-haiku-5-5 sonnet-4-6=global.anthropic.claude-sonnet-4-6"' >> ~/claude-gw.env
source ~/claude-gw.env && echo "$MODELS"
```

Use your full list of existing models in place of the example. The last `MODELS` line is the one used.

- **Success:** the output lists every model, with the new one last.
- **If it fails:** an existing model is missing. Restore it from the list in step 3 of the README.

**4. Workstation: create the profiles.** Run step 4.3, Option B, from the README, then:

```bash
grep "SONNET_4_6=" ~/claude-gw.env
```

- **Success:** one `export P_..._SONNET_4_6` line per team.
- **If it fails:** see section 5.5, step 2. `AccessDeniedException` means step 0.

**5. Workstation: allow the new profiles in the Bedrock role.** Run the block in step 5.4 again, then check the counts:

```bash
cd ~/claude-gw
aws iam get-role-policy --role-name claude-gateway-bedrock-user --policy-name bedrock \
  --query 'PolicyDocument.Statement[0].Resource' --output text | tr '\t' '\n' | grep -c 'application-inference-profile'
grep -c '^export P_' ~/claude-gw.env
```

- **Success:** the two counts are equal.
- **If it fails:** the policy block wasn't run after the change. Run step 5.4 again.

**6. Server: copy the values file.** Repeat section 5.5, step 5.

**7. Server: write the new gateway configuration.** Run step 21.3, then step 21.4. You don't edit the template. Check that the new model is in the configuration:

```bash
grep -c "sonnet-4-6" /srv/claude/config/gateway.yaml
```

- **Success:** one `models:` line per team, plus one `availableModels` entry per team, for each team. With two teams, that's at least `4`.
- **If it fails:** step 21.4 reports the reason. Fix the values file, then run 21.3 again.

**8. Server: restart and check.** Run step 7 of section 5.5, then:

```bash
docker logs --since 30s claude-gateway-1 2>&1 | grep -iE 'unknown upstream|references|invalid|error' | tail -n 10
```

- **Success:** no lines.
- **If it fails:** the table at the end of this section names each message and its fix.

**9. Test with a developer.** In Claude Code, run `/model`, choose the new model, and send `hi`.

- **Success:** the model replies. The gateway log shows the request as `"status":200`:

  ```bash
  docker logs --since 2m claude-gateway-1 2>&1 | grep '"evt":"inference"' | tail -n 3
  ```

- **If it fails:** find the `"status"` value in the log line, then use the table below.

**10. Retire a model.**

1. Remove it from the `MODELS` line in the values file, and delete its `P_` lines from `~/claude-gw.env`. Copy the file to the server (section 5.5, step 5).
2. Run step 21.3 and 21.4, then restart the gateway (section 5.5, step 7).
3. Delete the profiles this setup created (names starting `cc-`). Leave reused profiles in place.
4. Run the block in step 5.4 again.

**Failure table** (messages seen in this deployment)

| What you see | Cause | Next step |
|---|---|---|
| `references unknown upstream 'X'` in the gateway log | The `UPSTREAM` value doesn't match the template | Check `UPSTREAM` in the values file, then run step 21.3 |
| `model id ... is invalid`, with `AWS says model id ... this AWS account and region offer` | The profile ARN is in another region, or doesn't exist there | Check `AWS_REGION` against the profile's region, then run step 0 |
| `anthropic.... is not available for this account` (AccessDenied) | The account has no access to the model | Step 0: submit the use-case form and wait for approval |
| `403 upstream denied the request` in the app | The Bedrock role's policy lacks the profile ARN | Step 5, then run the block in step 5.4 again |
| `Gateway refused the request ... you aren't in a group that can use this gateway` | The user isn't in one of `allowed_groups` | Section 5.5, step 4: add the user to the group, then sign in again |
| `Could not verify the gateway's TLS certificate` | The machine doesn't trust `ca.crt` | Step 30 of the README, on that machine |
| `readyz` isn't `200` after a change | The rendered config is invalid, or the gateway can't start | `docker logs --tail 40 claude-gateway-1`, then restore the backup (section 5.5, step 7) |

**Open gaps:** a developer's open session keeps the groups it was issued with for up to an hour, so a group change needs a new sign-in. A team's name can't be changed once its Cognito group exists, because this guide doesn't rename groups. Cost reporting by a new tag value hasn't been tested in this deployment.

### 5.7 Apply any gateway configuration change

The gateway reads `gateway.yaml` only when it starts [verified]. After editing `gateway.yaml.tmpl`, or after copying a changed values file to the server, run on the *server*:

1. Run 21.3 (fill in the values) and 21.4 (check) of step 21. Every run keeps the previous file in `/srv/claude/config/backup/`.
2. Restart the gateway and check that it is ready:

```bash
cd /srv/claude/config && docker compose restart gateway && sleep 10 && \
  curl -sk -o /dev/null -w 'readyz: %{http_code}\n' https://127.0.0.1/readyz
```

You should see `readyz: 200`.

### 5.8 Upgrade Claude Code (gateway and developers together)

Many features need a minimum Claude Code version on both the gateway server and the developer machines [verified: the gateway configuration and spend-limits pages list both versions per feature]. Keeping both on the same version, and upgrading monthly, is this guide's rule for meeting that [assumed by ai].

1. *Workstation:* find the newest version with `curl -fsSL https://downloads.claude.ai/claude-code-releases/latest; echo`. Set `CLAUDE_VERSION` to it in `~/claude-gw.env`, then copy the values file to the server (section 5.5, item 5).
2. *Server:* back up with `/srv/claude/config/backup.sh`. The gateway updates its own database tables when a new version starts [verified].
3. *Server:* repeat step 19 in full, which downloads, verifies and packages the new version.
4. *Server:* `cd /srv/claude/config && sed -i "s/^CLAUDE_VERSION=.*/CLAUDE_VERSION=${CLAUDE_VERSION}/" .env && docker compose up -d gateway`.
5. Run tests T1, T3, T5 and T8.
6. *Each developer EC2, as the developer:* `curl -fsSL https://claude.ai/install.sh | bash -s <new version>`, then `claude --version`.

To go back, set the old version in `.env`, restore the backup from item 2 (section 5.12, items 3–4), then run `docker compose up -d gateway`.

### 5.9 Change the gateway address, or how developers appear in AWS

**Switch between `uuid` and `username`.**
1. *Server:* in `/srv/claude/config/gateway.yaml.tmpl` (step 21.2), set `email_claim: email` and `session_name: sub` for `uuid`, or `email_claim: cognito:username` and `session_name: email` for `username`.
2. *Server:* apply the change (section 5.7).
3. The gateway picks up the change when it restarts in item 2. Developers get it at their next silent renewal, or at once with `/login`. How existing sessions handle a changed `session_name` isn't documented [assumed by ai].
4. Run test T4.

**Use a name instead of the IP address**, if Cognito or Claude Code won't accept an IP (open question V1).
1. On every laptop and developer EC2, add `<GW_PRIVATE_IP> claude-gw.internal` to the hosts file: `/etc/hosts` on Linux and macOS, or `C:\Windows\System32\drivers\etc\hosts` on Windows. The certificate from step 16 already covers this name.
2. *Workstation:* set `GW_URL=https://claude-gw.internal` in `~/claude-gw.env`.
3. *Workstation:* update the Cognito callback address. Repeat **every** option, because options left out are reset to their defaults [verified: CLI reference, `update-user-pool-client`]:

   ```bash
   source ~/claude-gw.env
   aws cognito-idp update-user-pool-client --user-pool-id $POOL_ID --client-id $CLIENT_ID \
     --allowed-o-auth-flows code --allowed-o-auth-flows-user-pool-client \
     --allowed-o-auth-scopes openid profile --supported-identity-providers COGNITO \
     --callback-urls "${GW_URL}/oauth/callback" \
     --refresh-token-validity 1 --access-token-validity 60 --id-token-validity 60 \
     --token-validity-units RefreshToken=days,AccessToken=minutes,IdToken=minutes --query UserPoolClient.CallbackURLs
   ```

4. Copy the values file to the server, then apply the change (section 5.7).
5. On each developer EC2, change `forceLoginGatewayUrl` in `/etc/claude-code/managed-settings.json`. Developers type `/login` again.

### 5.10 Renew the certificate, and change secrets

| Item | How |
|---|---|
| HTTPS certificate (lasts 825 days) | Put `ca.key` back in `/srv/claude/certs` from offline storage. Redo 16.3 and 16.4 of step 16, then `docker compose restart caddy`, then `rm ca.key`. Send developers the new fingerprint |
| Admin keys | Replace `admin_write_key` and `admin_read_key` as in step 17, then `docker compose restart gateway admin-console` |
| Console password | Rerun step 22, then `docker compose restart caddy` |
| Database password | `docker exec claude-postgres-1 psql -U gateway -c "ALTER ROLE gateway PASSWORD '<new>'"`, write the new value to `pg_password`, then `docker compose restart gateway` |
| Cognito client secret | Create a new app client (step 10). Update `CLIENT_ID` and `CLIENT_SECRET` in the values file, copy it to the server, and rewrite `oidc_client_secret` (17.1). Apply the change, then delete the old client |

### 5.11 Update a ready-made image

*Server:* rerun step 18. This pulls the newest builds and records their digests. Then rebuild `.env` with step 24.1, run `docker compose up -d`, and run 25.2 and 25.3 of step 25. To go back, restore the previous `images.env` lines into `.env`, then run `docker compose up -d` again.

### 5.12 Rebuild after losing the server

1. Launch a new server with the **same private IP** (step 12, Option A), then do steps 13–15 and 18–19.
2. Instead of creating new certificates and secrets, copy back the offline copies: `ca.crt`, `gw.crt` and `gw.key` into `/srv/claude/certs`, and the five secret files into `/srv/claude/secrets`. Set the owners and modes as in steps 16 and 17.
3. Do steps 20–24. Before step 25, start only the database: `cd /srv/claude/config && docker compose up -d postgres`.
4. Restore the newest backup. Make a download link on the workstation (test T11), then on the server run:

   ```bash
   curl -fsS -o /tmp/latest.sql.gz '<link>'
   gunzip -c /tmp/latest.sql.gz | docker exec -i claude-postgres-1 psql -q -U gateway gateway
   ```

5. Do step 25, and recreate the cron jobs (27.3 and 28.3). Then run tests T1 and T5.

You lose the spending totals and limit changes made since the last weekly backup. Cost Explorer and CloudTrail lose nothing.

### 5.13 When a developer leaves

1. Disable their Cognito account (section 5.2).
2. Delete their personal limits (list them with step 26.3, and delete them with the command in step 26).
3. Remove their access to the developer EC2.

### 5.14 Regular checks

| How often | Check | How |
|---|---|---|
| Daily | The gateway is healthy | *Server:* `curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1/readyz` prints `200` |
| Weekly | A backup was made | *Workstation:* `aws s3 ls s3://$BACKUP_BUCKET/pgdump/ \| tail -n2` |
| Weekly | Who spends the most | Section 7.1 |
| Weekly | The server is big enough | Section 7.5 |
| Monthly | Cost per team | Cost Explorer |
| Monthly | Upgrade Claude Code | Section 5.8 |
| Monthly | Update the server's operating system | Section 5.15 |
| Every 15 minutes, automatically | Health check with alerts | Section 5.16 |
| Every two years | Renew the certificate | Section 5.10 |

### 5.15 Update the server's operating system

**Purpose.** Install Amazon Linux security and bug fixes. On Amazon Linux 2023, a plain `dnf upgrade` installs nothing, because each server is locked to the release it was launched with. You choose the release to move to with `--releasever` [verified: AL2023 user guide, "Deterministic upgrades through versioned repositories"].

**Run on.** Gateway server, as root, at a quiet time. Developers lose access for a minute or two while the server restarts.

```bash
/srv/claude/config/backup.sh                                   # back up first
dnf check-update --releasever=latest --security | tail -n +3   # see what's waiting
dnf -y upgrade --releasever=latest
needs-restarting -r || reboot
```

**You should see.** A list of packages, then `Complete!`. If the kernel or core libraries changed, `needs-restarting -r` reports that a reboot is needed and the server restarts.

After it comes back (reconnect as in step 13), run 25.2 and 25.3 of step 25. The containers start again by themselves.

**If it fails.**

| Symptom | Fix |
|---|---|
| `needs-restarting: command not found` | Run `dnf -y install dnf-utils`, or simply `reboot` [assumed by ai: the package name on AL2023] |
| A container doesn't come back | `cd /srv/claude/config && docker compose up -d`, then read its log |

Docker comes from the Amazon Linux repository, so this also updates Docker. Docker Compose (step 14) and the container images (step 18) aren't updated by `dnf`. Update them as in sections 5.11 and 5.8.

### 5.16 Get alerted when something breaks

**Purpose.** Without this, nobody notices until a developer complains. A small script runs every 15 minutes and reports each problem it finds:
- the gateway isn't ready;
- the disk is more than 80% full;
- the last backup is older than 8 days;
- the HTTPS certificate expires within 30 days.

By default it writes problems to the system log, where you can read them with `journalctl -t claude-health`. To get an email as well, connect an Amazon SNS topic (optional, below).

**Run on.** Gateway server, as root. Three parts: write the checks, schedule them, then test them.

**5.16.1 — Write the check script.** It reads its settings from `/root/claude-gw.env`, which step 13 copied.

```bash
cat > /srv/claude/config/health.sh <<'EOF'
#!/usr/bin/env bash
# Reports problems to the system log, and to SNS if SNS_TOPIC_ARN is set in /root/claude-gw.env.
source /root/claude-gw.env
P=()
[ "$(curl -sk -o /dev/null -w '%{http_code}' https://127.0.0.1/readyz)" = 200 ] || P+=("gateway not ready (/readyz)")
USE=$(df --output=pcent / | tail -n1 | tr -dc '0-9'); [ "$USE" -lt 80 ] || P+=("disk ${USE}% full")
LAST=$(grep -h 'done' /var/log/claude-backup.log 2>/dev/null | tail -n1 | grep -oE '[0-9]{8}' | head -n1)
if [ -z "$LAST" ] || [ $(( ( $(date -u +%s) - $(date -u -d "$LAST" +%s) ) / 86400 )) -gt 8 ]; then P+=("no backup in the last 8 days"); fi
openssl x509 -checkend $((30*86400)) -noout -in /srv/claude/certs/gw.crt >/dev/null || P+=("certificate expires within 30 days")
[ ${#P[@]} -eq 0 ] && exit 0
MSG="claude-gateway $(hostname): ${P[*]}"
logger -t claude-health "$MSG"
[ -n "${SNS_TOPIC_ARN:-}" ] && aws sns publish --topic-arn "$SNS_TOPIC_ARN" --subject "Claude gateway alert" --message "$MSG" >/dev/null
EOF
chmod 700 /srv/claude/config/health.sh
```

**5.16.2 — Schedule it every 15 minutes.**

```bash
echo '*/15 * * * * root /srv/claude/config/health.sh' > /etc/cron.d/claude-health && chmod 644 /etc/cron.d/claude-health
cat /etc/cron.d/claude-health
```

You should see the cron line above.

**5.16.3 — Run it once by hand.**

```bash
/srv/claude/config/health.sh; echo "exit code $?"
```

**You should see.** `exit code 0`, meaning there are no problems. The backup check reads the dates that `backup.sh` writes to `/var/log/claude-backup.log` (step 27), so it reports "no backup" until the first scheduled backup has run.

**5.16.4 — Test an alert.** Stop the gateway, run the check, read the log, then start the gateway again.

```bash
docker stop claude-gateway-1
/srv/claude/config/health.sh
journalctl -t claude-health -n 1 --no-pager
docker start claude-gateway-1
```

You should see `gateway not ready (/readyz)` in the log line.

**If it fails.** If `exit code` is not `0` with the gateway running, the log line names each problem. `disk ...% full` means free space is short (section 7.5). `certificate expires within 30 days` means you need section 5.10.

**Optional: email alerts through Amazon SNS.** SNS has a free tier that should cover a few alerts a month, but I couldn't confirm the current pricing [assumed by ai: check the SNS pricing page].

1. *Workstation:* create the topic, subscribe your email, and allow the host role to publish:

   ```bash
   source ~/claude-gw.env
   TOPIC=$(aws sns create-topic --name claude-gateway-alerts --query TopicArn --output text)
   aws sns subscribe --topic-arn $TOPIC --protocol email --notification-endpoint <your-email>
   aws iam put-role-policy --role-name "$HOST_ROLE_NAME" --policy-name claude-gateway-alerts \
     --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"sns:Publish\",\"Resource\":\"$TOPIC\"}]}"
   echo "export SNS_TOPIC_ARN=$TOPIC" >> ~/claude-gw.env
   ```

2. Confirm the subscription from the email AWS sends you.
3. Copy the values file to the server (section 5.5, item 5).

**You should see,** after repeating the alert test above: an email titled "Claude gateway alert".

---

## 6. When something goes wrong

### 6.0 First, collect information

*Server:*

```bash
source /root/claude-gw.env && cd /srv/claude/config
docker compose ps
docker logs --tail 50 claude-gateway-1
for p in healthz readyz; do echo "$p: $(curl -sk -o /dev/null -w '%{http_code}' https://127.0.0.1/$p)"; done
aws sts get-caller-identity --query Arn --output text
aws sts assume-role --role-arn arn:aws:iam::${ACCOUNT_ID}:role/claude-gateway-bedrock-user --role-session-name diag --query Credentials.Expiration --output text
timedatectl | grep -i synchronized
```

| Line | Healthy result |
|---|---|
| `docker compose ps` | Every service `Up`, postgres `(healthy)` |
| `healthz` / `readyz` | `200` / `200` |
| `get-caller-identity` | `arn:aws:sts::<account>:assumed-role/claude-gateway-host/i-...`, or your `HOST_ROLE_NAME` |
| `assume-role` | A date about one hour ahead |
| `timedatectl` | `System clock synchronized: yes` |

**More detail from the gateway.** In `docker-compose.yml`, add these two lines under the `gateway:` service, then run `docker compose up -d gateway`:

```yaml
    environment:
      CLAUDE_GATEWAY_LOG_LEVEL: debug
```

With debug on, the log also lists the claim names in each Cognito sign-in token [verified]. Remove the lines when you're done.

**On a developer EC2:** run `claude --debug-file ./claude-debug.txt`, repeat the problem, and read the file [verified].

### 6.1 Sign-in problems

| What the developer sees | Cause | Fix |
|---|---|---|
| "Gateway hosts must be on your organization's private network" | The address isn't private | Use the private IP, or a name that points only to it [verified] |
| "Gateway login would go through proxy …" | A web proxy is set on the developer EC2 | Add the gateway address to `NO_PROXY` [verified] |
| Browser certificate warning | The laptop doesn't trust the CA | Step 30 |
| Cognito `redirect_mismatch` | The callback address differs from `GW_URL` | Step 10, or section 5.9 |
| "Sign-in could not be completed" | The user isn't in an allowed group, or the gateway can't read the group | Check the user's groups (section 5.2). Turn on debug (6.0) and check that `cognito:groups` is present in the token |
| "Administrator policy requires a Cloud gateway sign-in" | An API key setting is still on the machine | Step 29, the `grep` line [verified] |
| `/login` shows the normal account choice | The managed settings file isn't found | Step 29 [verified] |
| "token expired / not yet valid" right after sign-in | The server's clock is wrong | Fix the time sync on the server [verified] |
| "The gateway is limiting sign-in attempts" | Too many tries from one address | Wait 10 minutes [verified] |

### 6.2 Model request problems

| What you see | Cause | Fix |
|---|---|---|
| A developer has no models, or every request is refused with 400 | The gateway can't read the team (open question V2) | Turn on debug (6.0) and look for the group claim's name. If it's missing, add a Cognito pre-token-generation Lambda that copies `cognito:groups` into `groups`, then set `groups_claim: groups` |
| "all upstreams failed" (502) | Bedrock refused the request | The gateway log shows Bedrock's exact reason [verified] |
| Log: "Could not load credentials from any providers" | The gateway can't use the instance role | Anthropic documents the cause on EC2 as a hop limit of 1 blocking a containerized gateway [verified: gateway deploy, "Troubleshooting"]. This setup runs the gateway on the host network so hop limit 1 still works [assumed by ai]. Check `network_mode: host` (step 24), and that the instance has a role (step 12) |
| Log: `AccessDenied` on `sts:AssumeRole` | The trust policy names a different host role | Redo step 5.3 with the correct `HOST_ROLE_NAME` |
| Bedrock `AccessDenied` (403) | An address is missing from the Bedrock role, or the use-case form wasn't submitted | CloudTrail → Event history → open the failed event and copy the resource it names, add it to the `Resource` list in the policy block of step 5.4, then run that block again [assumed by ai]. The role needs both the inference-profile and foundation-model ARNs, and the use-case form gates access [verified: gateway configuration, "Amazon Bedrock"] |
| "on-demand throughput isn't supported" | A model is mapped to a bare model ID | Map it to the team's profile ARN [assumed by ai: this error text isn't in the official docs] |
| Answers stop partway after a quiet period | The front end timed out | Check `read_timeout` and `flush_interval` (step 22) |
| "too many requests" | A Bedrock quota was reached | Section 7.6 |

### 6.3 Spending limit problems

| What you see | Cause | Fix |
|---|---|---|
| Every request says "spend limit unavailable" | The database is down. Blocking is deliberate, because this setup sets `fail_closed_on_error: true`. The gateway default is to allow requests [verified: spend limits, "Postgres availability"] | `docker start claude-postgres-1`, then read its log |
| A developer is blocked sooner than expected | A personal or team limit is lower than the default | List the limits (step 26.3). A personal limit wins, then the strictest team limit, then the default [verified] |
| A new limit blocks someone at once | Spending earlier in the period counts [verified] | Expected. Wait for the reset, or raise the limit |
| The gateway's figures differ from the bill | They're estimates from list prices | Section 7.2 |
| A model is costed at $5/$25 per million tokens | The gateway doesn't recognize the model ID | Keep the model name in the ID, or add `pricing.overrides` [verified] |

### 6.4 Usage data problems

| What you see | Cause | Fix |
|---|---|---|
| No `metrics.jsonl` file | The collector receives nothing | `docker logs claude-otel-collector-1`. Check that `telemetry.forward_to` reads `url: http://localhost:4318` (step 21), that the gateway service sets `CLAUDE_GATEWAY_ALLOW_LOOPBACK: "1"` (step 24), and look for `ECONNREFUSED_SSRF` in `docker logs claude-gateway-1`, which means that variable is missing [verified]. Also check that `/srv/claude/telemetry` is owned by 10001 (step 15) |
| No `claude_code.token.usage` in the file | The developer didn't accept the organization settings (open question V11) | Ask them to restart Claude Code and accept |
| Data arrives every minute instead of every 5 | The interval setting isn't applied (open question V6) | Check that it's in every team block, apply the change, and ask developers to restart Claude Code |
| The summary CSV has 0 rows | The file layout differs from what the script expects | `head -n1 /srv/claude/telemetry/metrics.jsonl \| jq .`, then adjust the field names in `session_summary.py` |

### 6.5 Cost report problems

| What you see | Cause | Fix |
|---|---|---|
| No `team` in Cost Explorer | The tag isn't active, or up to 48 hours haven't passed since activation | Step 32 [verified: AWS Billing, "Activating user-defined cost allocation tags"] |
| Cost under "No tag key" | Some calls didn't use a team profile | Every `models` line must map to a team profile ARN. Run test T12 |
| Older costs have no team | Tags apply only from activation onwards [verified] | Expected. To tag up to 12 months back, use **Backfill tags** in Billing → Cost allocation tags [verified: AWS Billing, "Backfill cost allocation tags"] |

### 6.6 What happens when a part fails

| If this fails | Effect on developers | Recovery |
|---|---|---|
| The gateway process crashes | A few seconds of errors. Docker restarts it | Automatic. If it keeps crashing, section 6.0 |
| The server restarts | Down for a few minutes | Automatic (step 25) |
| The server is lost | **Nobody can use Claude Code** | Section 5.12, about 1–2 hours [speculation by ai] |
| The database is down | All requests blocked, because `fail_closed_on_error: true` is set [verified] | `docker start claude-postgres-1` |
| The disk is full | The database can't write, so requests are blocked | Free space, or enlarge the disk |
| Cognito is down | New sign-ins fail. A gateway restarted during the outage can't start [verified] | Wait for AWS. **Don't restart the gateway meanwhile** |
| STS refuses the role | Requests fail. The gateway never sends them with the upstream's own credentials. It would try a later upstream, and this setup has only one [verified: gateway configuration, "Bedrock in another AWS account"] | Section 6.2 |
| NAT gateway down | Everything fails | Fix the NAT or the route |
| The certificate expired | Everything fails | Section 5.10 |
| The collector is down | Usage data for that time is probably lost. The docs don't say whether the gateway buffers it [assumed by ai]. No effect on developers | `docker compose restart otel-collector` |
| The admin console is down | None | `docker compose restart admin-console`. Use the limit commands (step 26) meanwhile |

---

## 7. Tuning

### 7.1 Choose spending limits

- Anthropic reports about $13 per developer per active day on average, and under $30 for 90% of developers [verified].
- Past use here was about $300 per 5 days for 1–2 developers [mentioned by user].

1. Start with the defaults: $60 a day, $225 a week and $825 a month.
2. After two weeks, list what each developer spent. Run on the *server*:

   ```bash
   KEY=$(cat /srv/claude/secrets/admin_read_key)
   for p in daily weekly monthly; do
     curl -sSk "${GW_URL}/v1/organizations/spend_limits/effective?period[]=$p&sort=spend_desc&limit=50" -H "x-api-key: $KEY" | jq -c '.data[]'
   done
   ```

3. Set limits to about 2× a typical developer's daily spend, 1.5× their weekly spend and 1.25× their monthly spend [assumed by ai].
4. Give the one or two heaviest users personal limits, rather than raising everyone's.

### 7.2 Make the gateway's figures match the bill

The gateway estimates cost from list prices. Global profiles cost about 10% less than regional ones [verified]. After two weeks, compare each team's Cost Explorer total with the gateway's spending for that team's members. If they differ consistently, add `pricing: { multiplier: <bill ÷ gateway figure> }` at the top level of the template, then apply the change (section 5.7) [verified: the setting exists].

### 7.3 How often developers sign in

| Setting | Where | Effect |
|---|---|---|
| Refresh-token validity | Cognito app client (step 10, or section 5.9's update command) | How often developers enter their password and code. Default 1 day |
| `session.ttl_hours` | Template | How long a gateway session lasts before it renews silently. It also sets how fast a disabled user loses access [verified] |

### 7.4 Reduce what Claude Code spends

| Setting | Effect |
|---|---|
| Keep Sonnet as each team's `model` | Opus costs twice Sonnet's price per token [verified] |
| Keep Haiku as `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Background tasks use the cheapest model [verified] |
| Remove Opus from a team's `availableModels` | A hard rule |
| Leave prompt caching on | Cache reads cost a fraction of normal input: $0.10 against $2 per million tokens on Sonnet 5.5 [verified] |
| Keep the 5-minute cache lifetime, unless T17 shows misses after pauses | 1-hour cache writes cost 2× the input price, against 1.25× for 5-minute writes [verified]. The 1-hour lifetime pays off only when developers often pause 5–60 minutes inside one task. To try it, add `promptCacheTtl: 1h` to each team's `cli` block, then apply the change (5.7). Spend limits count the higher rate from gateway v2.1.286 [verified: gateway config, "One-hour prompt cache"] |
| Keep the model and effort level fixed within a session | Through the gateway, changing either discards the cache [verified]. Tell developers (section 5.1) |
| Watch for cache misses | Run test T17 monthly, or when a team's spending jumps. Section 9.11 lists the causes |

#### Choose models by task

Claude Code has no setting that picks a model from how hard a task is, and the gateway can't route by task either. Its routing options are region, account, team group, provisioned throughput, endpoint, model ID and built-in model [verified: gateway configuration reference]. Three Claude Code features come close. Pick them by their effect on the prompt cache.

Prices per million tokens, input / output [verified: pricing]: Opus 5.5 $4 / $20, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 / $0.50 (prompts up to 100k tokens).

| Approach | How the model is chosen | Effect on the main conversation's cache |
|---|---|---|
| **Subagents with a `model` field** (recommended) | Claude hands a matching subtask to a subagent, which runs on the model its file names. Each subagent file can also set its own `effort` [verified: subagents doc] | None. A subagent has its own cache [verified] |
| **`opusplan`** | Opus in plan mode, Sonnet otherwise [verified]. The developer decides by entering plan mode | Every switch into or out of plan mode is a model switch, so the cache starts again [verified] |
| **Effort level** (`/effort`) | Lower effort for simple work, higher for hard reasoning. Thinking tokens are billed as output [verified: costs doc] | Changing it mid-session discards the cache through the gateway [verified]. Set it at the start of a session |

These don't work here:

| Approach | Why not |
|---|---|
| The advisor tool (a stronger model consulted at decision points) | Not available on Amazon Bedrock, and it needs feature flags that gateway sessions don't fetch [verified: advisor doc and gateway "Availability and limitations"] |
| Fallback model chains | They switch when a model is overloaded, unavailable, or returns another non-retryable server error, never by task [verified: model-config doc, "Fallback model chains"] |
| `/model` mid-task | It works, but the next turn re-reads the whole conversation without cache [verified]. Switch only between tasks, after `/clear` |

**A suggested setup.** The main reasoning is that the main conversation stays on Sonnet with a warm cache, and only the delegated subtasks run on other models [assumed by ai].

1. Keep each team's default model on Sonnet 5.5, and background tasks on Haiku. The team policies already do both.
2. Add an `Explore` subagent with `model: haiku`, as in test T18, so code searches run on Haiku. Add a reviewer or planner subagent with `model: opus` for hard design or debugging questions. There are two places for these files:
   - **For every developer at once (recommended):** put the files on each developer EC2 in `/etc/claude-code/.claude/agents/`. That's the `.claude/agents/` folder inside the managed settings directory. These files take precedence over project and user subagents with the same name [verified: subagents doc, "Choose the subagent scope"; managed-settings, Linux path]. One file serves every team only if it uses the `haiku` or `opus` alias, so this needs V16 to pass.
   - **Per repository:** commit them in `.claude/agents/`, shared through the repository [verified]. Use this when teams need different subagents, or full team IDs.
3. Run test T18 first. If the `haiku` or `opus` alias is substituted, use the full team ID in the file instead, such as `model: team-a-claude-haiku-5-5`.
4. Offer `opusplan` only if T18 step 4 passes. Tell developers that each plan-mode switch costs one turn without cache.
5. To cap effort for everyone, set `maxEffortLevel` in the team policy [verified: model-config doc].

Every subagent model must be in the team's `availableModels`. If it isn't, Claude Code runs that subagent on a fallback model: the newest permitted version of the alias's family, then `CLAUDE_CODE_SUBAGENT_MODEL`, then the main conversation's model. Interactive sessions show a warning [verified: subagents doc, "When an allowlist blocks a subagent model"].

#### Limit how large a conversation grows

Gateway sessions use the 1M-token context window for Sonnet 5 and later, and compact at about 967K tokens [verified: gateway configuration, "Context window in terminal sessions"]. Every turn re-sends the whole conversation [verified: costs doc]. Late in a long session, each turn can therefore re-read hundreds of thousands of tokens. They're mostly cache reads, at $0.10 per million on Sonnet 5.5, but they still add up.

To compact earlier, add this line to each team policy's `env` block, then apply the change (section 5.7):

```yaml
          CLAUDE_CODE_AUTO_COMPACT_WINDOW: "200000"
```

Claude Code applies it without asking the developer to approve it [verified: gateway configuration, same section].

| | Default (about 967K) | 200K window |
|---|---|---|
| Tokens re-read per late turn | Up to about 967K | Up to about 200K |
| What Claude remembers | More of the session in full | Older parts of the session as a summary |
| Compaction itself | Rare, but large | More often, each one smaller. Compaction is a request of its own [verified: costs doc] |

**Suggestion:** start with the default. If `/usage` or the gateway's figures show long sessions driving spend, set 200K for that team [assumed by ai].

#### Two costs that are easy to miss

- **Haiku's long-prompt rate.** Haiku 5.5 costs $0.10 / $0.50 per million tokens only for prompts up to 100k tokens. Above that, the whole request is charged at a higher rate. The gateway prices this correctly from v2.1.293 [verified: spend limits, "Long-prompt rates"; pricing page]. Background tasks with a long conversation can cross the threshold, so a 200K compaction window also helps here.
- **Requests while a developer is idle.** Session recaps, idle compaction and next-prompt suggestions send requests while nobody is typing. Suggestions reuse the cache, so they're mostly cheap cache reads [verified: costs doc, "Background token usage"]. Scheduled tasks and goal check-ins also re-send the whole conversation while idle [verified: costs doc, "Why usage climbs in a long session"]. Each of these can be turned off. The costs doc links the setting for each.

### 7.5 Is the server big enough?

*Server:* `docker stats --no-stream; free -m; df -h /`

| If you see | Do this |
|---|---|
| Less than 200 MB of memory free, or containers restarting | Move to the next size (below) |
| CPU credit balance falling toward 0 (EC2 console → Monitoring → CPU credit balance) | Move to the next size |
| Disk more than 70% full | Lower the log and usage file sizes, or enlarge the disk |

To resize, run on the *workstation* (use `t3.medium` on x86_64):

```bash
aws ec2 stop-instances --instance-ids $GW_INSTANCE_ID && aws ec2 wait instance-stopped --instance-ids $GW_INSTANCE_ID
aws ec2 modify-instance-attribute --instance-id $GW_INSTANCE_ID --instance-type '{"Value":"t4g.medium"}'
aws ec2 start-instances --instance-ids $GW_INSTANCE_ID
```

The private IP stays the same, and everything starts again by itself (step 25).

### 7.6 Bedrock says "too many requests"

In CloudWatch, check the `AWS/Bedrock` metric `InvocationThrottles` [verified]. Compare it with the quotas you noted in step 3, and request an increase in Service Quotas.

---

## 8. Settings

Each kind of setting lives in one place, and changes in one way:

| Kind | Where | How to change |
|---|---|---|
| Your values | `~/claude-gw.env` (workstation), copied to `/root/claude-gw.env` (server) | Edit, copy to the server (5.5 item 5), then apply (5.7) |
| Gateway behavior | `/srv/claude/config/gateway.yaml.tmpl` | Edit, then apply (5.7) |
| Secrets | `/srv/claude/secrets/`, plus an offline copy | Replace the file, then restart that container |
| Spending limits | The database | The limit commands (step 26), the admin console or Claude Desktop. No restart needed |
| AWS resources | The AWS account | AWS CLI or Console |

| Setting | Where | Default | Controls |
|---|---|---|---|
| `GW_URL` | Values → `listen.public_url` | `https://<GW_PRIVATE_IP>` | The address developers and Cognito use |
| `ADMIN_CIDR` | Values → security group rule on port 9443 (step 8) | Set in step 2.4 | Which addresses may open the admin console. Changing it needs a new rule (`authorize-security-group-ingress`) and a `revoke` of the old one |
| Decision 3 (2.2) | Template (step 21.2): `session_name`, `email_claim` | `uuid` | What CloudTrail shows per developer (5.9) |
| `TEAMS` | Values | `team-a team-b` | Which profiles step 4 creates (5.5) |
| `MODELS` | Values | Sonnet, Opus and Haiku 5.5, global | Which profiles step 4 creates (5.6) |
| `CLAUDE_VERSION` | Values, `.env` | Latest at install | Gateway and developer version (5.8) |
| `HOST_ROLE_NAME` | Values | `claude-gateway-host` | The gateway server's instance role |
| `listen.trusted_proxies` | Template | `172.30.0.0/24` | Lets the gateway see client addresses behind Caddy |
| `oidc.allowed_groups` | Template | Teams plus `gateway-admins` | Who may sign in |
| `oidc.groups_claim` | Template | `cognito:groups` | Where team membership is read from |
| `session.ttl_hours` | Template | 1 | Silent renewal, and how fast a disabled user loses access [verified] |
| `store.max_connections` | Template | 15 | Database connections. The gateway's own default is 5 [verified] |
| `models` | Template | One line per team and model | Routing to team profiles, and pricing [verified] |
| `managed...availableModels` | Template | The team's models | What each team may use [verified] |
| `managed...model` | Template | The team's Sonnet | Default model |
| `OTEL_METRIC_EXPORT_INTERVAL` | Template | 300000 ms | How often usage is reported |
| `admin.blocked_message` | Template | Text | The message shown when a developer is blocked |
| `admin.*_retention_*` | Template | Gateway defaults: 13 months spend, 365 days audit, 90 days identity [verified] | How long the database keeps data |
| `enforcement.fail_closed_on_error` | Template | `true` | Block, rather than allow, while the database is down [verified] |
| `pricing` | Template | Not set | Cost estimate corrections (7.2) [verified] |
| Spending limits | Database | $60 / $225 / $825 per person | Blocking (5.3) |
| Image digests | `images.env`, `.env` | Pinned at install | Exact software (5.11) |
| Container logs | `docker-compose.yml` | 20 MB × 5 per container | Disk use |
| Usage file rotation | `otel.yaml` | 50 MB, 30 days, 10 files | Disk use |
| Console password | `Caddyfile`, `secrets/console_password` | Random | `/admin` access |
| Backup schedule | `/etc/cron.d/claude-backup` | Sundays 01:30 UTC | At most one week of data lost |
| Backup retention | S3 lifecycle | 56 days | How far back you can restore |
| Summary schedule | `/etc/cron.d/claude-session-summary` | Daily 00:15 UTC | When the CSV is ready |
| Refresh-token validity | Cognito app client | 1 day | How often developers re-enter password and code |
| Instance type | EC2 | `t4g.small` or `t3.small` | Capacity (7.5) |

---

## 9. Why it is built this way

This section tells the design as one story, in the order the setup builds it. Each part ends with the steps it explains.

### 9.1 The starting point

Two teams of three developers each use Claude Code, the CLI and the VS Code extension, on EC2 instances in one AWS account in Mumbai. No AWS Organizations is involved. The office reaches AWS over a site-to-site VPN, and outbound traffic leaves through an existing NAT gateway. The owner asked for the following [mentioned by user]:

| # | Requirement |
|---|---|
| R1–R3 | Claude Sonnet, Opus and Haiku on Bedrock in ap-south-1, through inference profiles, used from VS Code on EC2 |
| R4 | Two teams of three, working in parallel |
| R5 | Cost per team in Cost Explorer |
| R6 | Bedrock called in each developer's name |
| R7 | Enforced per-developer limits: daily, weekly and monthly, alone or combined |
| R8 | Token usage per session, stored on EC2 or S3 |
| R9 | A UI to track and manage limits |
| R10 | Processing outside India is acceptable, as long as logs stay in India |
| R11 | No logging cost. A few cents a month for backups is acceptable |
| R12 | One small server for everything. No high availability |
| R15 | MFA with an authenticator app |
| R16 | Everything in containers, and immutable |
| R17 | Low cost throughout |
| — | Username sign-in, an email for self-service password reset only, one shared Bedrock role, a dedicated gateway EC2 (new or existing, x86_64 or Graviton), and reuse of existing AWS resources where they exist |

Bedrock on its own can't meet R6 and R7. With plain Bedrock, each developer needs their own AWS credentials, and nothing stops a developer once they've spent their share. So something has to sit between Claude Code and Bedrock.

The **Claude apps gateway** fills that place. It's part of the `claude` program and is released with every Claude Code version, so new client features keep working without extra effort. It provides per-developer spending limits in US dollars, per-team model lists, per-developer AWS sessions, and usage forwarding [verified]. LiteLLM was considered and rejected: it has budgets and a web UI, but it has to be kept compatible with each Claude Code release by hand [mentioned by user].

### 9.2 Sign-in with Cognito usernames

The gateway signs people in over OIDC only [verified]. There's no corporate directory to use, so **Amazon Cognito** holds the accounts. Its Essentials plan is free below 10,000 monthly users [verified]. IAM Identity Center was ruled out. A standalone account instance supports OIDC customer-managed applications, but not SAML applications or multi-account permissions [verified: IAM Identity Center user guide, "Organization and account instances"]. Running it behind Cognito would add a second identity system for no gain here [assumed by ai].

People sign in with a **username** [mentioned by user]. Each account also holds a verified work email, used only for password-reset codes. The owner wanted self-service password reset, and Cognito's **Forgot your password?** sends its code only to a verified email or verified phone [verified]. A phone would add SMS cost and setup, so the email was chosen [mentioned by user]. That choice has these consequences:
- Admins create accounts and hand out temporary passwords. Invitations are suppressed (`--message-action SUPPRESS`, [verified]). Admins mark each email as verified when they create the account. Cognito allows this [verified].
- Users reset forgotten passwords themselves. A lost authenticator still needs an admin (`AdminDeleteSoftwareToken`), the operation Cognito's docs name for a lost or reset phone [verified: Cognito TOTP MFA, "Remove the TOTP token"].
- The ID token carries `sub`, `cognito:username` and `cognito:groups` [verified], which is all the gateway needs. The gateway's default scopes include `email` [verified: gateway configuration, `oidc.scopes`]. This setup overrides them with `scopes: [openid, profile]` (step 21), matching the app client's scopes (step 10). CloudTrail names follow `DEV_ID_IN_AWS` either way, because `session_name` is set from `sub` or from `email_claim` [verified].
- The gateway rejects a token only when `email_verified` is explicitly `false` [verified]. Every account is created with `email_verified=true`.

MFA is required and uses an authenticator app (TOTP) only (R15). SMS was left out because it costs money and needs extra setup [verified].

*Explains steps 9–11, and 31.*

### 9.3 Calling Bedrock in each developer's name

The gateway's `upstreams.assume_role` borrows one IAM role, `claude-gateway-bedrock-user`, about once an hour per active developer. It names each session after that developer [verified]. CloudTrail therefore shows `claude-gateway-bedrock-user/<developer>` on every Bedrock call. A developer never assumes a role and never holds AWS credentials. Their Claude Code holds only a gateway session.

The gateway server's own role (`HOST_ROLE_NAME`) may only call `sts:AssumeRole` on that one role, plus write backups. Even if the server were misused, its role can't call Bedrock directly. If STS refuses, the gateway doesn't send the request with the upstream's own credentials. It tries the next upstream, and this setup lists only one, so the request fails [verified: gateway configuration, "Bedrock in another AWS account"].

**What the session is named after.** `session_name` accepts only `email` or `sub` [verified], which is why decision 3 offers two settings:

| Decision 3 | Gateway settings | Shown | Trade-off |
|---|---|---|---|
| `uuid` | `session_name: sub` | Cognito ID | Works [verified]. Needs one lookup to read a name (5.2) |
| `username` | `email_claim: cognito:username`, `session_name: email` | Username | Readable, but relies on the gateway accepting a non-email value in the email field [speculation by ai]. Test T4 checks it |

The gateway can't add the team to the session name: `assume_role` takes only `role_arn`, `external_id` and `session_name` [verified]. One role per team would put the team into the role name, using per-team upstreams with a `groups` list [verified]. The owner chose **one shared role**, because a role per team makes onboarding a team heavier [mentioned by user]. The team still shows in Cost Explorer through the profile tags (9.4).

**The bypass.** The gateway doesn't stop someone who has their own Bedrock credentials [verified]. Step 6 adds an explicit deny to the developer EC2 roles. With that deny in place, the gateway is the only route from developer machines.

*Explains steps 5, 6, 12 and 21, and test T4.*

### 9.4 Team cost and models

Cost Explorer can split Bedrock cost by tag when calls go through **application inference profiles** that carry cost-allocation tags [verified]. So each team gets its own profile for each model, tagged `team` and `app`. Where the account already has a suitable profile, step 4 reuses it and only adds the missing tags. Otherwise it creates `cc-<team>-<model>`. A reused profile must point at the same model and serve only that team, or the cost split and the gateway's prices go wrong. The Bedrock role's permissions are built from the values file, so created and reused profiles are treated the same. The gateway maps each team's model IDs to that team's profiles. Each team's managed policy lists only its own models, so the gateway refuses another team's model [verified].

From ap-south-1, the 5.5 models are offered only through **Global** cross-region routing, which is acceptable under R10 [verified: Bedrock model cards]. Global profiles cost about 10% less than regional ones [verified]. If Haiku must stay in India, Haiku 4.5 has an India profile, `in.anthropic.claude-haiku-4-5-20251001-v1:0`, which keeps processing in Mumbai and Hyderabad [verified]. To use it, add it to `MODELS` and follow section 5.6.

The model name stays inside every gateway model ID, such as `team-a-claude-sonnet-5-5`. An application inference profile ARN has no model name, so the gateway prices those requests from the mapped ID [verified: spend limits, "How requests are priced"]. Anthropic's AWS guide uses the same `<team>-claude-<model>` pattern for team profiles [verified: Claude apps gateway on AWS, "Per team with application inference profiles"]. Step 25 still checks the boot log for pricing warnings. The team and model lists live in the values file, and two scripts read them. Adding a team or a model is therefore a short, repeatable procedure (5.5, 5.6).

*Explains steps 3, 4 and 32, and sections 5.5–5.6.*

### 9.5 Spending limits

The gateway enforces limits on every request, from PostgreSQL. The limits are in US dollars at list prices, with daily, weekly and monthly periods that apply together [verified]. This meets R7. AWS Budgets was rejected because it reports up to a day late and only alerts.

The defaults of $60 a day, $225 a week and $825 a month sit well above Anthropic's benchmark of $13 a day, under $30 for 90% of developers [verified]. They also allow for this team's own heavier past use [mentioned by user]. With `fail_closed_on_error: true`, a database outage blocks requests rather than letting spending go uncounted [verified].

*Explains steps 21, 24 and 26.*

### 9.6 Choosing the gateway server

One small EC2 instance runs everything (R12). Bedrock does the heavy work, and the gateway only forwards requests [assumed by ai].

**New or existing instance.**

| | New instance (step 12, Option A) | Existing dedicated instance (step 12, Option B) |
|---|---|---|
| Effort | A few commands (step 12, Option A) | A few changes to an instance you already run (step 12, Option B) |
| Control | The guide sets every option: AMI, disk encryption, hop limit, CPU credits | You keep your AMI and disk. The guide changes the hop limit, security groups and role |
| Role | `claude-gateway-host`, created for it | `claude-gateway-host`, or your existing role with the gateway's permissions added (step 5.1) |
| Requirement | None | Amazon Linux 2023, at least 2 GB of memory, 10 GB of free disk, the NAT subnet, and nothing else running on it |
| Risk | None | Any other software on it would break once the hop limit is 1. That's why it must be dedicated |

**Processor type.**

| | Graviton (`arm64`, `t4g.small`) | x86_64 (`t3.small`, `t3a.small`) |
|---|---|---|
| Price (Mumbai, Linux on-demand) | `t4g.small` $0.0112 an hour [verified: AWS price list] | `t3.small` $0.0224, `t3a.small` $0.0123 an hour [verified: AWS price list]. AWS says T4g gives up to 40% better price performance than T3 [verified: EC2 T4g page] |
| `claude` program | `linux-arm64` build published [verified] | `linux-x64` build published [verified] |
| Container images | Debian, PostgreSQL, Caddy, the collector and Python publish arm64 builds [verified: docker-library official images; Docker Hub tags for the collector] | All of them publish x86_64 builds [verified, same sources] |
| Fits when | Default choice | The organization standardizes on x86, or the existing instance is x86 |

Both burstable types run in `standard` credit mode, so a busy period slows the server down instead of adding charges. Section 7.5 shows when to move up a size.

*Explains steps 12–14.*

### 9.7 Containers and the instance role

Everything runs in Docker containers with read-only file systems, no Linux capabilities, `no-new-privileges`, non-root users where possible, and images pinned by digest (R16). Docker Compose with a systemd unit starts them at boot. ECS was rejected. AWS says tasks on the EC2 launch type don't get credential isolation from each other [verified: ECS task IAM roles]. It would also cost the same and add more parts [assumed by ai].

**Only the gateway may use the instance role.** The instance metadata service hands the role's credentials to anything that can reach it. AWS AMIs that require IMDSv2 default to a **hop limit of 2**, which AWS recommends for container hosts [verified]. At that setting, every container could fetch the credentials. This setup sets the hop limit to **1**. AWS says that going to a container counts as an extra network hop, so at hop limit 1 a container's token request "might not receive a response" [verified: EC2, "Instance metadata access considerations"]. Test T7 proves it does get no response here. The gateway runs on the host network, which adds no hop, so it still gets the credentials [assumed by ai: host networking shares the server's network stack].

That's why no iptables rule is needed: the hop limit does the blocking, and test T7 proves it. The same holds on x86_64 and Graviton. An extra iptables rule would only matter on a server shared with other container workloads. This server is dedicated [mentioned by user].

*Explains steps 12, 18–19, 24 and 25, and tests T7 and T14.*

### 9.8 HTTPS with a private certificate

The gateway must be reachable over `https://` from developer machines and browsers [verified: Claude apps gateway, "Prerequisites"], and Claude Code checks that the gateway's address is private [verified: gateway deploy, "Troubleshooting"]. A public certificate can't name a private IP, so step 16 creates a small private CA. The certificate covers both the IP and `claude-gw.internal`, so a later switch to a hosts-file name needs no new certificate (5.9). Developers confirm the certificate fingerprint at first sign-in [verified].

Caddy terminates HTTPS. It uses no redirects, because Claude Code doesn't follow redirects on the sign-in endpoints [verified: gateway deploy]. It passes answers through as they arrive, with a one-hour read timeout. Anthropic's guidance is a proxy idle timeout longer than the gateway's keep-alive [verified]. The Caddy settings themselves are this guide's choice [assumed by ai]. An ALB, a Route 53 Resolver endpoint and a Bedrock VPC endpoint were all left out for cost (R17).

*Explains steps 16, 22, 29 and 30.*

### 9.9 Usage data and backups

R8 asks for tokens per session, and R11 asks for no logging cost. Claude Code already reports `claude_code.token.usage` with the session ID, model and token type [verified]. The gateway forwards it to a collector on the same server. Each `telemetry.forward_to` destination is set with `url:` and must use `https://`. The one exception is a collector on the gateway's own loopback, which needs `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` in the gateway's environment [verified: gateway configuration, `telemetry`]. The gateway runs on the host network, so the collector, published on `127.0.0.1:4318`, is on the gateway's own loopback. That avoids running a second TLS certificate for the collector [assumed by ai: host networking shares the server's loopback]. The collector writes the data to a local file, and a daily job turns that file into a CSV. Reporting every 5 minutes keeps the file small (open question V6).

These are turned off: Bedrock invocation logs, which cost money and store prompts; the CUR caller-identity export; CloudWatch Logs; CloudTrail trails, since Event history is free; and ECR, since images are built on the server. Container logs stay on the server, capped at 100 MB each.

A weekly `pg_dump` goes to S3 in Mumbai through a free S3 gateway endpoint [verified], and is deleted after 56 days. S3 Standard in Mumbai costs $0.025 per GB-month [verified: AWS price list], so a few hundred MB of backups costs under $0.01 a month (R11, option B).

*Explains steps 7, 23, 27 and 28.*

### 9.10 What it costs

| Item | Cost |
|---|---|
| `t4g.small` or `t3.small`, with a 20 GB gp3 disk | Standard EC2 prices. Mumbai prices weren't checked (open question V10) |
| Cognito, about 8 users | $0 on Essentials [verified] |
| CloudTrail Event history, Cost Explorer console | $0 [verified: CloudTrail and Cost Explorer user guides]. STS has no published charge [assumed by ai] |
| NAT traffic, about 5 GB a month | About $0.28 a month at $0.056 per GB in Mumbai [verified: AWS price list]. The existing NAT gateway's own hourly charge isn't added by this setup |
| S3 backups | Under $0.01 a month [verified: $0.025 per GB-month] |
| Bedrock | Usage-based. At list prices per million tokens: Opus 5.5 $4 in / $20 out, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 / $0.50 for prompts up to 100k tokens [verified: Anthropic pricing page] |

### 9.11 What developers lose through the gateway, and what it costs

Sending Claude Code through the gateway to Bedrock keeps the main features: prompt caching, the 1M context window, MCP tool search and auto mode.

- **Prompt caching.** The gateway forwards `cache_control` markers to every upstream [verified: gateway "Availability and limitations"].
- **The `anthropic-beta` header.** Bedrock ignores the header, so the gateway moves its values into the request body's `anthropic_beta` field. No beta header is stripped [verified, same page].
- **MCP tool search.** It is on by default behind a gateway. If an upstream rejects it, Claude Code (v2.1.305 or later) retries with every tool loaded up front [verified: Claude Code MCP doc, "Tool search through an LLM gateway"].
- **Model IDs.** IDs such as `team-a-claude-sonnet-5-5` contain a model name Claude Code knows, so they resolve to that model, with its context window and features [verified: model-config doc]. If Claude Code ever shows `Model "..." isn't recognized` at startup, that rule didn't match, and the same page explains how to correct it.

What gateway sessions lose:

| Lost | Also missing on direct Bedrock? | Cost effect |
|---|---|---|
| WebSearch [verified] | Yes [verified: Claude Code Bedrock doc] | None |
| Remote Control, `/design-sync`, `/design-login`, `/import` and other features that need feature flags [verified] | Probably [assumed by ai] | None |
| First-party-only optimizations: global cache scope and token-efficient tools [verified] | Probably. The docs describe them as first-party only, but don't discuss direct Bedrock [assumed by ai] | Some extra tokens. Anthropic doesn't publish a size |
| Context management, which removes old tool results from the conversation | Yes. In gateway sessions, Claude Code sends only the beta values Bedrock accepts [verified: LLM gateway protocol, behavior table]. Context-management requests are a common cause of `400` errors on Bedrock, and Claude Code v2.1.304 or later retries without them [verified: LLM gateway protocol, "Beta header and body field pairs"] | Old tool output stays until Claude Code auto-compacts, at about 967K tokens on 1M-window models [verified]. It's re-sent mostly as cache reads |
| The cache surviving an effort-level change | It's kept only with an API key or a subscription [verified: prompt-caching doc] | The turn after an effort change is billed as uncached input |

**Where real cost spikes come from.** Each of these turns cheap cache reads ($0.10 per million tokens on Sonnet 5.5) into full-price input ($2) or cache writes (about $2.50) [verified: pricing]. None of them comes from the gateway itself.

1. **Changing the model or effort level mid-session.** Each model has its own cache, and through the gateway an effort change also discards the cache [verified: prompt-caching doc].
2. **Global routing.** A cache entry lives on the server that wrote it, and a request served by a different server, such as one in another Region, writes a new entry instead of reading one. AWS says cross-Region routing may increase cache writes at times of high demand [verified: Bedrock prompt caching, "Explicit Prompt Caching" and "Prompt Caching with Cross-region Inference"]. The India-only Haiku 4.5 profile (9.4) avoids it for Haiku.
3. **Changing the start of the prompt.** Changing the set of loaded MCP tools invalidates the cache for the rest of the conversation. A Claude Code upgrade takes effect at the next launch, which starts without cache [verified: prompt-caching doc]. Editing `CLAUDE.md` mid-session doesn't, because it's read at session start [verified: prompt-caching doc].
4. **Pauses longer than 5 minutes.** The default cache lifetime is 5 minutes in gateway sessions [verified]. The 1-hour lifetime (`promptCacheTtl` in a gateway policy) keeps the cache through longer pauses, but charges a higher write rate.

Test T17 checks caching, and the spending limits (section 5.3) cap the damage from any of these.

Still unconfirmed:
- Whether Bedrock rejects mid-conversation `role: "system"` entries on the 5.5 models. If it does, Claude Code retries once and moves that text into user messages, which costs one rejected request and a few cache misses per conversation [verified: retry behavior; whether Bedrock rejects them is unknown].
- Whether a request Bedrock rejects at validation is billed. AWS bills by tokens processed [verified: AWS Bedrock cost-management blog], but no page states that a 400 is free.

### 9.12 What was left out, and why

| Option | Reason |
|---|---|
| LiteLLM | Has to be kept compatible with each Claude Code release |
| Installing directly on the OS, without containers | R16 |
| ECS on EC2 | No credential isolation between tasks [verified: ECS task IAM roles]. Same cost, more parts [assumed by ai] |
| ALB, Route 53 Resolver endpoint, Bedrock VPC endpoint | Cost (R17) |
| IAM Identity Center behind Cognito | A standalone account instance lacks SAML applications and multi-account permissions [verified], and adds a second identity system [assumed by ai] |
| Bedrock invocation logs, CloudWatch Logs, CUR export | Cost (R11). Invocation logs also store prompts |
| One Bedrock role per team | Heavier team onboarding [mentioned by user] |
| An iptables rule blocking metadata access | Not needed on a dedicated server with hop limit 1 (9.7) |
| Email-based sign-in | The owner asked for usernames [mentioned by user] |

### 9.13 Open questions

These couldn't be confirmed in advance. [Section 4.1](#41-confirm-the-open-questions) gives each one its test, expected output, pass condition and fallback, plus a record table. V8 is an account action, covered by step 3. V13 is resolved.

| ID | Question | Checked in | If the answer is no |
|---|---|---|---|
| V1 | Do Cognito and Claude Code accept a plain IP as the gateway address? | Step 10, test T1 | Use `claude-gw.internal` (5.9) |
| V2 | Does `groups_claim: cognito:groups` work? | Mostly resolved: Cognito's ID token carries `cognito:groups` as an array [verified: Cognito ID token], and `groups_claim` accepts a flat key [verified: gateway configuration, `oidc`]. Test T3 confirms it end to end | Pre-token-generation Lambda (6.2) |
| V3 | Is the Haiku 5.5 global profile called `global.anthropic.claude-haiku-5-5`? | Step 3 | Use the name step 3 shows |
| V4 | Do Bedrock invoke calls appear in CloudTrail Event history? | Test T4 | Use CloudWatch Bedrock metrics |
| V5 | Does the pinned version have a build for the server's processor type? | Step 19 | Pick another version |
| V6 | Is `OTEL_METRIC_EXPORT_INTERVAL` honored? | Test T8 | Accept the default interval |
| V7 | Does the VS Code extension use the gateway sign-in? | Step 31 | Sign in from VS Code's terminal |
| V8 | Has the Anthropic use-case form been submitted? | Step 3 | Submit it |
| V9 | Are the Bedrock quotas enough? | Step 3, section 7.6 | Request an increase |
| V10 | What does Bedrock charge in Mumbai? | Section 7.2 | Set `pricing.multiplier` |
| V11 | Do metrics arrive once developers accept the settings? | Test T8 | Section 6.4 |
| V12 | Does the `username` setting (decision 3) work? | Test T4 | Switch to `uuid` (5.9) |
| V13 | Does the `email` claim matter? | — | Resolved: with `openid profile`, Cognito's ID token already includes `email` and `email_verified`, because `profile` covers every attribute the app client can read [verified: Cognito, "About scopes"]. The gateway rejects a token only when `email_verified` is `false`, and every account sets it to `true` |
| V14 | Does Bedrock accept mid-conversation `role: "system"` entries on the 5.5 models? | Gateway log during T17: a `400` naming `system`, followed by a successful retry | Nothing to fix: Claude Code moves the text into user messages [verified]. Expect a few extra cache misses per conversation |
| V15 | Is a request Bedrock rejects with a `400` free? | Compare Cost Explorer with the gateway's figures (7.2) | The cost is limited to the rare retries in 9.11 |
| V16 | Do the `haiku` and `opus` aliases in subagent files pass a team's `availableModels`, which lists full IDs rather than families? The docs say an alias can't be redirected outside the list, and ours resolves inside it, but no doc says this case is allowed | Test T18, steps 2–3 | Use full team IDs in subagent files (T18) |
| V17 | Does `opusplan` switch to the team's Opus ID in gateway sessions? The docs describe the Anthropic API and providers with their own model IDs, but not gateway sessions | Test T18, step 4 | Use an Opus subagent for planning instead |
| V18 | Does the `/model` picker list custom team IDs such as `team-a-claude-sonnet-5-5`? | Test T3 | Add a `modelPicker` lineup to each team policy. Model access isn't affected |

Not yet confirmed, but with a clear error message if wrong:
- The `copyFrom=` form in step 4.
- The `arn:aws:bedrock:::` resource form in step 5.
- The exact key names under `models`, `managed` and `telemetry` in step 21.
- The collector's rotation options and file layout.
- The Postgres `cap_add` list.
- Secret file ownership inside containers.
- The managed-settings path `/etc/claude-code/managed-settings.json`.
- The field names in limit replies.
- The changes needed to the admin console sample.

### 9.14 Sources

- Claude apps gateway: [overview](https://code.claude.com/docs/en/claude-apps-gateway), [configuration](https://code.claude.com/docs/en/claude-apps-gateway-config), [spend limits](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits), [deploy](https://code.claude.com/docs/en/claude-apps-gateway-deploy), [on AWS](https://code.claude.com/docs/en/claude-apps-gateway-on-aws)
- Claude Code: [setup, versions and binary integrity](https://code.claude.com/docs/en/setup), [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock), [monitoring](https://code.claude.com/docs/en/monitoring-usage), [network](https://code.claude.com/docs/en/network-config), [costs](https://code.claude.com/docs/en/costs), and the installer `https://downloads.claude.ai/claude-code-releases/bootstrap.sh`
- Amazon Bedrock: model cards, [inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html), [cost allocation with application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html), cross-Region inference, prompt caching, CloudWatch monitoring
- Amazon Cognito: [AdminCreateUser](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminCreateUser.html), [RecoveryOptionType](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_RecoveryOptionType.html), [ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html), MFA, feature plans, [pricing](https://aws.amazon.com/cognito/pricing/)
- Amazon EC2: [IMDS options for new instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-new-instances.html), [instance metadata access considerations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instancedata-data-retrieval.html)
- Amazon ECS: task IAM roles and security guidance
- AWS samples: [usage governance with Claude apps gateway](https://github.com/aws-samples/sample-claude-code-amazon-bedrock-usage-governance-with-claude-apps-gateway), [Claude apps gateway on AWS](https://github.com/aws-samples/sample-claude-apps-gateway-on-aws)
- Anthropic pricing: platform.claude.com pricing page
