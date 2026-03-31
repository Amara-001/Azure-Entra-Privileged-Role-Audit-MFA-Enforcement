# Azure-Entra-Privileged-Role-Audit-MFA-Enforcement

## 📌 Overview
This project demonstrates how to secure privileged administrative accounts in a Microsoft Entra ID (Azure AD) environment using **Privileged Identity Management (PIM)** **MFA Enforcement** and **Conditional Access Policies**.

The goal is to reduce the attack surface associated with high-privilege roles and align with **Zero Trust security principles**.

---

## 🚨 Problem Statement
Administrative accounts are prime targets for attackers due to their elevated privileges. In the assessed environment, several risks were identified:

- Excessive number of Global Administrators
- Permanent privileged role assignments
- No Just-In-Time (JIT) access controls
- Weak access restrictions (no MFA or location policies)
- Overlapping and misconfigured roles

These issues increase the likelihood of:
- Account compromise
- Privilege escalation
- Lateral movement
- Data breaches

---

## 🔍 Security Assessment Findings

### 1. Excessive Privileged Access
- Multiple users had permanent admin roles
- Violates least privilege principle

### 2. No Just-In-Time Access
- Privileges were always active instead of temporary

### 3. Too Many Global Administrators
- 5 Global Admins (recommended: 2–3)

### 4. Privileged Roles Assigned to Empty Groups
- Hidden risk for unauthorized future access

### 5. Overlapping Roles
- Increased complexity and risk of privilege escalation

---

## 🛠️ Solutions Implemented

### 🔑 1. Privileged Identity Management (PIM)

- Converted permanent roles → **Eligible roles**
- Enabled:
  - MFA for activation
  - Justification requirement
  - Approval workflow
  - Time-bound access (3 days)

📷 Example:

![PIM Configuration](images/pim-config.png)

---

### 🔐 2. Conditional Access Policies

#### Policy 1: Enforce MFA
- Applies to: Admin user
- شرط: Must complete MFA to access resources

#### Policy 2: Location + Risk-Based Access
- Restricts access to trusted location (London)
- Blocks:
  - Medium/high-risk sign-ins
  - Unknown locations

📷 Example:

![Conditional Access](images/ca-policy.png)

---

## 🧠 Key Security Concepts Applied

- Zero Trust Architecture
- Least Privilege Principle
- Just-In-Time (JIT) Access
- Multi-Factor Authentication (MFA)
- Risk-Based Access Control

---

## 📈 Security Impact

These implementations:

- ✅ Reduced persistent attack surface  
- ✅ Prevented unauthorized privilege escalation  
- ✅ Blocked risky and external login attempts  
- ✅ Improved visibility and auditing  

---

## ⚠️ Why Admin Accounts Are High-Risk

Attackers target admin accounts because they enable:

- Full environment takeover
- Data exfiltration
- Configuration changes

Common attack methods:
- Phishing
- Credential stuffing
- Privilege escalation
- Lateral movement

---

## 🚀 Tools & Technologies

- Microsoft Entra ID (Azure AD)
- Azure Privileged Identity Management (PIM)
- Conditional Access Policies
- Microsoft Identity Protection

---

## 📄 Full Documentation

👉 [View Full Project Report](docs/Protecting_Administrative_Accounts.pdf)

---

## 📌 Key Takeaways

- Permanent admin access is a major security risk
- PIM is critical for enforcing JIT access
- MFA + Conditional Access drastically reduces compromise risk
- Layered security = stronger defense

---

## 👩🏽‍💻 Author

**Amarachi Nwamuo**  
Cloud Security Analyst  

---

## ⭐ If you found this useful
Give this repo a star ⭐ and feel free to connect!
