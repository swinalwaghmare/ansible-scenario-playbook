**Problem 3: Organizing a 3-tier app with groups and `group_vars`.** Problems 1 and 2 targeted one flat group. A real app has tiers with different roles and settings, and this problem is how Ansible keeps that tidy.

## WHY it works

- **Groups per tier.** `[web]`, `[app]` and `[db]` let you target a tier by name (`hosts: db`) instead of listing IPs.
- **`[production:children]`.** The `:children` suffix means "this group is made of other **groups**," not hosts. So `production` = web + app + db, and one target (`production`) means the whole stack. The same pattern lets you add `[staging:children]` later.
- **`group_vars/<groupname>.yml`.** Ansible auto-loads a file whose name matches a group and applies its variables to every host in that group. You never `include` it. This keeps settings (ports, users, environment names) out of playbooks and out of the inventory.

Variable precedence you should know (higher wins):
1. `-e` extra vars on the command line
2. `host_vars/<host>.yml`
3. A **child** group's vars beat a **parent** group's vars (`web` beats `production`)
4. `group_vars/all.yml` is the lowest, the default for everyone

Your example's IPs (`10.0.1.10` and so on) are placeholders. Your default VPC uses `172.31.x.x`, so you'll use your real private IPs.

## The solution, piece by piece

```
inventory.ini        -> who exists and how they're grouped
group_vars/web.yml   -> settings for the web tier   (http_port: 80)
group_vars/db.yml    -> settings for the db tier    (db_port: 5432)
```

Anything in `group_vars/` is plain YAML (`key: value`), not INI. The file name must equal the group name exactly.

## The lab (on EC2, same style as before)

The 3-tier layout needs four instances. You already have `ansible-control`, `web1` and `web2`, so you only add one:

| Instance | Role |
|---|---|
| `ansible-control` | Control node (unchanged) |
| `web1` | Web tier (unchanged) |
| `web2` | **Reuse it as `app1`** (retag only) |
| `db1` | **New**, the db tier |

### Step 1: Add db1 and retag web2 (run in WSL2)

```bash
export AWS_DEFAULT_REGION=ap-south-1
KEY=ansible-lab-key
SG=$(aws ec2 describe-security-groups --group-names ansible-lab-sg --query 'SecurityGroups[0].GroupId' --output text)
AMI=$(aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text)

# new db instance (same Project tag, so the old teardown still catches it)
aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --key-name $KEY \
  --security-group-ids "$SG" --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=db1},{Key=Project,Value=ansible-lab}]' \
  --query 'Instances[0].InstanceId' --output text

# retag web2 as app1
WEB2=$(aws ec2 describe-instances --filters Name=tag:Name,Values=web2 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
aws ec2 create-tags --resources "$WEB2" --tags Key=Name,Value=app1

aws ec2 wait instance-running --filters Name=tag:Name,Values=db1
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=ansible-lab Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,PublicIpAddress,PrivateIpAddress]' \
  --output table
```

**Cost note:** four `t3.micro` instances now. Stop or terminate them when you're done.

### Step 2: Create the lab folder on the control node

```bash
ssh -i ~/.ssh/ansible-lab-key.pem ubuntu@<CONTROL_PUBLIC_IP>
mkdir -p ~/problem-03-groupvars/lab && cd ~/problem-03-groupvars/lab
cp ~/problem-01-inventory/lab/ansible.cfg .
```

### Step 3: Build the lab with a deliberate mistake

**lab.sh** (usage: `./lab.sh <web1_ip> <app1_ip> <db1_ip>`, all private IPs):
```bash
#!/usr/bin/env bash
mkdir -p group_vars

cat > inventory.ini <<EOF
[web]
web1 ansible_host=$1

[app]
app1 ansible_host=$2

[db]
db1 ansible_host=$3

[production:children]
web
app
db
EOF

# connection settings for EVERY host (replaces the old [web:vars])
cat > group_vars/all.yml <<'EOF'
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/ansible-lab-key.pem
EOF

echo "env: production"  > group_vars/production.yml
echo "app_port: 8080"   > group_vars/app.yml
echo "db_port: 5432"    > group_vars/db.yml
echo "http_port: 80"    > group_vars/webs.yml    # <-- the bug: group is "web", not "webs"
echo "lab ready"
```

**tier-info.yml** (writes a file per host so you can prove which variables each host received):
```yaml
- name: Web tier
  hosts: web
  tasks:
    - name: Write web tier info
      copy:
        dest: /tmp/tier-info.txt
        content: "tier=web host={{ inventory_hostname }} port={{ http_port }} env={{ env }}\n"

- name: App tier
  hosts: app
  tasks:
    - name: Write app tier info
      copy:
        dest: /tmp/tier-info.txt
        content: "tier=app host={{ inventory_hostname }} port={{ app_port }} env={{ env }}\n"

- name: DB tier
  hosts: db
  tasks:
    - name: Write db tier info
      copy:
        dest: /tmp/tier-info.txt
        content: "tier=db host={{ inventory_hostname }} port={{ db_port }} env={{ env }}\n"
```

```bash
chmod +x lab.sh && ./lab.sh 172.31.a.a 172.31.b.b 172.31.c.c    # web1, app1, db1
ansible production -i inventory.ini -m ping
ansible-playbook -i inventory.ini tier-info.yml
```

**Expected symptom:** the ping works on all three. In the playbook, the **web tier fails** with `'http_port' is undefined` (and `ok`/`changed` for app and db). The `webs.yml` file is never loaded because no group is named `webs`, so the web hosts never receive `http_port`.

Find it without guessing:
```bash
ansible-inventory -i inventory.ini --host web1     # no http_port in the output
ls group_vars
```

**Fix:**
```bash
mv group_vars/webs.yml group_vars/web.yml
ansible-playbook -i inventory.ini tier-info.yml
```

All three plays now succeed. Verify:
```bash
ansible production -i inventory.ini -a "cat /tmp/tier-info.txt"
```
Each host should print its own tier, port and `env=production`. Note that `env` came from the **parent** group, so every child inherited it.

### Experiments

| Experiment | Expected result |
|---|---|
| `ansible-inventory -i inventory.ini --graph` | A tree showing `@production` containing `@web`, `@app` and `@db` |
| `ansible-inventory -i inventory.ini --host db1` | All merged vars for db1: `db_port`, `env`, `ansible_user`... |
| `ansible 'web:db' -i inventory.ini -m ping` | Pings web1 and db1 only (`:` means union) |
| `ansible 'production:!db' -i inventory.ini -m ping` | Everything except db (`:!` means exclude) |
| Add `http_port: 8000` to `group_vars/production.yml`, re-run | web1 still shows 80. The child group (`web`) beats the parent. |
| Delete `http_port` from `web.yml`, re-run | web1 now shows 8000, inherited from the parent |
| Create `host_vars/web1.yml` containing `http_port: 8081`, re-run | web1 shows 8081. Host beats group. |
| `ansible-playbook -i inventory.ini tier-info.yml -e http_port=9999` | web1 shows 9999. `-e` beats everything. |
| `ansible all -i inventory.ini -m debug -a "var=group_names"` | Each host lists its groups, e.g. `web1: ["web", "production"]` |

## Gotchas

1. **The file name must exactly match the group name**, including case. A mismatch fails silently, which is why it shows up as "undefined variable" later.
2. **`group_vars/` must sit next to the inventory file or the playbook.** Running from a different directory can make Ansible miss it.
3. **`:children` lists groups, `:vars` sets variables.** Mixing them up gives confusing "host not found" or empty-group warnings.
4. **`group_vars` files are YAML.** `http_port=80` (INI style) is wrong. Use `http_port: 80`.
5. **Don't define the same variable in `[group:vars]` and in `group_vars/`.** Pick one place. Files scale better.
6. **Real 3-tier security.** Production would let only the web tier reach app and only the app tier reach db (security group rules referencing other security groups). Your single lab SG is simplified, so treat that as a design note, not something this problem builds.

## Interview question

**"How do you manage different settings for web, app and db servers, and for production vs staging?"** The outline is groups per tier, a parent group per environment with `:children`, and variables in `group_vars/<group>.yml` instead of in playbooks. Add the precedence rule (host over child group over parent over `all`). Write your own 30-second version first.

## NOTES.md template

```markdown
# Problem 3: 3-tier inventory and group_vars
## Scenario
## Core concept (groups, :children, group_vars, precedence)
## Files and commands I used and why
## What broke (webs.yml typo) and how I found it (ansible-inventory --host)
## Gotchas
## Interview answer (30 seconds)
```

## Teardown

The same teardown script from Problem 1 works. `db1` carries the `Project=ansible-lab` tag, so it is included.

## Hand-off

Run the lab and paste:
1. The error from the first `tier-info.yml` run (with the typo)
2. The output of `ansible production -i inventory.ini -a "cat /tmp/tier-info.txt"` after the fix
3. What you saw in the `-e http_port=9999` experiment

I'll check the end state, confirm the precedence results, and give you Problem 4.