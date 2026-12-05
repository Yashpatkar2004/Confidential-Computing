# In-Depth Analysis of Intel Trust Domain Extensions (TDX)

**ES-215: Computer Organization and Architecture | Indian Institute of Technology Gandhinagar**

A comprehensive architectural and security analysis of **Intel Trust Domain Extensions (TDX)**—exploring how hardware-enforced Trusted Execution Environments (TEEs) isolate **data-in-use** from untrusted cloud stacks, host operating systems, and Virtual Machine Monitors (VMMs)[cite: 36, 38, 42].

---

## 📌 Overview

Traditional cloud security protects **data-at-rest** (disk encryption) and **data-in-transit** (TLS), leaving **data-in-use** within system memory, CPU caches, and registers vulnerable to compromised hypervisors, malicious insiders, and memory-scraping attacks[cite: 38, 39, 41]. 

This study evaluates how Intel TDX shrinks the cloud **Trust Boundary** by establishing hardware-isolated **Trust Domains (TDs)**—Confidential VMs protected via dedicated CPU execution modes, per-tenant memory encryption, and cryptographic remote attestation[cite: 40, 42].

---

## 🛡️ Trust Boundary Comparison

| Architectural Layer | Legacy VM (No Confidential Computing) | Confidential VM (Intel® TDX) |
| :--- | :--- | :--- |
| **Cloud Stack & Admins** | Inside Trust Boundary (Full Access) | **Excluded (Untrusted)** |
| **BIOS & Firmware** | Inside Trust Boundary (Full Access) | **Excluded (Untrusted)** |
| **Host OS & Hypervisor (VMM)** | Inside Trust Boundary (Full Access) | **Excluded (Blocked from TD Memory/CPU)** |
| **VM Guest Admin & Guest OS** | Inside Trust Boundary | Inside Trust Boundary |
| **Applications & Confidential Data** | Inside Trust Boundary | Inside Trust Boundary[cite: 40, 41] |

---

## 🏗️ Core Architectural Pillars

### 1. Secure Arbitration Mode (SEAM)
SEAM extends Intel Virtual Machine Extensions (VMX) with a dedicated execution layer isolated from the legacy hypervisor[cite: 42]:
* **Operational States:**
  * **SEAM VMX Root:** Hosts the **Intel TDX Module**, managing TD lifecycle, memory allocation, and security enforcement[cite: 42, 44, 45].
  * **SEAM VMX Non-Root:** Executes guest TD workloads with restricted access to SEAM resources[cite: 42, 45].
* **Context-Switching Instructions:**
  * `SEAMCALL` (Opcode `66 0F 01 CF`, Zero-Operand): Transitions the processor from legacy VMX into SEAM VMX Root, activating `SEAMRR` protections and disabling interfering interrupts[cite: 43, 44].
  * `SEAMRET` (Opcode `66 0F 01 CD`, Zero-Operand): Safely clears SEAM registers, locks SEAM memory regions, and returns control to the legacy VMM[cite: 44].
* **SEAM Range Register (`SEAMRR`):** Hardware-locked memory divided into `MODULE_RANGE` (Intel TDX Module) and `P_SEAMLDR_RANGE` (Persistent SEAM Loader)[cite: 45].

### 2. Memory Protection: MKTME & HKID Partitioning
* **Multi-Key Total Memory Encryption (MKTME):** Hardware-accelerated **AES-256** encryption engines encrypt each Trust Domain's memory with an isolated, CPU-generated ephemeral key inaccessible to software or the VMM[cite: 46, 47].
* **Host Key Identifier (HKID) Partitioning:** Configured via `IA32_MKTME_KEYID_PARTITIONING` MSR to separate shared legacy TME/MKTME keys (`0` to `NUM_HKID_KEYS`) from private TDX keys (`NUM_HKID_KEYS + 1` onward)[cite: 48, 49].
* **HKID Lifecycle States:** `HKID_FREE` $\rightarrow$ `HKID_ASSIGNED` $\rightarrow$ `TD_KEYS_CONFIGURED` $\rightarrow$ `HKID_FLUSHED` $\rightarrow$ `TD_TEARDOWN`[cite: 49, 50].
* **Hardware Key Tables:** Managed internally via the **Key Encryption Table (KET)** and **KeyID Ownership Table (KOT)** to prevent cache-line leakage across domain transitions[cite: 50].

### 3. Cryptographic Remote Attestation
Enables external relying parties (e.g., healthcare and financial institutions) to verify TD authenticity before provisioning secrets[cite: 50, 51]:
1. **Local Report Generation (`TDG.MR.REPORT`):** Generates `TDREPORT_STRUCT` containing `CPUSVN`, `TEE_TCB_INFO`, `TDINFO_STRUCT`, and user `REPORTDATA`, authenticated via local CPU HMAC[cite: 50, 51].
2. **Quote Conversion:** Converts the local report into a remotely verifiable **Quote** signed by a Provisioning Certification Key[cite: 51].
3. **Verification:** External verifiers validate the Quote against Intel's public key, while co-located TDs can verify locally via `TDG.MR.VERIFYREPORT`[cite: 51].

---

## ⚡ Performance Evaluation & Trade-Offs

| Workload Profile | Primary Bottleneck | Throughput & Latency Impact |
| :--- | :--- | :--- |
| **Compute-Intensive** | Infrequent `SEAMCALL`/`SEAMRET` transitions | **Minimal overhead**; near-native execution throughput[cite: 53, 54] |
| **Memory-Intensive** | Per-read/write AES-256 MKTME integrity & encryption | **Moderate impact**; measurable memory access latency[cite: 53] |
| **I/O-Intensive** | Frequent trusted $\leftrightarrow$ untrusted SEAM context switches | **Highest impact**; increased latency variance and lower throughput[cite: 53, 54] |

---

## 📂 Document Structure

```text
Team_20_Confidential_Computing.pdf
├── 1. Introduction & Data-in-Use Threat Model
├── 2. Traditional VM Architecture & Trust Boundaries (NVIDIA H100 CC Comparison)
├── 3. Intel TDX Architecture
│   ├── 3.1 Secure Arbitration Mode (SEAM, SEAMCALL/SEAMRET, SEAMRR)
│   ├── 3.2 Memory Protection (MKTME, AES-256, HKID Lifecycle, KET/KOT)
│   └── 3.3 Remote Attestation (TDREPORT_STRUCT & Signed Quotes)
├── 4. Performance Evaluation & Workload Impact Analysis
└── 5. Conclusion & References
```

---

## 📚 Key References

* **Intel Corporation** — *Intel® Trust Domain Extensions (TDX) Architectural Specification* (2023)[cite: 56]
* **Costan & Devadas** — *Intel SGX Explained*, IACR Cryptol. ePrint Arch. (2016)[cite: 56]
* **Johnson & Park** — *Multi-Key Total Memory Encryption (MKTME) for Confidential Computing*, Journal of Systems Architecture (2023)[cite: 56]
* **Hunt et al.** — *Confidential Computing in Cloud Environments*, IEEE Communications Magazine (2021)[cite: 56]

---

## 👥 Authors — Team Speed (ID: 20)

**Department of Computer Science & Engineering, Indian Institute of Technology Gandhinagar**

* **Daksh Jain** (`22110066`)
* **Deekshith** (`22110190`)
* **Harshit** (`22110095`)
* **Yash Patkar** (`22110296`)[cite: 36]
