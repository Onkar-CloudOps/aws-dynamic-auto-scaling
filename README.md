# AWS Auto Scaling Group (ASG) for EC2: CPU-Based Scaling

Automatically add or remove EC2 web servers based on CPU utilization, with email notifications through SNS.

| Item | Value |
|------|-------|
| Region | US East (Ohio), `us-east-2` |
| Auto Scaling Group | `ASG1` |
| Launch Template | `ASG-LaunchTemplate1` (`lt-0ec832baeab1eb784`), Version: Default |
| AMI | `ami-080cc685c457f461d` |
| Instance type | `t3.small` (2 vCPU) |
| Capacity | Min **2** / Desired **2** / Max **5** |
| Availability Zones | `us-east-2a`, `us-east-2b`, `us-east-2c` |
| SNS topic | `ASG-SNS` (email subscription) |

---

## Architecture / Flow

```
                 +------------------+
   Users ------> | Load Balancer    |
                 +--------+---------+
                          |
                 +--------v---------+
                 |  Target Group    |
                 +--------+---------+
                          |
        +-----------------v------------------+
        |  Auto Scaling Group (ASG1)         |
        |  Launch Template -> EC2 instances  |
        |  min 2 | desired 2 | max 5         |
        +-----------------+------------------+
                          | CPUUtilization (avg, 5 min)
                 +--------v---------+        +-----------+
                 | CloudWatch Alarms| -----> | SNS Topic | --> Email
                 +--------+---------+        +-----------+
                          |
                 +--------v---------+
                 | Scaling Policies |  add / remove 1 instance
                 +------------------+
```

---

## Setup Steps

### Step 1: Network and load balancing
1. Create a **Security Group** allowing inbound **22 (SSH)** and **80 (HTTP)**.
2. Create an **empty Target Group**.
3. Create a **Load Balancer** and attach the empty Target Group.

### Step 2: Launch Template
Create a Launch Template (`ASG-LaunchTemplate1`) defining:
- OS (AMI), instance type (CPU and RAM), storage
- Security group / port numbers
- Key pair
- Bootstrap (user data) script

### Step 3: Auto Scaling Group
Create `ASG1`, attach the **Target Group** and the **Launch Template**, then set:

| Setting | Value |
|---------|-------|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 5 |

**Two web servers (WebServer1, WebServer2) running from the ASG**

<img width="1359" height="678" alt="Screenshot 2026-12-02 123820" src="https://github.com/user-attachments/assets/94382d67-042b-48a5-92f7-c306512b3d69" />

**ASG1 details: desired 2, scaling limits 2 to 5, launch template and AMI**

<img width="1361" height="632" alt="Screenshot 2026-12-02 123921" src="https://github.com/user-attachments/assets/8e238eac-1369-4ea3-800b-5dc4b251c634" />

### Step 4: SNS notifications
1. Open **SNS** (Simple Notification Service).
2. Create topic `ASG-SNS`.
3. Add an **email** subscription and **confirm it** from your inbox.

### Step 5: CloudWatch alarms
Create two alarms, both on the same metric:

| Alarm name | Condition | Action |
|------------|-----------|--------|
| `CPU Utilisation is greater than 80%` | `CPUUtilization > 80` for 1 datapoint within 5 minutes | Notify SNS topic |
| `CPU Utilisation is lower than 20%` | `CPUUtilization < 20` for 1 datapoint within 5 minutes | Notify SNS topic |

Common alarm settings:
- Namespace: `AWS/EC2`
- Metric: `CPUUtilization`
- Dimension: `AutoScalingGroupName = ASG1`
- Statistic: `Average`
- Period: `300 seconds`
- Treat missing data as: `missing`

**Both alarms created successfully in CloudWatch**

<img width="1358" height="634" alt="Screenshot 2026-12-02 102719" src="https://github.com/user-attachments/assets/e0fb3589-8b66-4055-b785-4a7616192883" />

**Alarm graph: CPU Utilisation is greater than 80% (state OK)**

<img width="1360" height="626" alt="Screenshot 2026-12-02 121758" src="https://github.com/user-attachments/assets/146dcbb7-6bec-4004-b8d0-bb860e27942e" />

**Alarm graph: CPU Utilisation is lower than 20% (state In alarm while idle)**

<img width="1362" height="683" alt="Screenshot 2026-12-02 121821" src="https://github.com/user-attachments/assets/076c4a05-7c2c-412e-8e21-ce9bdaad1a11" />

**Email from ASG-SNS when the lower-than-20% alarm entered ALARM**

<img width="1186" height="632" alt="Screenshot 2026-12-02 102641" src="https://github.com/user-attachments/assets/a4b4bb89-bad1-469a-b352-761557990878" />

### Step 6: Scaling policies
Create both under **EC2 > Auto Scaling Groups > ASG1 > Automatic scaling > Create dynamic scaling policy**.

| Policy name | Type | Alarm | Action | Wait |
|-------------|------|-------|--------|------|
| `Server Creation Policy` | Simple scaling | CPU Utilisation is greater than 80% | **Add 1** capacity unit | 300 s |
| `Decrease Server Count` | Simple scaling | CPU Utilisation is lower than 20% | **Remove 1** capacity unit | 300 s |

**Creating the Server Creation Policy (add 1 capacity unit)**

<img width="1358" height="623" alt="Screenshot 2026-12-02 123314" src="https://github.com/user-attachments/assets/ca31fc5c-34ca-48cb-8a84-9f49c1db7cc5" />

**Creating the Decrease Server Count policy (remove 1 capacity unit)**

<img width="1360" height="633" alt="Screenshot 2026-12-02 123748" src="https://github.com/user-attachments/assets/279f23f3-5bc7-4e31-96e3-dacc349a9036" />

**Both policies listed under ASG1 > Automatic scaling**

<img width="1365" height="673" alt="Screenshot 2026-12-02 123947" src="https://github.com/user-attachments/assets/8abeebae-1f51-4c51-bf9d-ffdab29bc5c3" />

---

## Testing the Scale-Out

SSH into one of the instances (for example `WebServer1`) and generate CPU load.

**Install stress-ng**
```bash
# Amazon Linux 2023
sudo dnf install -y stress-ng

# Amazon Linux 2
sudo amazon-linux-extras install epel -y && sudo yum install -y stress-ng
```

**Generate load**
```bash
stress-ng --cpu 0 --cpu-load 85 --timeout 400s
```

| Flag | Meaning |
|------|---------|
| `--cpu 0` | One worker per vCPU (2 workers on a `t3.small`) |
| `--cpu-load 85` | Each worker targets about 85% utilization |
| `--timeout 400s` | Stop automatically after 400 seconds |

> Keep a space between flags and values. `--cpu-load 75--timeout 400s` fails with a "non-numeric" error.

**First test on WebServer1: 80% load for 600 seconds, then an open-ended run**

<img width="1365" height="718" alt="Screenshot 2026-12-02 121842" src="https://github.com/user-attachments/assets/bd5376bf-5e1e-487f-a07e-a47fad552afc" />

**WebServer1 CPU utilization rising during the test**
**Watch it happen**
1. **CloudWatch > Alarms**: `greater than 80%` changes from `OK` to `In alarm`.
2. **Email**: an `ALARM: "CPU Utilisation is greater than 80%"` message arrives from `ASG-SNS`.
3. **EC2 > Instances**: a third instance launches (`Initializing`, then `Running`).
4. **ASG1 > Activity**: shows the launch event.

**WebServer2 CPU holding near 79% during the load test**

<img width="1312" height="586" alt="Screenshot 2026-12-02 133906" src="https://github.com/user-attachments/assets/a387662e-f730-4df9-ad98-ae65be609ab0" />

**Load test at 82% for 300 seconds**

<img width="935" height="533" alt="Screenshot 2026-12-02 135256" src="https://github.com/user-attachments/assets/44bcf1f7-c5ce-407e-853e-aeebc7a5e967" />

**Load test at 85% for 400 seconds**

<img width="927" height="527" alt="Screenshot 2026-12-02 135503" src="https://github.com/user-attachments/assets/388f71a0-e1ba-4d53-b6ef-bc447c7118f7" />

**CloudWatch: greater than 80% alarm in ALARM state**

<img width="1356" height="624" alt="Screenshot 2026-12-02 135104" src="https://github.com/user-attachments/assets/b6ec552e-3680-499e-8d80-ce360dd5fdff" />

**Email: CPU Utilisation is greater than 80% (OK to ALARM)**

<img width="1140" height="633" alt="Screenshot 2026-12-02 135533" src="https://github.com/user-attachments/assets/f34fdac0-19b1-4264-b121-04e3579a8735" />

**Third instance launching (Initializing) after the alarm fired**

<img width="1363" height="673" alt="Screenshot 2026-12-02 135127" src="https://github.com/user-attachments/assets/0dd8e9c8-c5a9-4b29-bae7-d861f8d39675" />

---

## Testing the Scale-In

Stop the load (or run a lighter one, for example 75%) so average CPU falls below 20%. The `lower than 20%` alarm fires and the removal policy terminates one instance, never going below the minimum of 2.

**Lighter load test at 75% for 400 seconds**

<img width="891" height="515" alt="Screenshot 2026-12-02 140553" src="https://github.com/user-attachments/assets/1758993d-e862-41cb-ab30-f458e8e38a2d" />

**Extra instance shutting down after the scale-in policy ran**

<img width="1356" height="629" alt="Screenshot 2026-12-02 142345" src="https://github.com/user-attachments/assets/eb0d9b4c-918a-4b17-be6f-d1d4584b573b" />

---

## Additional Screenshots

**Screenshot 14:26**

<img width="1360" height="629" alt="Screenshot 2026-12-02 142602" src="https://github.com/user-attachments/assets/542bb446-63c7-4468-babf-e3443691cc28" />

**Screenshot 14:31**

<img width="1362" height="677" alt="Screenshot 2026-12-02 143127" src="https://github.com/user-attachments/assets/2ff3ba5c-0945-49fe-8e36-9c8830f448d5" />

**Screenshot 14:46**

<img width="1104" height="625" alt="Screenshot 2026-12-02 144643" src="https://github.com/user-attachments/assets/aa291749-5a00-4658-acce-2f75c45f325b" />

**Screenshot 14:47**

<img width="1121" height="613" alt="Screenshot 2026-12-02 144702" src="https://github.com/user-attachments/assets/8d3bed22-b099-4369-9128-c783ccb9aa6d" />

**Screenshot 15:18**

<img width="1353" height="677" alt="Screenshot 2026-12-02 151829" src="https://github.com/user-attachments/assets/efa07358-31e9-40d9-b79d-38aa821d0a6f" />

---

## Observed Results

| Event | Detail |
|-------|--------|
| Initial state | Two instances (`WebServer1`, `WebServer2`) running, 2/2 healthy |
| Idle CPU | Around 0.4%, so the `< 20%` alarm went `INSUFFICIENT_DATA` to `ALARM` right after creation (email received) |
| Load test | `stress-ng` at 82 to 85% CPU on both vCPUs |
| Scale-out trigger | `> 80%` alarm went `OK` to `ALARM` (average about 81.7%) and an alert email was sent |
| Result | Third instance launched in `us-east-2b` |
| Scale-in | After the load stopped, the `< 20%` alarm triggered the removal policy and the extra instance went to `Shutting-down` |

---

## Important Notes

- **The scale-in alarm fires at idle.** A new, idle group sits below 20%, so the `< 20%` alarm goes into `ALARM` immediately. This is harmless while the group is at its minimum, because the ASG will never go below **min capacity (2)**.
- **Load must exceed 80% on average** for a full 5-minute period to trigger scale-out. Use 82 to 85% in tests. Exactly 80% will not trigger it.
- **Simple scaling cooldown:** after any scaling activity the ASG waits 300 seconds before acting again.
- **Alarm scope:** the alarms use the ASG-wide *average* CPU, not a single instance. Loading one instance on a 3-instance group dilutes the average.
- **Burstable instances:** `t3.small` uses CPU credits. Sustained load drains credits and can throttle the instance. Check `CPUCreditBalance` in CloudWatch, or use a non-burstable type for heavy testing.
- **Cost:** stop test loads and delete the ASG, load balancer and extra instances when finished to avoid charges.

---

## Cleanup

1. Delete scaling policies and CloudWatch alarms.
2. Delete `ASG1` (this terminates its instances).
3. Delete the Load Balancer and Target Group.
4. Delete the Launch Template and Security Group.
5. Delete the SNS topic and subscription.

---

## Useful Commands

```bash
# Check CPU while testing
top
mpstat 1

# Stop the load test early
pkill stress-ng

# Describe the ASG
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names ASG1 --region us-east-2

# View scaling activity history
aws autoscaling describe-scaling-activities --auto-scaling-group-name ASG1 --region us-east-2
```
