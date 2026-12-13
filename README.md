# 🛡️ Server Health & Resource Monitor

A modular, lightweight Python CLI tool designed to monitor server hardware resources (**CPU**, **RAM**, **Disk**) and **critical system services** (`systemd`), sending real-time alerts via **Discord/Telegram webhooks** or **Email** when configurable thresholds are exceeded.

---

## 🎯 Project Overview
Maintaining high availability and catching resource bottlenecks early are critical in system administration and infrastructure operations. This project aims to provide an easy-to-configure, self-hosted monitoring script without the overhead of heavy enterprise agents.

---

## ✨ Planned Features
* **Resource Monitoring:** Track real-time CPU, memory, and disk usage percentages using `psutil`.
* **Service Health Checks:** Verify the active state of critical Linux services (e.g., `nginx`, `docker`, `ssh`) via `systemctl`.
* **Multi-Channel Alerting:** Dispatch formatted alerts to Discord, Telegram, or SMTP Email upon threshold breaches.
* **Flexible Execution:** Support both one-off health checks and continuous background monitoring (`--daemon` mode).
* **Secure Configuration:** Manage thresholds, monitored services, and webhook credentials externally via environment variables (`.env`).
