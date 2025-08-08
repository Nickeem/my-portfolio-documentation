# 📄 Personal Portfolio Website – Documentation

## 1. Overview
**Purpose:**  
Showcase my skills, experiment with cool features, and maintain a live personal portfolio.


**Tech Stack:**  
- **Frontend:** Svelte
- **Backend:** SvelteKit  
- **Version Control:** Git (GitHub)  
- **CI/CD:** Jenkins  
- **Containerization:** Docker  
- **Database:** PocketBase  
- **Automation/Processing:** Python  
- **Networking:** WireGuard  
- **Hosting:** Linode VPS, Home Server  

---

## 2. System Architecture
**High-Level Diagram:**  
*(Insert diagram here – can be created with [draw.io](https://app.diagrams.net/) or similar)*

**Component Overview:**
- **Home Server:**  
  - Runs: Docker, PocketBase, Jenkins, Python processes, Wireguard   
  - Purpose: Containerization, storing data, CI/CD pipeline, processing, VPN gateway, dev environment, production environment 

- **VPS (Linode):**  
  - Runs: *(web server type, container setup)*  
  - Purpose: *(production hosting, public access)*  

- **GitHub Repositories:**  
  - Stores: Web app, Python ETL processes, shell scripts, docker image scripts 

- **PocketBase:**  
  - Purpose: Store transformed data

- **Python ETL Process:**  
  - Purpose: *(data sync, periodic updates, automation)*  

---

## 3. Development Workflow
**Code Location:**  
- Repo(s): *(GitHub URLs, private/public)*  
- Branching strategy: *(e.g., `main` for prod, `dev` for staging)*  

**Workflow:**  
1. Code changes made locally  
2. Commit & push to GitHub  
3. Jenkins pipeline triggers build/test  
4. Docker image built & pushed *(if applicable)*  
5. Deploy to Home Server / VPS  

---

## 4. Infrastructure Details

### 4.1 Home Server
- **OS & Specs:** *(e.g., Ubuntu 22.04, 8GB RAM, 2TB storage)*  
- **Services:** *(Jenkins, Docker containers, PocketBase, Python scripts)*  
- **Security:** *(firewall rules, fail2ban, WireGuard setup)*  

### 4.2 VPS (Linode)
- **OS & Specs:** *(e.g., Debian 12, 2GB RAM)*  
- **Web Server:** *(Nginx, Caddy, Apache, etc.)*  
- **SSL/TLS:** *(Let’s Encrypt, manual certs)*  
- **Backup/Snapshot Strategy:** *(how and when)*  

---

## 5. Application Details

### 5.1 Frontend (Svelte/SvelteKit)
- **Structure:** *(pages, routes, components)*  
- **Build Process:** *(npm build, SvelteKit SSR/static)*  
- **Deployment Method:** *(Docker container, direct upload)*  
- **Env Variables:** *(stored in `.env`, GitHub secrets, etc.)*

### 5.2 Backend (PocketBase)
- **Hosting Location:** *(Home Server / VPS)*  
- **Database Schema Overview:**  
  - Tables: *(Users, Projects, BlogPosts, etc.)*  
  - Relationships: *(one-to-many, many-to-many)*  

### 5.3 Python Process
- **Purpose:** *(data ingestion, periodic tasks)*  
- **Schedule:** *(cron, Jenkins job)*  
- **Logging & Error Handling:** *(log files, monitoring setup)*  

---

## 6. Deployment & Hosting
- **Steps to Deploy:** *(manual/automated commands)*  
- **CI/CD Details:** *(Jenkinsfile location, pipeline stages)*  
- **Rollback Plan:** *(git revert, container rollback)*  

---

## 7. Security & Access Control
- **Secret Management:** *(env files, encrypted secrets)*  
- **Access Restrictions:** *(SSH keys, VPN requirements)*  
- **API Keys:** *(where stored, rotation policy)*  

---

## 8. Maintenance & Monitoring
- **Uptime Monitoring:** *(services used or scripts)*  
- **Error Tracking:** *(server logs, external services)*  
- **Backup Frequency:** *(database & files)*  

---

## 9. Troubleshooting
**Common Issues & Fixes:**  
- Issue: *Service fails to start*  
  Solution: *Restart container, check logs at `/var/log/...`*  
- Issue: *Database connection refused*  
  Solution: *Verify service is running and port is open*  

---

## 10. Future Plans
- Feature ideas: *(blog section, project gallery, admin dashboard)*  
- Tech upgrades: *(switch to different hosting, add CDN)*  

