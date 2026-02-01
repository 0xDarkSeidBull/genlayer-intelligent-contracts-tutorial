# 🚀 From New User to Builder: Complete Beginner Guide to GenLayer

> **An end-to-end beginner guide to join GenLayer, earn the Builder role, and deploy your first Intelligent Contract using GenLayer Studio.**

<p align="center">
  <img width="1024" src="https://github.com/user-attachments/assets/694e025a-5b9d-4b42-b51d-bca6c7e3ee94" />
</p>

---

## 🎯 What This Guide Covers

✔ Join GenLayer using a referral

✔ Set up profile & connect GitHub

✔ Complete **Builder Journey requirements**

✔ Use **GenLayer Studio (Web)**

✔ Deploy your **first Intelligent Contract**

✔ Explore a real **AI Jury use-case**

👉 **No local setup required. Beginner-friendly.**

---

## 🚀 Step 1: Join GenLayer (Start Here)

### 🔗 Referral Link (Important)

New users must join GenLayer using the official points platform:

👉 **[https://points.genlayer.foundation?ref=OMU1F1YN](https://points.genlayer.foundation?ref=OMU1F1YN)**

### Why this matters

* Registers you on **GenLayer Points Platform**
* Makes you eligible for **Builder rewards & contributions**

📌 **Without joining here, you cannot earn points or submit contributions.**

---

## 🔐 Step 2: Connect Wallet

<p align="center">
  <img width="1919" src="https://github.com/user-attachments/assets/6ca4c4c9-3a32-49cc-b61f-86b420ddab86" />
</p>

* Connect your preferred wallet
* Wallet will be used for:

  * Builder verification
  * Testnet deployments
  * Reward tracking

---

## 👤 Step 3: Complete Your Profile

Fill in:

* **Display Name**
* **Email Address**

<p align="center">
  <img width="566" src="https://github.com/user-attachments/assets/059888f8-b527-4b97-aac4-a00ec08c64f6" />
</p>

Click **Edit Profile**:

<p align="center">
  <img width="1561" src="https://github.com/user-attachments/assets/f84eacdb-8231-4413-ac21-e86caf8af2fa" />
</p>

---

## 🧑‍💻 Step 4: Link Your GitHub Account

Click **Link GitHub Account**:

<p align="center">
  <img width="1915" src="https://github.com/user-attachments/assets/29b42a26-bef6-4f7a-bb3e-9cbfcda44e7e" />
</p>

### Why GitHub is required

* Verifies real builders
* Links tutorials, repos & demos
* Required for most contributions

---

## 🧱 Step 5: Complete Builder Journey Tasks

Open the official Builder Journey page:

👉 **[https://points.genlayer.foundation/#/builders/welcome](https://points.genlayer.foundation/#/builders/welcome)**

<p align="center">
  <img width="1427" src="https://github.com/user-attachments/assets/2e559956-73ec-4339-a4d6-ec5e788d8d9d" />
</p>

### Tasks include:

* Wallet connection
* GitHub connection
* Star GenLayer boilerplate
* Add GenLayer networks
* Get testnet GEN tokens
* Deploy your first contract

✅ Once completed → **Builder role unlocked automatically**

---

## 🎥 Video Guide

👉 <img width="745" height="768" alt="image" src="https://github.com/user-attachments/assets/40d0cce8-6452-4866-b91f-572fdbab9845" />

A **full walkthrough video** is available on my **X (Twitter)** profile
👉 *[(link added on X post)](https://x.com/Web3Sachin/status/2017895255656603826?s=20)*



---

## 🧪 Step 6: Create Your First Custom Intelligent Contract (Beginner Demo)

Open **GenLayer Studio (Web)**:

👉 **[https://studio.genlayer.com/contracts](https://studio.genlayer.com/contracts)**

> No npm, no local setup — pure Studio experience.

---


## 🧠 Simple Beginner Contract (No AI, No Complexity)

This is a **minimal GenLayer Intelligent Contract** designed for absolute beginners.
It helps you understand:

* Contract structure
* Public methods
* Execution & deployment flow in **GenLayer Studio**

👉 **No AI logic, no external dependencies — just the basics.**

---

### ✍️ Write Your First Contract

Paste the following code **directly inside the GenLayer Studio editor**:

```python
# { "Depends": "py-genlayer:test" }

from genlayer import *

class MyFirstContract(gl.Contract):

    def __init__(self):
        pass   # Required constructor (can remain empty)

    @gl.public.view
    def decide(self) -> dict[str, str]:
        return {
            "verdict": "Approved",
            "reason": "This is my first custom GenLayer Intelligent Contract"
        }
```

---


## ▶️ Execute the Contract (Local Run)

1. Click **Run / Execute** in Studio
2. The contract is compiled and executed instantly


<p align="center">
  <img width="1899" src="https://github.com/user-attachments/assets/1ad7f3ca-4f2a-439e-a42f-a367b09fb658" />
</p>

👉 This confirms:

* Code is valid
* Contract executed successfully
* Output is deterministic & verifiable

---

## 🐞 Run & Debug Mode (Recommended)

For deeper inspection:

1. Click **Run and Debug**
2. Observe:

   * Execution flow
   * Logs
   * Method visibility

<p align="center">
  <img width="1901" src="https://github.com/user-attachments/assets/9417ba23-b483-4c61-b3be-008642bda3c3" />
</p>

---

## 🚀 Deploy the Contract

1. Click the **Deploy** button
2. Wait until deployment is **Finalized**
3. The contract is now live on the selected network

---

## 📞 Call the Contract Method (Post-Deployment)

1. Go to **Read Methods**
2. Select **`decide`**
3. Click **Call Contract**

### ✅ Final Output

<p align="center">
  <img width="343" src="https://github.com/user-attachments/assets/2bb644a5-378c-4cc1-be8c-c6ac6ee2728b" />
</p>

### ✅ Output

```json
{
  "verdict": "Approved",
  "reason": "This is my first custom GenLayer Intelligent Contract"
}
```
👉 This proves:

* Contract deployed successfully
* Public method callable
* Builder journey requirement completed ✅


---

## 🔜 What’s Next?

Once this works, you can:

* Add AI-based reasoning
* Extend logic for voting or predictions
* Explore **AI Jury Intelligent Contracts**

---


### What this proves

* Contract executed successfully
* Output is structured & verifiable
* You’ve officially built on GenLayer 🎉

---

## 🤖 Step 7: Advanced Demo – AI Jury Intelligent Contract (Optional)

> *Once you understand basic contracts, here’s a real GenLayer use-case: **AI Jury***.

### AI Jury Highlights

* Multiple AI agents evaluate inputs
* Consensus-based verdict
* Transparent & deterministic decision logic

### 🔗 Demo Repository

👉 **AI Jury Demo:**
[https://github.com/0xDarkSeidBull/Genlayer-ai-jury-demo](https://github.com/0xDarkSeidBull/Genlayer-ai-jury-demo)

📌 *This demo is optional for beginners, but showcases GenLayer’s real power.*

---

## 🧪 Testing Status

* ✅ Contract compiled successfully in GenLayer Studio
* ✅ All public functions tested manually
* ✅ No runtime errors during execution

---

## 👤 Author

* **Handle:** 0xDarkSeidBull
* **Role:** GenLayer Builder
* **GitHub:** [https://github.com/0xDarkSeidBull](https://github.com/0xDarkSeidBull)
* **Wallet:** `0x3bc6348e1e569e97bd8247b093475a4ac22b9fd4`

---

## ⭐ Final Notes

If you’re new:

* Start with **Studio**
* Build simple contracts
* Submit Educational Content
* Unlock Builder rewards step-by-step

## If this guide helped you:

⭐ [![Stars](https://img.shields.io/github/stars/0xDarkSeidBull/genlayer-intelligent-contracts-tutorial)](https://github.com/0xDarkSeidBull/genlayer-intelligent-contracts-tutorial/stargazers)

🧾 [![License](https://img.shields.io/github/license/0xDarkSeidBull/genlayer-intelligent-contracts-tutorial)](LICENSE)

🔁 Share with new builders

---


