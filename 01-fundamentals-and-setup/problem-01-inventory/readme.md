**Problem 1: Ansible inventory and ad-hoc commands.** This tests whether you can tell Ansible which machines to manage and run a quick command on them without writing a playbook.

## WHY it works

Ansible is **agentless**. Nothing is installed on the servers. Your machine (the *control node*) reads an **inventory**, which is just a list of hosts. It then opens SSH to each one, runs the work, and disconnects.

- **Inventory** answers "which machines?" Hosts go in `[groups]`, so `web` means "every host under `[web]`".
- **`[web:vars]`** sets variables for the whole group. `ansible_user=ubuntu` means "SSH in as `ubuntu`" for every host in `web`.
- **Ad-hoc command** means one module run from the command line, with no playbook.

Despite its name, `-m ping` is **not ICMP ping**. It logs in over SSH, checks Python works on the target, and replies `pong`. So a green ping proves that SSH, auth and Python all work.

## The solution, line by line

```bash
ansible web -i inventory.ini -m ping
ansible web -i inventory.ini -a "uptime"
```

| Part | Meaning |
|---|---|
| `web` | The **pattern**: which group (or host) to target. `all` means everything. |
| `-i inventory.ini` | Which inventory file to read. |
| `-m ping` | Run the `ping` module. |
| `-a "uptime"` | Pass arguments to a module. With no `-m`, the module defaults to `command`, so this runs `uptime` on each host. |

The hosts `web1.example.com` and `web2.example.com` are placeholders. They won't resolve, so the lab below uses machines you actually have.

## The lab (WSL2, no cloud needed)

This is plain SSH, so no EKS is needed. Everything runs in WSL2.

**Setup.** Keep the repo inside the WSL filesystem (`~/...`), not `/mnt/c/...`. Ansible ignores `ansible.cfg` in world-writable folders, and `/mnt/c` is one.

```bash
mkdir -p ~/devops-scenarios/ansible/problem-01-inventory/lab
cd ~/devops-scenarios/ansible/problem-01-inventory/lab
sudo apt update && sudo apt install -y ansible    # or: pipx install ansible-core
ansible --version
```

**lab.sh** rebuilds the starting state, including a deliberately broken host:

```bash
#!/usr/bin/env bash
cat > inventory.ini <<'EOF'
[web]
local1 ansible_host=127.0.0.1 ansible_connection=local
ghost1 ansible_host=10.255.255.1

[web:vars]
ansible_user=ubuntu
EOF
echo "inventory.ini created"
```

```bash
chmod +x lab.sh && ./lab.sh
ansible web -i inventory.ini -m ping
```

**Expected symptom:** `local1` returns `SUCCESS` with `"ping": "pong"`. `ghost1` returns `UNREACHABLE!` after a timeout, because nothing answers at that IP. Ansible keeps going and reports each host separately.

**Fix:** to make Ansible skip the dead host, remove `ghost1` from the file or run `ansible local1 -i inventory.ini -m ping`.

### Experiments

| Experiment | Expected result |
|---|---|
| `ansible web -i inventory.ini -a "uptime"` | `local1` prints uptime, `ghost1` is UNREACHABLE |
| `ansible local1 -i inventory.ini -m ping` | Targets only that one host |
| `ansible all -i inventory.ini --list-hosts` | Lists the hosts without connecting to them |
| `ansible web -i inventory.ini -a "echo hi \| tr a-z A-Z"` | Prints `hi \| tr a-z A-Z` literally. The `command` module has no pipes. |
| Same command with `-m shell -a "echo hi \| tr a-z A-Z"` | Prints `HI`. The `shell` module runs through a shell. |
| `ansible-inventory -i inventory.ini --graph` | Shows the group-to-host tree |

## Gotchas

1. **`-a` runs without a shell by default.** Pipes, `&&`, `>` and `$VAR` don't work unless you add `-m shell`.
2. **`ping` can fail even when the server is up.** The usual causes are the wrong user, the wrong key, or no Python on the target.
3. **Host key prompts.** The first SSH to a new host asks "Are you sure?", which can hang or fail automation. Accept the key manually first, and only in labs consider `ANSIBLE_HOST_KEY_CHECKING=False`.
4. **Windows.** Ansible's control node doesn't run on native Windows. Use WSL2, and make sure your inventory files use LF line endings, not CRLF.

## Interview question

**"What is an inventory, and how do you run a command on a group without writing a playbook?"** A model answer is in the notes template below. Try writing your own version first.

## NOTES.md template

Save it as `problem-01-inventory/NOTES.md`:

```markdown
# Problem 1: Inventory and ad-hoc commands
## Scenario
## Core concept
## Commands / config I used and why
## What broke and what the error looked like
## Gotchas
## Interview answer (30 seconds)
```

## Hand-off

Run the lab and paste:
1. The output of `ansible web -i inventory.ini -m ping`
2. The output of the `-m shell` pipe experiment

I'll tell you whether the end state is correct, explain what each line of output means, and then give you Problem 2.

Here is Problem 1 rebuilt for EC2. The concept and the two commands stay the same.

## Lab layout

You'll launch three Ubuntu EC2 instances in your default VPC:

| Instance | Role |
|---|---|
| `ansible-control` | Control node. You SSH here and run all `ansible` commands. |
| `web1`, `web2` | Managed nodes, the hosts in your `[web]` group. |

The control node reaches the web nodes over **private IPs** inside the VPC. A fourth "ghost" host in the inventory points to an IP where no instance exists, so you can see what `UNREACHABLE` looks like.

**Cost warning:** this runs 3 instances. `t3.micro` is free-tier eligible on many accounts, but three running at once use your free hours about 3x faster, and public IPv4 addresses are billed separately on some accounts. Verify current pricing, and **do the teardown at the end**.

## Part 1: Create the EC2 machines (run in WSL2)

This assumes `aws configure` is already done. Change the region if you prefer another.

**aws-lab-up.sh**
```bash
#!/usr/bin/env bash
set -euo pipefail
export AWS_DEFAULT_REGION=ap-south-1
KEY=ansible-lab-key

# 1. Key pair (the .pem stays in WSL's own filesystem so chmod works)
mkdir -p ~/.ssh
aws ec2 create-key-pair --key-name $KEY --query KeyMaterial --output text > ~/.ssh/$KEY.pem
chmod 400 ~/.ssh/$KEY.pem

# 2. Security group: SSH from your IP, plus SSH between lab instances
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
SG=$(aws ec2 create-security-group --group-name ansible-lab-sg \
      --description "ansible lab" --vpc-id "$VPC" --query GroupId --output text)
MYIP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 22 --cidr "$MYIP/32"
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 22 --source-group "$SG"

# 3. Latest Ubuntu 24.04 AMI from Canonical's public SSM parameter
AMI=$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query Parameter.Value --output text)

# 4. Launch 3 instances
for NAME in ansible-control web1 web2; do
  aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro \
    --key-name $KEY --security-group-ids "$SG" --count 1 \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$NAME},{Key=Project,Value=ansible-lab}]" \
    --query 'Instances[0].InstanceId' --output text
done

aws ec2 wait instance-running --filters Name=tag:Project,Values=ansible-lab
echo "Done. Now run the IP lookup below."
```

Look up the IPs:
```bash
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=ansible-lab Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,PublicIpAddress,PrivateIpAddress]' \
  --output table
```

Prefer the console? Create the same three instances by hand with the same key pair and security group rules. The script just makes the lab repeatable.

## Part 2: Prepare the control node

```bash
# from WSL2: copy the key to the control node, then log in
scp -i ~/.ssh/ansible-lab-key.pem ~/.ssh/ansible-lab-key.pem ubuntu@<CONTROL_PUBLIC_IP>:~/.ssh/
ssh -i ~/.ssh/ansible-lab-key.pem ubuntu@<CONTROL_PUBLIC_IP>
```

On the control node:
```bash
chmod 400 ~/.ssh/ansible-lab-key.pem
sudo apt update && sudo apt install -y ansible
ansible --version
mkdir -p ~/problem-01-inventory/lab && cd ~/problem-01-inventory/lab
```

Copying a private key onto a server is fine for a throwaway lab. Never do this on a real server, and never commit the `.pem` to Git.

## Part 3: The inventory and the lab

**ansible.cfg** (in the lab folder). It skips the first-connection "yes/no" host key prompt, which is acceptable in a lab only:
```ini
[defaults]
host_key_checking = False
```

**lab.sh** rebuilds the starting state. Pass the two web private IPs:
```bash
#!/usr/bin/env bash
# usage: ./lab.sh <web1_private_ip> <web2_private_ip>
cat > inventory.ini <<EOF
[web]
web1 ansible_host=$1
web2 ansible_host=$2
ghost1 ansible_host=172.31.255.254

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible-lab-key.pem
EOF
echo "inventory.ini created"
```

The ghost IP is inside the default VPC range (`172.31.0.0/16`), but no instance has it.

```bash
chmod +x lab.sh && ./lab.sh 172.31.x.x 172.31.y.y     # your real private IPs
ansible web -i inventory.ini -m ping
```

**Expected symptom:** `web1` and `web2` return `SUCCESS` with `"ping": "pong"`. `ghost1` returns `UNREACHABLE!` after a timeout, while the other two still succeed. Ansible reports each host independently.

**Fix:** remove `ghost1` from the file, or target only the good hosts with `ansible web1:web2 -i inventory.ini -m ping`.

### Experiments

| Experiment | Expected result |
|---|---|
| `ansible web -i inventory.ini -a "uptime"` | `web1`/`web2` print uptime, `ghost1` is UNREACHABLE |
| Change `ansible_user=ubuntu` to `ec2-user`, re-run ping | All reachable hosts fail with `Permission denied (publickey)`. The user is the problem, not the network. |
| `ansible web -i inventory.ini -a "hostname"` | Shows each EC2's internal name, which proves you are really on the web nodes |
| In the console, **stop** `web2`, re-run ping | `web2` becomes UNREACHABLE (timeout). Start it again and note its private IP stays the same, but its public IP changes. |
| Remove the self-referencing SSH rule from the security group, re-run ping | Hangs and times out. A security group problem looks like a timeout, a user or key problem looks like `Permission denied`. |
| `ansible web -i inventory.ini -a "echo hi \| tr a-z A-Z"` vs `-m shell -a "..."` | `command` prints it literally, `shell` prints `HI` |
| `ansible-inventory -i inventory.ini --graph` | Shows the group-to-host tree without connecting |

## Gotchas for the EC2 version

1. **Timeout vs Permission denied is your diagnostic.** A timeout means the network or security group. `Permission denied (publickey)` means the wrong user or key. Ubuntu AMIs use `ubuntu`, Amazon Linux uses `ec2-user`.
2. **Use private IPs in the inventory.** They stay stable across a stop and start, while public IPs change. Public IPs also mean traffic leaves the VPC.
3. **Key file permissions.** SSH refuses a `.pem` that is not `chmod 400`. On WSL2 this only works inside `~`, not under `/mnt/c`.
4. **Your IP can change.** If the first SSH from your laptop suddenly times out, your home or office IP changed. Update the security group's port 22 rule.

## Teardown (do this when you finish)

```bash
export AWS_DEFAULT_REGION=ap-south-1
IDS=$(aws ec2 describe-instances --filters Name=tag:Project,Values=ansible-lab Name=instance-state-name,Values=running,stopped \
      --query 'Reservations[].Instances[].InstanceId' --output text)
aws ec2 terminate-instances --instance-ids $IDS
aws ec2 wait instance-terminated --instance-ids $IDS
aws ec2 delete-security-group --group-name ansible-lab-sg
aws ec2 delete-key-pair --key-name ansible-lab-key
rm ~/.ssh/ansible-lab-key.pem
```

The security group can't be deleted until the instances are fully terminated, which is why the `wait` is there. Check the EC2 console afterwards to confirm nothing is still running.

The `NOTES.md` template is unchanged from before. Add one extra line under **Gotchas** for the timeout vs `Permission denied` rule.

## Hand-off

Run it and paste:
1. The output of `ansible web -i inventory.ini -m ping`
2. The output of the `ec2-user` experiment

I'll check that the end state is correct and explain what each failure tells you, then give you Problem 2.