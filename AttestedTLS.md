# Formal Analysis and Verification of Attested TLS Protocols for Confidential Computing

### Short description of the challenge
* Formally specify and verify the protocols combining [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) and remote attestation for Confidential Computing use cases
* Most recent [paper](https://www.researchgate.net/publication/398839141_Identity_Crisis_in_Confidential_Computing_Formal_Analysis_of_Attested_TLS) and [artifacts](https://github.com/CCC-Attestation/formal-spec-id-crisis)

### Research team/s involved (or communities)
* Team Lead/contact: [Muhammad Usama Sardar](https://tu-dresden.de/ing/informatik/sya/se/die-professur/beschaeftigte/muhammad-usama-sardar)
* [Internet Engineering Task Force (IETF)](https://www.ietf.org/)
  * [IETF SEAT](https://datatracker.ietf.org/wg/seat/about/) (formerly [IETF SEAL](https://datatracker.ietf.org/wg/seal/about/))
  * [IETF RATS](https://datatracker.ietf.org/wg/rats/about/)
  * [IETF TLS](https://datatracker.ietf.org/wg/tls/about/)
* [Internet Research Task Force (IRTF)](https://www.irtf.org/)
  * [IRTF UFMRG](https://datatracker.ietf.org/group/ufmrg/about/)
  * [IRTF CFRG](https://datatracker.ietf.org/rg/cfrg/about/)
* [Confidential Computing Consortium (CCC)](https://confidentialcomputing.io/)
  * [CCC Attestation SIG](https://github.com/CCC-Attestation)
  * [CCC TAC](https://github.com/confidential-computing/governance/tree/main/TAC/Meetings)
* [Open Compute Project (OCP)](https://www.opencompute.org/)
  * [OCP Security](https://www.opencompute.org/wiki/Security)
* [GlobalPlatform](https://globalplatform.org/)
* [Global Alliance for Genomics and Health (GA4GH)](https://www.ga4gh.org/)
  * [GIF TRE Open Suite](https://www.ga4gh.org/what-we-do/ga4gh-implementation-forum/gif-projects/tre-open-suite/)
  * [Data Security Work Stream (DSWS)](https://www.ga4gh.org/work_stream/data-security/)
* ELIXIR Europe
* [GENXT](https://www.genxt.network/), Cocos AI, Pacific Analytics, JetBrains, Nebius
* Industrial partners at Arm, Linaro, Huawei, Siemens, Intuit, Intel, Nokia, ...
* Researchers at TU Dresden, Universität der Bundeswehr München, Aalto University, University of Turku, ...


<!--- * [IETF WIMSE](https://datatracker.ietf.org/wg/wimse/about/) --->

### Main issues / open problems related to the challenge
The main challenge is the extraction of the attested TLS protocol to be formalized, as all the vendors (including Intel, Arm, AMD and IBM) describe the protocols informally. The main issue is that the protocols are either unspecified (leading to security through _obscurity_), or if specified, they fall in at least one of the following: 
- Issue 1: Incomplete specs (e.g., see [here](https://community.intel.com/t5/Intel-Software-Guard-Extensions/Missing-specification-documents-for-TDX/m-p/1527218))
- Issue 2: Vague and outdated specs (e.g., see [here](https://community.intel.com/t5/Intel-Software-Guard-Extensions/index-1-in-tdxtcbcomponents/m-p/1520194))

#### Open problems 
Confidential Computing (CC) workload may refer to, for example, a container in Virtual Machine (VM)-based Trusted Execution Environments (TEEs).

1. What is the "long-term identity" of the CC workload? How is "long-term identity" assigned to the CC workload? Which entity supplies this "long-term identity"? How is that Identity Supplier trusted? 
2. How is CA-certified Long-Term Key (LTK) injected in the Confidential Computing workload in the first place? Which entity generates the LTK and how is that entity trusted?
3. Can CSP _really_ be out of TCB?
4. How to *augment* authentication with attestation rather than *replacing* authentication with attestation? 
5. What does "freshness" mean for highly dynamic and long-lived workloads?
6. How to verify the Verifier?
7. How to bootstrap trust in the system?

Further questions in this [proposal](https://www.researchgate.net/publication/403474373_Proposed_RG_Confidential_AI)

### Techniques and technologies related to the challenge
- Symbolic security analysis 
- Architecturally-defined attestation
- TLS 1.3
- Confidential Computing

<!--- ### Example(s)  --->

### Other relevant information (external links, references, etc.)
* Latest Pre-prints
  * [Technical Concepts](https://www.researchgate.net/publication/396199290_Perspicuity_of_Attestation_Mechanisms_in_Confidential_Computing_Technical_Concepts)
  * [Validation of TLS 1.3 Key Schedule](https://www.researchgate.net/publication/396245726_Perspicuity_of_Attestation_Mechanisms_in_Confidential_Computing_Validation_of_TLS_13_Key_Schedule)
  * [General Approach](https://www.researchgate.net/publication/396593308_Perspicuity_of_Attestation_Mechanisms_in_Confidential_Computing_General_Approach)
* Papers
  * [Identity crisis](https://www.researchgate.net/publication/398839141_Identity_Crisis_in_Confidential_Computing_Formal_Analysis_of_Attested_TLS)
  * [Pre-handshake attestation](https://www.researchgate.net/publication/385384309_Towards_Validation_of_TLS_13_Formal_Model_and_Vulnerabilities_in_Intel's_RA-TLS_Protocol)
  * [Intra-handshake attestation](https://www.usenix.org/conference/atc25/presentation/weinhold)
  * [Attestation in Arm CCA and Intel TDX](https://www.researchgate.net/publication/375592777_Formal_Specification_and_Verification_of_Architecturally-defined_Attestation_Mechanisms_in_Arm_CCA_and_Intel_TDX)

* Code
  * [Identity crisis](https://github.com/CCC-Attestation/formal-spec-id-crisis)
  * [Attestation in Arm CCA and Intel TDX](https://github.com/CCC-Attestation/formal-spec-TEE)

* Internet-Drafts
  * [TLS-attest](https://www.ietf.org/archive/id/draft-fossati-tls-attestation-09.html) 
    * [Informal description](https://mailarchive.ietf.org/arch/msg/tls/Jx_yPoYWMIKaqXmPsytKZBDq23o/) of discovered impersonation/diversion attacks
    * [Formal analysis](https://github.com/CCC-Attestation/formal-spec-id-crisis) that discovered vulnerabilities in this proposal
    * Expoited in [BadRAM](https://badram.eu/), [wiretap.fail](https://wiretap.fail/) and [TEE.fail](https://tee.fail/)
  * [Using exported authenticators](https://datatracker.ietf.org/doc/draft-fossati-seat-expat/) ([Latest editor's version](https://tls-attestation.github.io/exported-attestation/draft-fossati-seat-expat.html))
  * [Intra- vs. post-handshake attestation](https://datatracker.ietf.org/doc/draft-usama-seat-intra-vs-post/) ([Latest editor's version](https://muhammad-usama-sardar.github.io/seat-intra-vs-post/draft-usama-seat-intra-vs-post.html))
  * [Security considerations of RATS](https://datatracker.ietf.org/doc/draft-sardar-rats-sec-cons/)


* [Recent tutorial](https://www.researchgate.net/publication/390121641_Presentation_Attested_TLS_Fundamentals) at IETF 122
* [Some recent slides, videos etc.](https://github.com/CCC-Attestation/formal-spec-id-crisis?tab=readme-ov-file#upcoming-and-recent-talks-and-research-visits)


***


## Relay Attacks in Intra-handshake Attestation
* Disclosure to [mailing lists](https://github.com/CCC-Attestation/formal-spec-KBS/wiki/MailingLists)
* Some [recent talks](https://github.com/CCC-Attestation/formal-spec-KBS?tab=readme-ov-file#upcoming-and-recent-talks-and-research-visits)

### Detailed vulnerability disclosure timeline

- initial disclosure to vendor: 07 Oct, 2025
- acknowledgement by vendor: 14 Dec, 2025
- [public announcement](https://web.archive.org/web/20260227160554/https://www.ultraviolet.rs/blog/tee-tls-privacy/) by vendor: 27 Feb, 2026
- [security advisory issued](https://github.com/ultravioletrs/cocos/security/advisories/GHSA-vfgg-mvxx-mgg7): 23 March, 2026 [**Severity = HIGH (7.8/10)**]
- CVE published [CVE-2026-33697](https://www.cve.org/CVERecord?id=CVE-2026-33697) ([NIST database](https://nvd.nist.gov/vuln/detail/CVE-2026-33697)): 26 March, 2026 [**Severity = HIGH (7.5/10)**]
***
