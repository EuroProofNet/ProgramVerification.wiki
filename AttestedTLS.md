# Formal Analysis and Verification of Attested TLS Protocols for Confidential Computing

### Short description of the challenge
* Formally specify and verify the protocols combining [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) and remote attestation for Confidential Computing use cases
* Most recent [paper](https://www.researchgate.net/publication/398839141_Identity_Crisis_in_Confidential_Computing_Formal_Analysis_of_Attested_TLS) and [artifacts](https://github.com/CCC-Attestation/formal-spec-id-crisis)

### Research team/s involved (or communities)
* Team Lead/contact: [Muhammad Usama Sardar](https://tu-dresden.de/ing/informatik/sya/se/die-professur/beschaeftigte/muhammad-usama-sardar)
* [IETF SEAT](https://datatracker.ietf.org/wg/seat/about/) (formerly [IETF SEAL](https://datatracker.ietf.org/wg/seal/about/))
* [IRTF UFMRG](https://datatracker.ietf.org/group/ufmrg/about/)
* [IETF RATS](https://datatracker.ietf.org/wg/rats/about/)
* [IETF TLS](https://datatracker.ietf.org/wg/tls/about/)
* [CCC Attestation SIG](https://github.com/CCC-Attestation)
* [CCC TAC](https://github.com/confidential-computing/governance/tree/main/TAC/Meetings)
* [Open Compute Project (OCP) Security](https://www.opencompute.org/wiki/Security)
* [GlobalPlatform](https://globalplatform.org/) 
* GIF TRE Open Suite at [The Global Alliance for Genomics and Health (GA4GH)](https://www.ga4gh.org/)
* Data Security Work Stream (DSWS) at [The Global Alliance for Genomics and Health (GA4GH)](https://www.ga4gh.org/)
* [GENXT](https://www.genxt.network/), Cocos AI, Pacific Analytics, JetBrains, Nebius, ELIXIR Europe, GA4GH
* Industrial partners at Arm, Linaro, Huawei, Siemens, Intuit, Intel, Nokia, ...
* Researchers at TU Dresden, University of Applied Sciences Bonn-Rhein-Sieg, Aalto University, University of Turku, ...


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

### Techniques and technologies related to the challenge
- Symbolic security analysis 
- Architecturally-defined attestation
- TLS 1.3
- Confidential Computing

### Example(s)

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
  * [TLS-attest](https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/) 
    * [Informal description](https://mailarchive.ietf.org/arch/msg/tls/Jx_yPoYWMIKaqXmPsytKZBDq23o/) of discovered impersonation/diversion attacks
    * [Formal analysis](https://github.com/CCC-Attestation/formal-spec-id-crisis) that discovered vulnerabilities in this proposal
  * [Using exported authenticators](https://datatracker.ietf.org/doc/draft-fossati-seat-expat/) ([Latest editor's version](https://tls-attestation.github.io/exported-attestation/draft-fossati-seat-expat.html))
  * [Intra- vs. post-handshake attestation](https://datatracker.ietf.org/doc/draft-usama-seat-intra-vs-post/) ([Latest editor's version](https://muhammad-usama-sardar.github.io/seat-intra-vs-post/draft-usama-seat-intra-vs-post.html))
  * [Security considerations of RATS](https://datatracker.ietf.org/doc/draft-sardar-rats-sec-cons/)


* [Recent tutorial](https://www.researchgate.net/publication/390121641_Presentation_Attested_TLS_Fundamentals) at IETF 122
* [Some recent slides, videos etc.](https://github.com/CCC-Attestation/formal-spec-id-crisis?tab=readme-ov-file#upcoming-and-recent-talks-and-research-visits)