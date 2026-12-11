**Problem 2: Your first playbook.** An ad-hoc command is one module run once. A playbook is a saved, repeatable list of module calls that describes the state you want a server to be in.

## WHY it works

A playbook is a YAML file. Read your example from the outside in:

- **Play** (`- name: Install and start Nginx`): "for these hosts, do these tasks." `hosts: web` points at the `[web]` group from your inventory.
- **`become: true`**: run the tasks with sudo. Installing packages and managing services need root, and you log in as `ubuntu`, not root.
- **Task**: one named call to a **module**. `apt` and `service` are the modules, and the keys under them (`name`, `state`) are the module's arguments.
- **Declarative state**: you don't say "run apt install". You say `state: present`, meaning "nginx should be installed." If it already is, Ansible does nothing. This property is called **idempotency**, and it is the most important idea in this problem.

Two details worth knowing:

- `update_cache: true` runs `apt update` first, which a fresh EC2 instance needs.
- In the `service` task, `state: started` means "running now" and `enabled: true` means "starts on boot." They are independent, and you want both.

## The solution, line by line

```bash
ansible-playbook -i inventory.ini nginx.yml
```

| Part | Meaning |
|---|---|
| `ansible-playbook` | The command for playbooks (`ansible` is for ad-hoc) |
| `-i inventory.ini` | Same inventory as Problem 1 |
| `nginx.yml` | The playbook to run |

The output ends with a **PLAY RECAP** per host. The counters to know are `ok` (already correct), `changed` (Ansible modified something), `failed` and `unreachable`.

## The lab (on EC2, same layout as Problem 1)

You need the same three instances: `ansible-control`, `web1`, `web2`. If you tore them down, rerun `aws-lab-up.sh` from Problem 1 and redo Part 2 there (copy the key, install Ansible).

### Step 1: Open port 80 (run in WSL2)

Without this, nginx will be installed but you can't prove it serves traffic.

```bash
export AWS_DEFAULT_REGION=ap-south-1
SG=$(aws ec2 describe-security-groups --group-names ansible-lab-sg --query 'SecurityGroups[0].GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --source-group "$SG"
```

This lets instances in the security group (your control node) reach port 80 on each other. To also test from your browser, add `--cidr $(curl -s https://checkip.amazonaws.com)/32` in a second call.

### Step 2: Set up the folder on the control node

```bash
ssh -i ~/.ssh/ansible-lab-key.pem ubuntu@<CONTROL_PUBLIC_IP>
mkdir -p ~/problem-02-playbook/lab && cd ~/problem-02-playbook/lab
cp ~/problem-01-inventory/lab/ansible.cfg .
```

**lab.sh** builds an inventory with only the two real web nodes (no ghost this time):
```bash
#!/usr/bin/env bash
# usage: ./lab.sh <web1_private_ip> <web2_private_ip>
cat > inventory.ini <<EOF
[web]
web1 ansible_host=$1
web2 ansible_host=$2

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible-lab-key.pem
EOF
echo "inventory.ini created"
```

```bash
chmod +x lab.sh && ./lab.sh 172.31.x.x 172.31.y.y
ansible web -i inventory.ini -m ping     # sanity check from Problem 1
```

### Step 3: Reproduce the failure

**nginx-broken.yml** is your playbook with `become: true` removed:
```yaml
- name: Install and start Nginx (broken)
  hosts: web
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: true
    - name: Ensure nginx is running
      service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook -i inventory.ini nginx-broken.yml
```

**Expected symptom:** the first task fails on both hosts with a permission error, something like `Failed to lock apt for exclusive operation` or `Permission denied`. The play stops for those hosts, and the RECAP shows `failed=1` for each. Nothing was installed.

**Fix:** add `become: true` at play level, which gives you **nginx.yml**, exactly your example.

```bash
ansible-playbook -i inventory.ini nginx.yml
```

Expect `changed=2` per host on the first run.

### Step 4: Verify

```bash
ansible web -i inventory.ini -a "systemctl is-active nginx"      # prints "active"
ansible web -i inventory.ini -a "systemctl is-enabled nginx"     # prints "enabled"
curl -s http://<web1_private_ip> | head -5                       # nginx welcome page HTML
```

### Experiments

| Experiment | Expected result |
|---|---|
| Run `nginx.yml` a **second time** | `changed=0`, all `ok`. This is idempotency. |
| `ansible web -i inventory.ini -b -a "systemctl stop nginx"`, then re-run the playbook | Only the "Ensure nginx is running" task shows `changed`, and only for the hosts you stopped. The install task stays `ok`. |
| `ansible-playbook -i inventory.ini nginx.yml --check --diff` after changing `state: present` to `state: absent` | Dry run shows what *would* change, without changing anything |
| Run it for real with `state: absent`, then curl | Connection refused or timeout, nginx is gone |
| `ansible-playbook -i inventory.ini nginx.yml --syntax-check` | Validates YAML and structure with no connection to the servers |
| Break the indentation of one task, then `--syntax-check` | A YAML parse error with a line number |
| Add `-v` or `-vvv` to a run | More detail, useful when a task fails |
| `ansible-playbook -i inventory.ini nginx.yml --limit web1` | Runs on web1 only |

## Gotchas on EC2

1. **apt lock on a brand-new instance.** Right after launch, Ubuntu's `unattended-upgrades` can hold the apt lock, giving `Could not get lock /var/lib/dpkg/lock-frontend`. Wait a minute and rerun, or add `lock_timeout: 120` under the `apt` arguments so it waits automatically.
2. **A green playbook does not mean the site is reachable.** The playbook only configures the server. Reachability still depends on the security group, so keep the port 80 rule in mind when `curl` hangs.
3. **`apt` only works on Debian-family systems.** On Amazon Linux you would use `dnf` or the generic `package` module, which is why the AMI choice matters.
4. **YAML is whitespace-sensitive.** Use spaces, never tabs, and keep sibling keys aligned.

## Interview question

**"What is idempotency in Ansible, and how can you prove a playbook has it?"** Run it twice. The second run shows `changed=0`, because the modules check the current state before acting. Write your own 30-second answer in your notes first.

## NOTES.md template

```markdown
# Problem 2: Basic playbook
## Scenario
## Core concept (play, task, module, become, state)
## Commands / playbook I used and why
## What broke and what the error looked like
## Gotchas (apt lock, security group, indentation)
## Interview answer (30 seconds): idempotency
```

## Teardown

If you're done for today, use the same teardown script from Problem 1. If you plan to continue to Problem 3 soon, you can stop the three instances in the console instead. Their private IPs stay the same, but public IPs change when you start them again.

## Hand-off

Run the lab and paste:
1. The PLAY RECAP from the broken run (`nginx-broken.yml`)
2. The PLAY RECAP from your **second** run of `nginx.yml`

I'll check the end state, explain what each counter tells you, and give you Problem 3.