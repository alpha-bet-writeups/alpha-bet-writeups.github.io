---
title: "Kerberos Authentication Explained (Simple English)"
author: "ALPHA-BET"
category: "Active Directory / Authentication"
date: "2026-12-23"
description: "A beginner-friendly guide to Kerberos, why it is safer than NTLM, and how the authentication flow works in Active Directory."
license: "CC BY-NC-SA 4.0"
license_url: "https://creativecommons.org/licenses/by-nc-sa/4.0/"
---

[← Back](https://alpha-bet-writeups.github.io/ADUnderAttack/ADAttacksList)

> ### Document Overview
>
> | Metadata | Details |
> | :--- | :--- |
> | **Title** | Kerberos Authentication Explained (Simple English) |
> | **Author** | ALPHA-BET |
> | **Category** | Active Directory / Authentication |
> | **Date** | 2026-12-23 |
> | **License** | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
>
> **Description:**  
> A beginner-friendly guide to Kerberos, why it is safer than NTLM, and how the authentication flow works in Active Directory.

---


## What Is Kerberos?

Imagine you walk into a huge office building every morning. Instead of typing your password into every single door, printer, and shared folder all day long, you show your ID once at the front desk, get a wristband, and use that wristband to pick up temporary passes for the rooms you need.

That is basically **Kerberos**. It is a network login (authentication) protocol. Instead of sending a password over the network every time you want to use something, it uses **tickets** and **short-lived keys** to prove who you are.

In Windows / Active Directory, the **Key Distribution Center (KDC)** lives on the **Domain Controller (DC)**—think of it as the security desk. Inside that desk, there are three main pieces:
- **AS (Authentication Server):** The person who checks your ID when you first sit down.
- **TGS (Ticket Granting Server):** The clerk who hands out passes for specific rooms/services.
- **`krbtgt`:** A special secret stamp/key inside the KDC (not a separate server) used to seal your main wristband (**TGT**) so nobody can forge it.

## Why Is Kerberos Safer Than NTLM?

> **Kerberos** is the modern Active Directory standard; **NTLM** is an old backup system you should turn off or limit whenever you can.

Think of the difference like this:
- **Identity proof:** Kerberos lets both sides verify each other (**mutual trust**, using KDC tickets and optional **AP-REP**). NTLM is mostly one-way, which makes it much easier for an attacker to trick a machine into relaying a login.
- **Password & hash exposure:** Kerberos never ships your password across the wire; it relies on encrypted timestamps and short-lived session keys. NTLM's older challenge-response habit is much friendlier to relay tricks and offline cracking.
- **Service access control:** Kerberos ties every pass to a specific service (**SPN**) and its own session key. NTLM is much looser and has to lean heavily on extra shields like SMB signing.

## How Kerberos Authentication Works

Let's follow your computer (**the client**) from the moment you sign in to the moment you open a file share or app.

### 1. Getting the TGT (AS-REQ & AS-REP)

First, you type your username and password. Your computer asks the KDC for a **Ticket Granting Ticket (TGT)**—your master wristband—so it doesn't have to keep asking you for your password.

- **AS-REQ (Client -> KDC):** Your computer knocks on the desk and hands over your username (client ID), realm, and a **timestamp locked with your User Key**. Locking the time proves you really have the key, checks that your clocks aren't wildly off (clock skew), and stops attackers from replaying an old recording.
- **AS-REP (KDC -> Client):** If everything checks out, the KDC hands back two things:
  - **Locked with your User Key (you can open this):** Your **TGT Session Key** (Logon Session Key), how long it lasts, and a few flags.
  - **TGT locked with the `krbtgt` Key (you cannot open this):** A sealed note with your client ID, realm, timestamp, and a copy of that TGT Session Key. Only the KDC can read it later.

> **Image Placeholder 1 (TGT Flow):**
![Kerberos TGT Flow](https://raw.githubusercontent.com/alpha-bet-writeups/img/main/img/ADUnderAttack/KrbAuth/TGT.png)

### 2. Requesting a Service Ticket (TGS-REQ & TGS-REP)

Now you double-click a shared folder or internal app. Your computer doesn't ask you for your password again—it uses its master wristband to get a room-specific pass (**Service Ticket**).

- **TGS-REQ (Client -> KDC):** Your computer sends the **TGT** (still sealed with `krbtgt`), an **Authenticator** (your client ID + a fresh timestamp, locked with the **TGT Session Key**), and the name of the service you want (**SPN**).
- **TGS-REP (KDC -> Client):** The KDC checks the seal, then gives you two parts:
  - **Locked with the TGT Session Key (you can open this):** A **Service Session Key** (made just for this one service), the SPN, and its lifetime.
  - **Service Ticket locked with the Service's Key (you cannot open this):** A sealed pass containing your client ID, realm, timestamp, and a copy of that Service Session Key.

> **Image Placeholder 2 (TGS Flow):**
![Kerberos TGS Flow](https://raw.githubusercontent.com/alpha-bet-writeups/img/main/img/ADUnderAttack/KrbAuth/TGS.png)

### 3. Accessing the Service (AP-REQ & Optional AP-REP)

Now you finally walk up to the actual file server or app (**Target Service**)—no more trips to the KDC:

- **AP-REQ (Client -> Target Service):** Your computer hands over the **Service Ticket** (so the server can unlock it with its own key) plus an **Authenticator** (your client ID + a fresh timestamp, locked with the **Service Session Key**).
- **AP-REP (Target Service -> Client, optional):** If you want extra proof that you're really talking to the right server (mutual authentication), the server sends back a quick reply locked with the Service Session Key.





