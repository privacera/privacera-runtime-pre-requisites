# Prerequisites - Demo Setup

## Required Tools Installation (macOS)

### 1. Install Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install kubectl (Kubernetes CLI)

```bash
brew install kubectl
```

**Verify installation:**
```bash
kubectl version --client
```

### 3. Install Helm (Kubernetes Package Manager)

```bash
brew install helm
```

**Verify installation:**
```bash
helm version
```

### 4. Install AWS CLI

```bash
brew install awscli
```

**Verify installation:**
```bash
aws --version
```

### 5. Configure AWS CLI with SSO

**Step 1: Get SSO URL**
1. Go to **AWS IAM Identity Centre**
2. Select **Privacera-Dev** account
3. Click on **Access Keys**
4. Copy the **SSO Start URL**

**Step 2: Configure AWS SSO on your terminal**

```bash
aws configure sso
```

**When prompted, provide:**
- **SSO start URL**: `<paste-the-url-from-step-1>`
- **SSO Region**: `us-east-1`
- **SSO registration scopes**: Press Enter (default)

**Step 3: Authenticate**
- A browser window will open
- Complete the authentication

**Step 4: Select Account and Role**
- Select **Privacera-Dev** account from the dropdown
- Choose the **Privacera-Dev** role

**Step 5: Configure profile defaults**
- **CLI default client Region**: `us-east-1`
- **CLI default output format**: `json` (or press Enter)
- **CLI profile name**: `priv-dev` (or your preferred name)

**Verify configuration:**
```bash
aws sts get-caller-identity --profile priv-dev
```

### 6. Setup kubectl Context

After AWS CLI is configured, set up your kubectl context to access the EKS cluster:

```bash
# Update kubeconfig for the Privacera-Dev EKS cluster
aws eks update-kubeconfig --region us-east-1 --name privacera-dev-eks-us-east-1 --profile priv-dev

# Verify context (you should see a context named like: arn:aws:eks:us-east-1:...:cluster/privacera-dev-eks-us-east-1)
kubectl config get-contexts

# Test connectivity
kubectl get nodes
```

---

## Quick Verification Checklist

Run these commands to verify everything is installed correctly:

```bash
# Check kubectl
kubectl version --client

# Check helm
helm version

# Check AWS CLI
aws --version

# Check AWS identity
aws sts get-caller-identity

# Check Kubernetes connectivity
kubectl get nodes
```

---

## Optional: Setup Shell Aliases

Add these to your `~/.zshrc` or `~/.bashrc` for convenience:

```bash
# Kubectl shortcuts
alias k='kubectl'
alias kg='kubectl get'
alias kd='kubectl describe'
alias kl='kubectl logs'

# Helm shortcuts
alias h='helm'
alias hl='helm list'

# AWS shortcuts
alias awsp='export AWS_PROFILE='
```

After adding aliases, reload your shell:
```bash
source ~/.zshrc  # or source ~/.bashrc
```

---

## Troubleshooting

### kubectl: command not found
```bash
brew install kubectl
```

### helm: command not found
```bash
brew install helm
```

### aws: command not found
```bash
brew install awscli
```

### Unable to connect to the server
- Check your AWS credentials: `aws sts get-caller-identity --profile priv-dev`
- Update kubeconfig: `aws eks update-kubeconfig --region us-east-1 --name privacera-dev-eks-us-east-1 --profile priv-dev`
- Verify AWS profile is set: `echo $AWS_PROFILE`

### Permission denied when accessing cluster
- Verify your IAM role has permissions
- Check aws-auth ConfigMap: `kubectl get cm aws-auth -n kube-system -o yaml`
- Contact your cluster administrator

---

## System Requirements

- **OS**: macOS 10.15 or later
- **Homebrew**: Latest version
- **Internet connection**: Required for installation and cluster access
- **AWS Account**: With appropriate IAM permissions

---

## Support

For issues during setup, contact: [your-support-email]
