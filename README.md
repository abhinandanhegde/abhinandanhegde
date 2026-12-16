<p align="center">
<img src="./assets/header.svg" alt="Abhinandan Hegde — Systems & Full-Stack Engineer" width="100%" />
</p>

<p align="right">
<a href="https://www.linkedin.com/in/abhinandan-hegde">LinkedIn</a> ·
<a href="https://github.com/abhinandanhegde">GitHub</a>
</p>

### Selected Engineering

| Project | Architecture & Problem Solved | Stack | Outcome | 
| ----- | ----- | ----- | ----- | 
| [**VaultDrop**](https://github.com/abhinandanhegde/VaultDrop) | Zero-trust secret sharing with client-side `AES-256-GCM` encryption, `PBKDF2` key derivation, recipient binding, time-locks, and burn-after-reading. | `Next.js` · `TypeScript` · `Supabase` | **5th Place @ CloneFest 2.0** | 
| [**BugNexus (`PROJECT2`)**](https://github.com/abhinandanhegde/PROJECT2) | Deterministic bug-tracking platform with duplicate detection, risk scoring, and dependency graph triage. | `TypeScript` | Active build | 
| [**depsandbox**](https://github.com/melgiri-org/depsandbox) | Low-level systems sandboxing project under `@melgiri-org`. | `C` | Systems | 
| [**CollabLevel**](https://github.com/abhinandanhegde/CollabLevel) | Level-based collaboration management system. | `TypeScript` | Full-stack | 
| [**CivicMesh**](https://github.com/Keshav-Ag-11/CivicMesh) | Collaborative civic-tech web application. | `JavaScript` | Team build | 

<details>
<summary><b>Architecture Notes — How VaultDrop & BugNexus Work</b></summary>

* **VaultDrop (Zero-Server-Trust):** Encryption happens entirely in the browser via Web Crypto (`PBKDF2` key derivation + `AES-256-GCM`). Supabase stores only ciphertext and access policies (time-lock / burn-after-reading), never plaintext or decryption keys.

* **BugNexus (Deterministic Triage):** Scores incoming issues using dependency-graph impact and structural duplicate matching so engineering teams resolve root blockers before downstream symptoms.

</details>

### Stack

```
Languages   TypeScript · JavaScript · Python · C · C++ · SQL
Frontend    Next.js · React · Tailwind CSS
Backend/DB  Supabase · MongoDB · Node.js
Infra       Docker · Vercel · Git · Linux

```
