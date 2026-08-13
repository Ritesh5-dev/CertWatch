# EC2 Deployment Guide - CertWatch Agent

## Prerequisites
- EC2 instance running (Ubuntu/Amazon Linux 2)
- SSH access to EC2 instance
- Git installed on EC2
- Python 3.12+ installed
- Docker installed (optional but recommended)

---

## **Option 1: Direct Python Deployment (Without Docker)**

### Step 1: Connect to EC2 Instance
```bash
ssh -i /path/to/your/key.pem ec2-user@your-ec2-public-ip
# or for Ubuntu
ssh -i /path/to/your/key.pem ubuntu@your-ec2-public-ip
```

### Step 2: Clone Repository with develop Branch
```bash
cd /opt
sudo git clone --branch develop https://github.com/Ritesh5-dev/CertWatch.git
cd CertWatch/agent
```

### Step 3: Install Dependencies
```bash
sudo python3 -m pip install -r requirements.txt
# Requirements:
# - cryptography>=42.0.0
# - pyyaml>=6.0
```

### Step 4: Configure Agent
```bash
# Create your config file with real values
sudo nano config.yaml
```

**config.yaml example:**
```yaml
agent_id: "ec2-agent-prod-001"
api_url: "https://your-certwatch-api.com"
api_key: "your-secure-api-key-from-server"
interval_seconds: 300
tls_timeout: 10.0
domains:
  - host: "example.com"
    port: 443
  - host: "api.example.com"
    port: 443
```

### Step 5: Test Agent
```bash
cd /opt/CertWatch/agent
python3 agent.py
# Should log successful probe results or validation errors
# Press Ctrl+C to stop
```

### Step 6: Run as systemd Service
```bash
# Create systemd service file
sudo nano /etc/systemd/system/certwatch-agent.service
```

**Service file content:**
```ini
[Unit]
Description=CertWatch SSL Agent
After=network.target

[Service]
Type=simple
User=ec2-user
# For Ubuntu: User=ubuntu
WorkingDirectory=/opt/CertWatch/agent
Environment="AGENT_CONFIG=/opt/CertWatch/agent/config.yaml"
ExecStart=/usr/bin/python3 /opt/CertWatch/agent/agent.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

### Step 7: Enable and Start Service
```bash
sudo systemctl daemon-reload
sudo systemctl enable certwatch-agent
sudo systemctl start certwatch-agent

# Check status
sudo systemctl status certwatch-agent

# View logs
sudo journalctl -u certwatch-agent -f
```

### Step 8: Verify Logs
```bash
# Real-time logs
sudo journalctl -u certwatch-agent -f

# Last 50 lines
sudo journalctl -u certwatch-agent -n 50
```

---

## **Option 2: Docker Deployment (Recommended)**

### Step 1: Connect to EC2 Instance
```bash
ssh -i /path/to/your/key.pem ec2-user@your-ec2-public-ip
```

### Step 2: Clone Repository with develop Branch
```bash
cd /opt
sudo git clone --branch develop https://github.com/Ritesh5-dev/CertWatch.git
cd CertWatch/agent
```

### Step 3: Create config.yaml
```bash
sudo nano config.yaml
```

**Fill with your real configuration** (see Option 1, Step 4)

### Step 4: Secure config.yaml
```bash
sudo chmod 600 config.yaml
```

### Step 5: Build Docker Image
```bash
cd /opt/CertWatch/agent
sudo docker build -t certwatch-agent:latest .
```

### Step 6: Test Docker Container
```bash
sudo docker run -v $(pwd)/config.yaml:/agent/config.yaml certwatch-agent:latest
# Should run and log probe results
# Press Ctrl+C to stop
```

### Step 7: Run as Docker Container
```bash
sudo docker run -d \
  --name certwatch-agent \
  --restart always \
  -v /opt/CertWatch/agent/config.yaml:/agent/config.yaml \
  certwatch-agent:latest
```

### Step 8: Verify Container
```bash
# Check running container
sudo docker ps | grep certwatch-agent

# View logs
sudo docker logs -f certwatch-agent

# Stop/start container
sudo docker stop certwatch-agent
sudo docker start certwatch-agent
```

---

## **Update to Latest Code from GitHub**

### For Direct Python Deployment:
```bash
cd /opt/CertWatch
sudo git fetch origin develop
sudo git pull origin develop
cd agent

# Restart service
sudo systemctl restart certwatch-agent

# Check logs
sudo journalctl -u certwatch-agent -f
```

### For Docker Deployment:
```bash
cd /opt/CertWatch
sudo git fetch origin develop
sudo git pull origin develop
cd agent

# Rebuild image
sudo docker build -t certwatch-agent:latest .

# Stop old container
sudo docker stop certwatch-agent
sudo docker rm certwatch-agent

# Run new container
sudo docker run -d \
  --name certwatch-agent \
  --restart always \
  -v /opt/CertWatch/agent/config.yaml:/agent/config.yaml \
  certwatch-agent:latest

# Verify
sudo docker logs -f certwatch-agent
```

---

## **Security Best Practices**

### 1. Protect config.yaml
```bash
sudo chmod 600 /opt/CertWatch/agent/config.yaml
sudo chown ec2-user:ec2-user /opt/CertWatch/agent/config.yaml
```

### 2. Use Environment Variables (Alternative to config.yaml)
```bash
# Instead of file, pass as env var
export AGENT_CONFIG=/secure/path/config.yaml
export AGENT_API_KEY="your-secure-key"
python3 agent.py
```

### 3. EC2 Security Group Rules
- Allow outbound HTTPS (443) to your API server
- Allow outbound TCP 443 to domains being monitored

### 4. IAM Role (Optional)
Attach IAM role for CloudWatch logging:
```bash
# Allows agent to write to CloudWatch if you extend the code
```

---

## **Troubleshooting**

### Agent not starting?
```bash
# Check systemd service
sudo systemctl status certwatch-agent
sudo journalctl -u certwatch-agent -n 50

# Verify config.yaml
python3 agent.py
```

### Connection errors to API?
```bash
# Test connectivity
curl -v https://your-certwatch-api.com/agent/report

# Check EC2 security group rules
# Verify api_url in config.yaml
```

### Certificate verification errors?
```bash
# The agent intentionally doesn't verify SSL certificates for probing
# If you need to customize, edit probe.py lines 47-48
# For reporting to API: ensure your API certificate is valid
```

### Out of memory or CPU spike?
```bash
# Check running processes
top

# Adjust interval_seconds in config.yaml (increase value = less frequent checks)
```

---

## **Monitoring Commands**

```bash
# Check if agent is running
ps aux | grep agent.py

# Monitor system resources
free -h          # Memory
df -h            # Disk space
top              # CPU usage

# Check network connectivity
netstat -an | grep ESTABLISHED

# Verify Git branch
cd /opt/CertWatch
git branch -a
git log --oneline -5
```

---

## **Rollback to Previous Version**

```bash
cd /opt/CertWatch
git log --oneline       # Find commit hash
git checkout <commit-hash>
cd agent

# Restart service/container
sudo systemctl restart certwatch-agent
# OR
sudo docker restart certwatch-agent
```

---

## **Summary**

| Step | Command |
|------|---------|
| Clone repo | `git clone --branch develop https://github.com/Ritesh5-dev/CertWatch.git` |
| Install deps | `pip install -r requirements.txt` |
| Configure | `nano config.yaml` (update with real values) |
| Test | `python3 agent.py` |
| Deploy (systemd) | `systemctl start certwatch-agent` |
| Deploy (docker) | `docker run -d ... certwatch-agent:latest` |
| Monitor | `journalctl -u certwatch-agent -f` or `docker logs -f certwatch-agent` |
| Update | `git pull origin develop && systemctl restart certwatch-agent` |

---

**Your agent is production-ready!** 🚀
