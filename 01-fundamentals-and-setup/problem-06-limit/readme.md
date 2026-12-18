**Problem 4: Run a playbook on a subset with `--limit`.** The playbook stays unchanged. `--limit` narrows the hosts it touches for this one run, which is how you deploy to one server, or to staging only, without editing YAML.

## WHY it works

- A playbook's `hosts:` line says who it *can* run on. `--limit` (short form `-l`) says who it *should* run on right now. It can only **narrow**, never widen.
- The pattern language is the same one you used in Problem 3:

| Pattern | Meaning |
|---|---|
| `web1` | One host |
| `web:db` | Union: web **or** db (`,` also works) |
| `web:&staging` | Intersection: in web **and** in staging |
| `!db` or `all:!db` | Exclusion: everything except db |

Hosts can belong to several groups at once, so the same server can be in both `web` and `production`. That overlap makes `:&` useful and makes a wrong pattern dangerous.

## The solution, line by line

```bash
ansible-playbook site.yml --limit web1
ansible-playbook site.yml --limit "web:&staging"
ansible-playbook site.yml --limit "!db"
```

| Part | Meaning |
|---|---|
| `--limit web1` | Run on `web1` only |
| `--limit "web:&staging"` | Run on hosts that are in **both** groups |
| `--limit "!db"` | Run on everyone except the `db` group |

One correction to your example: in an interactive bash shell, `"!db"` in **double quotes** triggers history expansion and can fail with `bash: !db: event not found`. Use **single quotes**: `'!db'`.

## The lab (on EC2, same style)

You reuse the same four instances. Only the grouping changes, and `app1` becomes a second web server.

| Instance | Inventory name | Groups |
|---|---|---|
| `ansible-control` | (control node) | none |
| `web1` | `web1` | `web`, `production` |
| `app1`, retagged | `web2` | `web`, `staging` |
| `db1` | `db1` | `db`, `production` |

### Step 1: Retag app1 as web2 (run in WSL2)

```bash
export AWS_DEFAULT_REGION=ap-south-1
APP1=$(aws ec2 describe-instances --filters Name=tag:Name,Values=app1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
aws ec2 create-tags --resources "$APP1" --tags Key=Name,Value=web2
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=ansible-lab Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,PublicIpAddress,PrivateIpAddress]' \
  --output table
```

If you already tore the lab down, rerun `aws-lab-up.sh` from Problem 1 for the control node and two web nodes, plus the `db1` launch command from Problem 3.

### Step 2: Create the folder on the control node

```bash
ssh -i ~/.ssh/ansible-lab-key.pem ubuntu@<CONTROL_PUBLIC_IP>
mkdir -p ~/problem-04-limit/lab && cd ~/problem-04-limit/lab
cp ~/problem-01-inventory/lab/ansible.cfg .
```

**lab.sh** (usage: `./lab.sh <web1_ip> <web2_ip> <db1_ip>`, private IPs):
```bash
#!/usr/bin/env bash
mkdir -p group_vars

cat > inventory.ini <<EOF
[web]
web1 ansible_host=$1
web2 ansible_host=$2

[db]
db1 ansible_host=$3

[production]
web1
db1

[staging]
web2
EOF

cat > group_vars/all.yml <<'EOF'
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/ansible-lab-key.pem
EOF
echo "lab ready"
```

**site.yml** appends a line to a log on every host it touches, so you can see afterwards where it ran:
```yaml
- name: Record that site.yml ran
  hosts: all
  tasks:
    - name: Append a log line
      shell: echo "$(date +%T) ran on {{ inventory_hostname }}" >> /tmp/site-runs.log
```

```bash
chmod +x lab.sh && ./lab.sh 172.31.a.a 172.31.b.b 172.31.c.c    # web1, web2, db1
ansible-inventory -i inventory.ini --graph
```

Two helper commands you'll reuse. Reset the logs, and check which hosts ran:
```bash
ansible all -i inventory.ini -o -m shell -a "rm -f /tmp/site-runs.log"
ansible all -i inventory.ini -o -m shell -a "ls /tmp/site-runs.log 2>/dev/null || echo NOT-RUN"
```

### Step 3: Reproduce the mistake

**Scenario:** you're told "deploy to staging web only." Someone uses a colon without the ampersand.

First preview, without running anything:
```bash
ansible-playbook -i inventory.ini site.yml --limit 'web:staging' --list-hosts
```

**Expected symptom:** both `web1` and `web2` are listed. `web:staging` is a **union** (web hosts plus staging hosts), and `web1` is production. Now run it for real and check the damage:
```bash
ansible-playbook -i inventory.ini site.yml --limit 'web:staging'
ansible all -i inventory.ini -o -m shell -a "ls /tmp/site-runs.log 2>/dev/null || echo NOT-RUN"
```

`web1` and `web2` show the log file, `db1` shows `NOT-RUN`. A production host was touched by mistake.

**Fix:** use the intersection, and preview first.
```bash
ansible all -i inventory.ini -o -m shell -a "rm -f /tmp/site-runs.log"
ansible-playbook -i inventory.ini site.yml --limit 'web:&staging' --list-hosts    # only web2
ansible-playbook -i inventory.ini site.yml --limit 'web:&staging'
ansible all -i inventory.ini -o -m shell -a "ls /tmp/site-runs.log 2>/dev/null || echo NOT-RUN"
```

Now only `web2` has the log.

### Experiments (reset the logs between runs)

| Experiment | Expected result |
|---|---|
| `--limit web1` | Only web1 |
| `-l 'web1,db1'` | Those two hosts |
| `--limit '!db'` | web1 and web2 |
| `--limit "!db"` (double quotes, interactive shell) | Likely `bash: !db: event not found`. Use single quotes. |
| `--limit '!staging'` | web1 and db1 (everything not in staging) |
| `--limit 'production:&web'` | web1 only |
| `--limit 'web*'` | Wildcard match: web1 and web2 |
| `--limit web3` | Error: the limit leaves **no hosts to target** |
| Change `hosts: all` to `hosts: web` in site.yml, then `--limit db1` | No hosts matched. `--limit` can't widen past the playbook's `hosts:`. |
| Put `web1` and `db1` in `hosts.txt`, one per line, then `--limit @hosts.txt` | Runs on exactly those hosts |

## Gotchas

1. **Always preview with `--list-hosts` before a risky run.** It costs one second and shows exactly who would be touched.
2. **Quote your patterns.** `!`, `&` and `*` all mean something to the shell. Single quotes are safest.
3. **`:` and `:&` are different.** Union gives you more hosts than you meant, intersection gives you fewer. When the target is "only X", check that the preview matches.
4. **Overlapping groups are normal.** A host can be in `web`, `production` and more, so a limit by group can pull in hosts from other tiers or environments.
5. **A limit never expands a playbook.** If the playbook says `hosts: web`, no limit can reach `db1`.
6. **A typo gives an error, not a silent success.** That is good. A *valid* but wrong pattern is the dangerous case, which is why the preview matters.

## Interview question

**"How do you run a playbook on one server, or only on staging, without editing it?"** The model answer is `--limit` with a host or group pattern, using `:&` to intersect groups and `!` to exclude. Preview the result with `--list-hosts`. Write your own 30-second version first.

## NOTES.md template

```markdown
# Problem 4: --limit and host patterns
## Scenario
## Core concept (patterns: union, intersection, exclusion)
## Commands I used and why
## What went wrong (web:staging vs web:&staging) and how I caught it (--list-hosts)
## Gotchas (quoting, overlapping groups, limit only narrows)
## Interview answer (30 seconds)
```

## Teardown

The same teardown script from Problem 1 works for all four instances, which carry the `Project=ansible-lab` tag.

## Hand-off

Run the lab and paste:
1. The `--list-hosts` output for `'web:staging'`
2. The log check after the wrong run, and again after the correct `'web:&staging'` run
3. What happened with `--limit '!db'`

I'll check that the end state is correct, explain each result, and give you Problem 5.