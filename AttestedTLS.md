# Formal Verification of Attested TLS for Confidential Computing

### Short description of the challenge
* Formally specify and verify the protocols combining TLS and remote attestation for Confidential Computing use cases

### Research team/s involved (or communities)
* [IRTF UFMRG](https://datatracker.ietf.org/group/ufmrg/about/)
* [IETF RATS](https://datatracker.ietf.org/wg/rats/about/)
* [IETF TLS](https://datatracker.ietf.org/wg/tls/about/)
* [CCC Attestation SIG](https://github.com/CCC-Attestation)
* Data Security Work Stream (DSWS) at [The Global Alliance for Genomics and Health](https://www.ga4gh.org/)
* [GENXT](https://www.genxt.network/)
* Industrial partners at Arm, Linaro, Huawei, Siemens, Intuit, Intel, ...
* Team Lead: [Muhammad Usama Sardar](https://tu-dresden.de/ing/informatik/sya/se/die-professur/beschaeftigte/muhammad-usama-sardar)

### Main issues / open problems related to the challenge
The main challenge is the extraction of the attestation protocol to be formalized, as all the vendors (including Intel, Arm, AMD and IBM) describe the attestation protocols informally. 
- Challenge 1: Incomplete specs (e.g., see [here](https://community.intel.com/t5/Intel-Software-Guard-Extensions/Missing-specification-documents-for-TDX/m-p/1527218))
- Challenge 2: Vague and outdated specs (e.g., see [here](https://community.intel.com/t5/Intel-Software-Guard-Extensions/index-1-in-tdxtcbcomponents/m-p/1520194))

### Techniques and technologies related to the challenge
- Symbolic security analysis 
- Remote attestation
- TLS 1.3
- Confidential Computing

### Example(s)

### Other relevant information (external links, references, etc.)
* Paper on [Attested TLS](https://www.researchgate.net/publication/385384309_Towards_Validation_of_TLS_13_Formal_Model_and_Vulnerabilities_in_Intel's_RA-TLS_Protocol)
* Paper on [Attestation in Arm CCA and Intel TDX](https://www.researchgate.net/publication/375592777_Formal_Specification_and_Verification_of_Architecturally-defined_Attestation_Mechanisms_in_Arm_CCA_and_Intel_TDX)
* [Code](https://github.com/CCC-Attestation/formal-spec-TEE)
* [New project](https://github.com/CCC-Attestation/formal-spec-KBS)