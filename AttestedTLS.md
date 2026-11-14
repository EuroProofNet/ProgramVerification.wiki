# Formal Analysis and Verification of Attested TLS Protocols for Confidential Computing

## Short description of the challenge
* Formally specify and verify the protocols combining [TLS 1.3](https://datatracker.ietf.org/doc/rfc9846/) and remote attestation for Confidential Computing use cases
* Most recent paper: [EarlyAttestationTschüss (EAT)](https://www.researchgate.net/publication/417343302_EarlyAttestationTschuss_EAT)
* Another recent paper: [EarlyAttestationBleed](https://www.researchgate.net/publication/414529199_EarlyAttestationBleed_Three_Critical-severity_Vulnerabilities_of_CVSS_90_in_Confidential_Computing)
* Recent published paper: [Intra-handshake.fail](https://www.researchgate.net/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS), [artifacts](https://github.com/muhammad-usama-sardar/intra-handshake.fail) and [slides+recordings](https://github.com/muhammad-usama-sardar/intra-handshake.fail#upcoming-and-recent-talks-and-research-visits)

### [EarlyAttestationTschüss (EAT)](https://www.researchgate.net/publication/417343302_EarlyAttestationTschuss_EAT)
EarlyAttestationTschüss resulted in the following CVEs demonstrating **relay** and **diversion** attacks against early attestation implementations/deployments:

- [CVE-2026-100835](https://www.cve.org/CVERecord?id=CVE-2026-100835) of CVSS 9.1 against Edgeless Systems Contrast
- [CVE-2026-112377](https://www.cve.org/CVERecord?id=CVE-2026-112377) of CVSS 9.1 against CCC Attestation SIG
- [CVE-2026-108362](https://www.cve.org/CVERecord?id=CVE-2026-108362) of CVSS 9.1 against Privasys
- [CVE-2026-108265](https://www.cve.org/CVERecord?id=CVE-2026-108265) of CVSS 9.1 against Privasys
- [CVE-2026-108266](https://www.cve.org/CVERecord?id=CVE-2026-108266) of CVSS 9.1 against Privasys
- [CVE-2026-108267](https://www.cve.org/CVERecord?id=CVE-2026-108267) of CVSS 9.1 against Privasys
- [CVE-2026-108268](https://www.cve.org/CVERecord?id=CVE-2026-108268) of CVSS 9.1 against Privasys
- [CVE-2026-108269](https://www.cve.org/CVERecord?id=CVE-2026-108269) of CVSS 9.1 against Privasys
- [CVE-2026-119344](https://www.cve.org/CVERecord?id=CVE-2026-119344) of CVSS 9.1 against Cocos AI

#### In the News
> ##### CVE-2026-100835 
> ##### CVE-2026-108362
> 
> 
> - [datasafetimes](https://datasafetimes.com/topic/vulnerabilities/cvss-9-1-privasys-ra-tls-clients-0-11-0-fixes/)
> - [firewallchronicle](https://firewallchronicle.com/topic/vulnerabilities/privasys-ra-tls-clients-identity-validation-flaw/)
> - [Phish Herald](https://phishherald.com/topic/vulnerabilities/orgs-face-impersonation-risk-privasys-ra-tls/)
> 
> ##### CVE-2026-108265
> 
> 
> - [circuitobserver](https://circuitobserver.com/section/vulnerabilities/9-1-cve-allows-relay-attack-on-privasys-enclave/)
> - [techwirebeat](https://techwirebeat.com/topic/vulnerabilities/organisations-at-risk-privasys-sgx-apps-face/)
> 
> ##### CVE-2026-108266
> 
> 
> - [honeypotdaily](https://honeypotdaily.com/category/vulnerabilities/can-attackers-impersonate-privasys-rustls/)
> - [techsecobserver](https://techsecobserver.com/section/vulnerabilities/privasys-rustls-v0-8-1-patches-cve-2026-108266-to/)
> - [techsecheadlines](https://techsecheadlines.com/section/vulnerabilities/privasys-rustls-ra-tls-binding-flaw-cve-2026/)
> - [cloudsecpulse](https://cloudsecpulse.com/c/vulnerabilities/orgs-at-risk-critical-privasys-rustls-bug/)
> - [datasaferadar](https://datasaferadar.com/section/vulnerabilities/privasys-rustls-quote-relay-flaw-bypasses/)
> 
> ##### CVE-2026-108267
> 
> 
> 
> - [vectorupdate](https://vectorupdate.com/news/vulnerabilities/update-privasys-go-to-v0-5-1-to-stop-attackers/)
> - [cloudsecpulse](https://cloudsecpulse.com/c/vulnerabilities/privasys-go-flaw-lets-attackers-relay-attestation/)
> - [redteamtribune](https://redteamtribune.com/topic/vulnerabilities/privasys-go-quote-relay-bug-bypasses-attestation/)
> - [darkwebdispatch](https://darkwebdispatch.com/topic/vulnerabilities/patch-privasys-go-before-v0-5-1-to-block-critical/)
> 
> ##### CVE-2026-108268
> 
> 
> - [vulnpost](https://vulnpost.com/news/vulnerabilities/privasys-enclave-os-tls-quote-relay-bug-bypasses/)
> - [malwarechronicle](https://malwarechronicle.com/category/vulnerabilities/update-privasys-enclave-os-now-to-block-critical/)
> - [bitshieldnews](https://bitshieldnews.com/section/vulnerabilities/9-1-cvss-privasys-enclave-os-critical-flaw/)
> 
> ##### CVE-2026-108269
> 
> 
> - [cloudsecpulse](https://cloudsecpulse.com/c/vulnerabilities/organizations-at-risk-critical-privasys-ra-tls/)
> - [vulnpost](https://vulnpost.com/news/vulnerabilities/privasys-ra-tls-relay-flaw-bypasses-security-in/)
> - [netsecobserver](https://netsecobserver.com/news/vulnerabilities/privasys-ra-tls-critical-relay-vulnerability/)
> - [datasafetimes](https://datasafetimes.com/topic/vulnerabilities/cvss-9-1-privasys-ra-tls-clients-0-5-0-vulnerable/)
> - [sandboxgazette](https://sandboxgazette.com/c/vulnerabilities/how-privasys-ra-tls-clients-let-attackers-spoof/)
> - [cloudsecpulse](https://cloudsecpulse.com/c/vulnerabilities/organizations-at-risk-critical-privasys-ra-tls/)
> - [redteamlog](https://redteamlog.com/category/vulnerabilities/privasys-ra-tls-fixes-enclave-session-binding/)

### [EarlyAttestationBleed](https://www.researchgate.net/publication/414529199_EarlyAttestationBleed_Three_Critical-severity_Vulnerabilities_of_CVSS_90_in_Confidential_Computing)
EarlyAttestationBleed presents a formal analysis together with regression tests of the broader attestation ecosystem and discovered three critical-severity vulnerabilities in implementations of early attestation:

* Ultraviolet Cocos AI in TDX path resulting in [CVE-2026-92701](https://www.cve.org/CVERecord?id=CVE-2026-92701) of CVSS 9.1

* Ultraviolet Cocos AI in SEV-SNP path resulting in [CVE-2026-92702](https://www.cve.org/CVERecord?id=CVE-2026-92702) of CVSS 9.1

* Edgeless Systems Contrast in policies resulting in [GHSA-m2qg-wrxv-h898](https://github.com/edgelesssys/contrast/security/advisories/GHSA-m2qg-wrxv-h898) of CVSS 9.0-10.0

#### In the News
- (German) [Cybersecurity news (CVE-2026-92701)](https://cybersecurity-news.de/cve-2026-92701-trusted-execution-environments-0-8-2/)
- (German) [Cybersecurity news (CVE-2026-92702)](https://cybersecurity-news.de/cve-2026-92702-cocos-ai-0-8-2/)
- (Chinese) [Security 114](https://www.anquan114.com/archives/7429)
- (Chinese) [KK says security](https://mp.weixin.qq.com/s/31Glxqr6ofHylTyrtNsuaQ)
- (Chinese) [Safe Meow Station](mp.weixin.qq.com/s/REtESPngXemSro0hjIZyxw)
- (Chinese) [Digital World Information](https://mp.weixin.qq.com/s/864dwIXF5IY04q7ig4uBwg)
- (Chinese) [Shusei Consulting](https://mp.weixin.qq.com/s/864dwIXF5IY04q7ig4uBwg)
- [Freenode](https://freenode.net/digest/518)
- [Flashbots](https://collective.flashbots.net/t/earlyattestationbleed-paper-review/6054)
- (Japanese) [Rich & Wise with Socrates and Plato](https://www.rich-wise.co.jp/cve-info/cve-2026-92701-intel-tdx%E3%81%AE%E8%84%86%E5%BC%B1%E6%80%A7%E3%81%AB%E3%82%88%E3%82%8A%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E5%AF%BE%E7%AD%96%E3%82%92%E8%AC%9B%E3%81%98%E3%82%8B/)
- [OpenCVE (CVE-2026-92701)](https://app.opencve.io/cve/CVE-2026-92701)
- [OpenCVE (CVE-2026-92702)](https://app.opencve.io/cve/CVE-2026-92702)
- CIRCL's [vulnerability.circl.lu (CVE-2026-92701)](https://vulnerability.circl.lu/vuln/CVE-2026-92701)
- CIRCL's [vulnerability.circl.lu (CVE-2026-92702)](https://vulnerability.circl.lu/vuln/CVE-2026-92702)
- GCVE's [db.gcve.eu (CVE-2026-92701)](https://db.gcve.eu/vuln/cve-2026-92701)
- GCVE's [db.gcve.eu (CVE-2026-92702)](https://db.gcve.eu/vuln/cve-2026-92702)


### [Intra-handshake.fail](https://www.researchgate.net/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS)
#### Impact
* [Security advisory](https://github.com/ultravioletrs/cocos/security/advisories/GHSA-vfgg-mvxx-mgg7) of **CVSS 7.8**
* [CVE-2026-33697](https://www.cve.org/CVERecord?id=CVE-2026-33697) of **CVSS 7.5** (high-severity)
* 3 more CVEs of **CVSS 9.1** (critical-severity) and 2 more CVEs of **CVSS 7.5** (high-severity) under responsible disclosure
* Vulnerable draft [draft-fossati-tls-attestation](https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/10/) withdrawn by authors
* [CCC Proof-of-concept](https://github.com/ccc-attestation/attested-tls-poc) declared [vulnerable to relay attacks](https://github.com/CCC-Attestation/attested-tls-poc/pull/58) and archived
* Edgeless Systems published [security advisory](https://github.com/edgelesssys/contrast/security/advisories/GHSA-hjgc-jc5v-fw7h) [Severity = HIGH (**CVSS 7.4**)]

#### In the News
- [The Register](https://www.theregister.com/security/2026/07/04/confidential-computings-trust-mechanism-is-broken-the-fix-may-not-exist/5266056)
- (Japanese) [BlackHatNewsTokyo](https://blackhatnews.tokyo/archives/119915)
- (Several languages) [Hackernoon](https://hackernoon.com/attested-tls-was-supposed-to-be-the-last-trust-boundary-it-isnt-formal-methods-show-how)
- [Apple podcast](https://podcasts.apple.com/eg/podcast/attested-tls-was-supposed-to-be-the-last-trust/id1698517643?i=1000776623286)
- [Information Security News](https://meterpreter.org/attested-tls-vulnerability-cve-2026-33697/)
- [TheNextGenTechInsider](https://thenextgentechinsider.com/pulse/critical-flaw-discovered-in-confidential-computing-attestation-protocols)
- [DailySecurityReview](https://dailysecurityreview.com/resources/cve-2026-33697-attested-tls-relay-flaw-hits-whatsapp-cocos-ai/)
- [SC World](https://www.scworld.com/brief/confidential-computings-remote-attestation-protocol-may-have-fundamental-flaw)
- [01 Quantum](https://blogs.groupware.org.uk/01-Quantum-Inc/the-handshake-that-cant-keep-its-promise-why-confidential-computings-flaw-changes-the-data-sovereignty-conversation/)
- (Russian) [Security Lab](https://www.securitylab.ru/news/574545.php)
- (German) [blogspan](https://www.blogspan.net/confidential-computing-attestierung-relay-luecke/)
- (Chinese) [Sina](https://finance.sina.cn/tech/2026-07-04/detail-inifscxt9953361.d.html)
- [data4biz](https://data4biz.com/articles/una-falla-rompe-la-fiducia-del-confidential-computing)
- (Russian) [ITSec](https://www.itsec.ru/news/issledovateli-nashli-kriticheskuyu-uyazvimost-v-attested-tls)
- (Chinese) [smzdm](https://post.smzdm.com/p/a82ol990/)
- (Chinese) [donews](https://www.donews.com/news/detail/4/6621022.html)
- (Chinese) [ifeng](https://i.ifeng.com/c/8uUfy0PMmqE)
- [dugganusa](https://www.dugganusa.com/post/confidential-computing-s-whole-pitch-is-trust-the-proof-not-the-cloud-two-years-of-formal-verifi)
- [dugganusa repo](https://github.com/pduggusa/dugganusa-ietf/tree/main/cve-2026-33697-attestation)
- (Chinese) [csdn](https://blog.csdn.net/weixin_42376192/category_13096766.html)
- [osintsights](https://osintsights.com/confidential-computing-flaws-expose-trust-risks)
- (Turkish) [hardwaremania](https://hardwaremania.com/haber/arastirma-attested-tls-confidential-computing-icin-zayif-kaliyor/)
- [akber](https://akber.com/sovereignty-in-the-cloud-is-an-illusion/)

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
* [Agentic AI Foundation](https://aaif.io/)
* ELIXIR Europe
* [GENXT](https://www.genxt.network/), Cocos AI, Pacific Analytics, JetBrains, Nebius
* Industrial partners at Arm, Linaro, Huawei, Siemens, Intuit, Intel, Nokia, ...
* Researchers at TU Dresden, Universität der Bundeswehr München, Aalto University, University of Turku, ...


<!--- * [IETF WIMSE](https://datatracker.ietf.org/wg/wimse/about/) --->

### Main issues / open problems related to the challenge
The main challenge is the extraction of the attested TLS protocol to be formalized, as all the vendors (including Intel, Arm, AMD, IBM, and Nvidia) describe the protocols informally. The main issue is that the protocols are either unspecified (leading to security through _obscurity_), or if specified, they fall in at least one of the following: 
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
* Foundational Papers
  * Intra-handshake.fail: [ESORICS'26 Paper](https://www.researchgate.net/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS), [code](https://github.com/muhammad-usama-sardar/intra-handshake.fail) and [slides+recordings](https://github.com/muhammad-usama-sardar/intra-handshake.fail#upcoming-and-recent-talks-and-research-visits)
  * Identity crisis: [AsiaCCS'26 Paper](https://www.researchgate.net/publication/398839141_Identity_Crisis_in_Confidential_Computing_Formal_Analysis_of_Attested_TLS), [code](https://github.com/CCC-Attestation/formal-spec-id-crisis) and [slides+recordings](https://github.com/CCC-Attestation/formal-spec-id-crisis#upcoming-and-recent-talks-and-research-visits)
  * [Pre-handshake attestation](https://www.researchgate.net/publication/385384309_Towards_Validation_of_TLS_13_Formal_Model_and_Vulnerabilities_in_Intel's_RA-TLS_Protocol)
  * [Intra-handshake attestation](https://www.usenix.org/conference/atc25/presentation/weinhold)
  * Attestation in Arm CCA and Intel TDX: [Paper](https://www.researchgate.net/publication/375592777_Formal_Specification_and_Verification_of_Architecturally-defined_Attestation_Mechanisms_in_Arm_CCA_and_Intel_TDX), [code](https://github.com/CCC-Attestation/formal-spec-TEE) and [slides+recordings](https://github.com/CCC-Attestation/formal-spec-TEE#talks-and-research-visits)

* Internet-Drafts
  * [TLS-attest](https://www.ietf.org/archive/id/draft-fossati-tls-attestation-09.html) 
    * [Informal description](https://mailarchive.ietf.org/arch/msg/tls/Jx_yPoYWMIKaqXmPsytKZBDq23o/) of discovered impersonation/diversion attacks
    * [Formal analysis](https://github.com/CCC-Attestation/formal-spec-id-crisis) that discovered vulnerabilities in this proposal
    * Expoited in [BadRAM](https://badram.eu/), [wiretap.fail](https://wiretap.fail/) and [TEE.fail](https://tee.fail/)
  * [Using exported authenticators](https://datatracker.ietf.org/doc/draft-fossati-seat-expat/) ([Latest editor's version](https://tls-attestation.github.io/exported-attestation/draft-fossati-seat-expat.html))
  * [Intra- vs. post-handshake attestation](https://datatracker.ietf.org/doc/draft-usama-seat-intra-vs-post/) ([Latest editor's version](https://muhammad-usama-sardar.github.io/seat-intra-vs-post/draft-usama-seat-intra-vs-post.html))
  * [Security considerations of RATS](https://datatracker.ietf.org/doc/draft-sardar-rats-sec-cons/)

* [Some recent slides, videos etc.](https://github.com/muhammad-usama-sardar/intra-handshake.fail#upcoming-and-recent-talks-and-research-visits)


***


## Relay Attacks in Early (Intra-handshake) Attestation
* Disclosure to [mailing lists](https://github.com/muhammad-usama-sardar/intra-handshake.fail#community-service)
* Some [recent talks](https://github.com/muhammad-usama-sardar/intra-handshake.fail#upcoming-and-recent-talks-and-research-visits)

### Detailed vulnerability disclosure timeline

- initial disclosure to vendor: 07 Oct, 2025
- acknowledgement by vendor: 14 Dec, 2025
- [public announcement](https://web.archive.org/web/20260227160554/https://www.ultraviolet.rs/blog/tee-tls-privacy/) by vendor: 27 Feb, 2026
- [security advisory issued](https://github.com/ultravioletrs/cocos/security/advisories/GHSA-vfgg-mvxx-mgg7): 23 March, 2026 [**Severity = HIGH (7.8/10)**]
- CVE published [CVE-2026-33697](https://www.cve.org/CVERecord?id=CVE-2026-33697): 26 March, 2026 [**Severity = HIGH (7.5/10)**]
***
- [CCC Proof-of-concept](https://github.com/ccc-attestation/attested-tls-poc) declared [vulnerable to relay attacks](https://github.com/CCC-Attestation/attested-tls-poc/pull/58): 17 July, 2026
- [CCC Proof-of-concept](https://github.com/ccc-attestation/attested-tls-poc) archived: 22 July, 2026
***
- Vulnerable draft [draft-fossati-tls-attestation](https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/10/) withdrawn by authors:  23 July, 2026
***
- Edgeless Systems published [security advisory](https://github.com/edgelesssys/contrast/security/advisories/GHSA-hjgc-jc5v-fw7h): 29 July, 2026 [**Severity = HIGH (CVSS 7.4)**]