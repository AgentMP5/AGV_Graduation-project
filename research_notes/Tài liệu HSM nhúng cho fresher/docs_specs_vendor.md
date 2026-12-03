# Free documents, specs and vendor material for learning embedded/automotive HSMs (beginner-oriented)

Research date: 2026-12-03. About 16 search/fetch calls were made. Most URLs below come from search results. I did not open the PDFs, so page counts and contents come from search snippets unless stated. evita-project.org could not be fetched from this research environment (DNS blocked), so EVITA links hosted there are unverified.

Legend for access: PUBLIC = direct download, no login. REG = free account/login needed. NDA = gated behind NDA / "secure files". UNOFFICIAL = third-party mirror of vendor material (check against the vendor portal).
Beginner rating: (1) = easy intro, (2) = moderate, needs some background, (3) = heavy spec, reference only.

## Q1. Industry specs/projects that define automotive HSM concepts (EVITA, SHE, AUTOSAR crypto stack, ISO/SAE 21434, UN R155)

### Takeaway
SHE (via AUTOSAR), the AUTOSAR Classic crypto stack SWS documents, the UN R155 legal text and several EVITA deliverables are all free to download. ISO/SAE 21434 itself is paid, so beginners have to use free summaries of it. Of these documents, only SHE is short and concrete enough for a beginner to read end to end. AUTOSAR SWS documents are 300+ page references, and EVITA material is academic in style.

### Cited Findings
**SHE (Secure Hardware Extension)**
- AUTOSAR republishes the original HIS "SHE Functional Specification v1.1 rev 439" as an AUTOSAR Foundation Technical Report (Document ID 948). It is a PUBLIC PDF, for example R21-11: https://www.autosar.org/fileadmin/standards/R21-11/FO/AUTOSAR_TR_SecureHardwareExtensions.pdf (also R19-11 and R20-11 at the same path pattern). Rating (2). It is a concrete register- and command-level spec: key slots, AES-128, CMAC, secure boot, and the key update protocol (M1–M5) — [AUTOSAR R21-11](https://www.autosar.org/fileadmin/standards/R21-11/FO/AUTOSAR_TR_SecureHardwareExtensions.pdf); [AUTOSAR R19-11](https://www.autosar.org/fileadmin/standards/R19-11/FO/AUTOSAR_TR_SecureHardwareExtensions.pdf)
- There is a separate errata document, "List of Known Issues SHE" (Document ID 971), which republishes "Errata and amendments to SHE v1.1, rev439" (2009-10-16). The R24-11 version is the newest found — [AUTOSAR R24-11 errata](https://autosar.org/fileadmin/standards/R24-11/FO/AUTOSAR_FO_TR_ListOfKnownIssuesSecureHardwareExtensions.pdf); [R21-11 errata](https://www.autosar.org/fileadmin/standards/R21-11/FO/AUTOSAR_TR_ListOfKnownIssuesSecureHardwareExtensions.pdf)
- SHE's purpose is to move control of cryptographic keys from the software domain into the hardware domain (search-snippet summary of the AUTOSAR TR) — [AUTOSAR TR SHE](https://www.autosar.org/fileadmin/standards/R20-11/FO/AUTOSAR_TR_SecureHardwareExtensions.pdf)
- Sources disagree on tamper resistance. A patent filing describes SHE as tamper resistant, while the German Wikipedia discussion says the spec does not require it — [de.wikipedia discussion](https://de.wikipedia.org/wiki/Diskussion:SHE)

**AUTOSAR Classic crypto stack**
- The Crypto Service Manager (CSM) SWS (Doc ID 402) is a PUBLIC PDF. The R24-11 edition is about 319 pages, and R25-11 is about 313 pages with certificate functionality removed. Rating (3), use it as a reference — [AUTOSAR R24-11 CSM](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_CryptoServiceManager.pdf); [AUTOSAR R25-11 CSM](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_SWS_CryptoServiceManager.pdf)
- The same URL pattern (`https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_<Module>.pdf`) is used for the other modules. Searches surfaced only the CSM URL, so the CryIf, Crypto Driver, KeyM and SecOC file names below are inferred and not verified (see Gaps).
- The SecOC on-the-wire protocol is a separate Foundation document, "AUTOSAR_FO_PRS_SecOcProtocol" (Doc ID 969). The only copy found was an unofficial Scribd mirror of R23-11 — [Scribd mirror](https://www.scribd.com/document/726815191/AUTOSAR-FO-PRS-SecOcProtocol)
- An open-source learning implementation of the AUTOSAR CSM is on GitHub. It is useful for reading C code against the spec — [darvarr/CryptoServiceManager](https://github.com/darvarr/CryptoServiceManager)

**EVITA project (EU FP7, 2008–2011): source of "HSM full / medium / light"**
- EVITA deliverables are PUBLIC on the EU CORDIS server, for example D1.2.6 and D1.2.7 — [CORDIS D1.2.6](https://cordis.europa.eu/docs/projects/cnect/5/224275/080/deliverables/001-EVITAD126.pdf); [CORDIS D1.2.7](https://cordis.europa.eu/docs/projects/cnect/5/224275/080/deliverables/001-EVITAD127.pdf)
- D3.2 is titled "Secure On-Board Architecture Specification" and contains the HSM specification. It was updated based on WP4000 experience, according to a CORDIS quarterly report. No direct D3.2 PDF link was found in the searches — [CORDIS quarterly report](https://cordis.europa.eu/docs/projects/cnect/5/224275/080/deliverables/001-EVITAQ13report1.pdf)
- D2.3 (security requirements) is on Zenodo (PUBLIC) — [Zenodo EVITA D2.3](https://zenodo.org/records/1188418/files/EVITAD2.3v1.1.pdf)
- The EVITA project summary states that the architecture and protocol specifications were published as open specifications — [TRIMIS EVITA summary](https://trimis.ec.europa.eu/system/files/project/documents/20130702_175923_78998_EVITA_ProjectSummary.pdf)
- The three HSM variants protect different things. The full HSM protects external communication (V2X), the medium HSM protects ECU-to-ECU on-board communication, and the light HSM protects communication with sensors and actuators. The source is a project paper hosted at EURECOM (PUBLIC). Rating (2) — [EURECOM paper 3433](https://www.eurecom.fr/publication/3433/download/rs-publi-3433.pdf); [EURECOM 3422](https://www.eurecom.fr/publication/3422/download/rs-publi-3422.pdf)
- "Design, Implementation, and Evaluation of a Vehicular Hardware Security Module" by Marko Wolf and Timo Gendrullis (ESCRYPT) describes the EVITA HSM design. It is hosted on evita-project.org (could not be fetched, unverified). Rating (2) — [evita-project.org WG11.pdf](https://evita-project.org/Publications/WG11.pdf)
- NXP points out that the SHE and EVITA HSM specifications "have not been maintained or updated" as requirements evolved. They are best read as concept or history documents — [NXP Automotive Security white paper](https://NXP.com/docs/en/white-paper/AUTOSECURITYWP.pdf)

**UN R155 / ISO/SAE 21434**
- The full text of UN R155 is PUBLIC as an EU Official Journal PDF (Regulation 2025/5). Only the original UNECE text has legal effect. Rating (2), legal style — [EUR-Lex R155 PDF](https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng/pdf)
- The UK Vehicle Certification Agency has a short, plain-English page on R155/R156. It notes that only vehicle manufacturers get R155 approval and that R155 maps closely to ISO 21434. Rating (1) — [UK VCA](https://www.vehicle-certification-agency.gov.uk/connected-and-automated-vehicles/cyber-security-and-software-updating/)
- UN R155 entered into force in Europe on July 6, 2022 — [NXP blog](https://nxp.com/company/about-nxp/smarter-world-blog/BL-THE-AUTO-INDUSTRY-IS-TAKING-CYBERSECURITY)
- ISO/SAE 21434 is sold by ISO/SAE, and no free full text was found. A free beginner overview is UL's "Automotive cybersecurity for beginners". Another is Keyfactor's compliance-hub page, which summarises the relationship as "R155 mandates a CSMS; 21434 explains how" — [UL](https://ul.com/sis/resources/automotive-cybersecurity-for-beginners); [Keyfactor](https://www.keyfactor.com/compliance-hub/iso-sae-21434/)

### Inferences
- For a beginner, the order is: the SHE spec (short and concrete, and it maps directly onto NXP CSEc and Renesas ICU-S hardware), then an EVITA paper (gives the full/medium/light vocabulary), then CSM/SecOC SWS only when working with AUTOSAR. Read R155/21434 only as overviews, because they cover process, not hardware.
- Free AUTOSAR PDFs come in R19-11 through R25-11 editions. The older editions are fine for learning concepts.

### Gaps
- The exact filenames of the R24-11/R25-11 CryIf (`AUTOSAR_CP_SWS_CryptoInterface.pdf`), Crypto Driver (`AUTOSAR_CP_SWS_CryptoDriver.pdf`), KeyM (`AUTOSAR_CP_SWS_KeyManager.pdf`) and SecOC (`AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf`) documents are inferred from the naming pattern and were not verified. The AUTOSAR "Explanation of Crypto/Security Overview" type documents (EXP/TR) were also not verified.
- No direct link was found for EVITA D3.2 (HSM spec). It may be in the CORDIS deliverables folder under `.../deliverables/001-EVITAD32...pdf`, but this was not confirmed.
- The original HIS SHE text was reportedly also hosted at vector.com, according to a patent reference. This was not confirmed.

## Q2. Silicon vendor HSM material: public vs NDA

### Takeaway
Public material is concept-level everywhere: white papers, blogs, product pages and some application notes. The detailed HSM register and firmware manuals are NDA or secure-files only at NXP (HSE), Infineon (AURIX HSM) and ST (Stellar). NXP has the most public beginner-usable material (CSEc AN5401, S32K3 secure boot AN13465, two white papers). Renesas has a good public blog series on ICU-S/ICU-M, and TI and ST have public security white papers and app notes.

### Cited Findings
**NXP (CSEc on S32K1, HSE on S32K3/S32G)**
- AN5401 explains the S32K1 CSEc module (a SHE implementation) and its use cases: data protection, feature management and secure communication. The AN5401SW example code is on the S32K1 product page. PUBLIC (a community-attachment copy is also linked). Rating (2), the best hands-on starting point if you can get an S32K144 board — [AN5401 copy on NXP community](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/S32K/3002/1/AN5401.pdf); [S32K1 page](https://nxp.com/products/S32K1)
- AN4235 ("circle of trust", CMAC-based firmware verification, written for MPC5646C CSE) follows the same SHE spec. It is referenced in forum posts — [NXP community thread](https://community.nxp.com/t5/S32K/Security-samples-with-SDK-platform-CSEc-drver/td-p/1832950)
- AN13465 is a public S32K3 application note (Rev 1.0, Jan 2026) with a technical overview of the S32K3 security architecture and secure boot — [AN13465](https://www.nxp.com/docs/en/application-note/AN13465.pdf)
- The HSE firmware install note and HSE reference/firmware manual are in "Documentation > Secure Files" and are NDA-gated. An NXP account and NDA may be required — [NXP community](https://community.nxp.com/t5/S32K/Support-Request-for-HSE-Firmware-Installation-Secure-Key-Storage/td-p/2181791)
- The public HSE technology page describes HSE as a dedicated-core security subsystem with AES-256, RSA-4096, ECC-521 and SHA-2 accelerators, communicating with the host through a Messaging Unit — [NXP HSE page](https://www.nxp.com/applications/technologies/security/automotive-security/hardware-security-engine-hse:HARDWARE-SECURITY-ENGINE)
- An NXP public training presentation covers automotive HSE — [TP-TD24-EUF-AUT-T4757](https://www.nxp.com/docs/en/training-presentation/TP-TD24-EUF-AUT-T4757.pdf)
- Unofficial mirrors of NXP training decks exist ("S32K3xx Security Overview and Bring Up Training" and "S32K3 HSE Training"). They are UNOFFICIAL and should be checked against NXP's portal — [mirror 1](https://chenzch.github.io/NXPMCUFAQ/S32K3/S32K3xx_Security_Overview_and_Bring_Up_Training.pdf); [mirror 2](https://chenzch.github.io/NXPMCUFAQ/S32K3/S32K3%20HSE%20Training.pdf)
- NXP public white papers: "Automotive Security" (AUTOSECURITYWP), which explains SHE/HSM and notes that the SHE/EVITA specs are no longer maintained, and "Security Subsystems". Both are PUBLIC. Rating (1–2) — [AUTOSECURITYWP](https://NXP.com/docs/en/white-paper/AUTOSECURITYWP.pdf); [Security-Subsystems-WP](https://NXP.com/docs/en/white-paper/Security-Subsystems-WP.pdf)

**Infineon AURIX TC3xx/TC4x**
- Infineon has a public Knowledge Base article, "What is the difference between TPM and AURIX HSM" (KA-01497). It is short and very beginner friendly (1) — [Infineon community KBA](https://community.infineon.com/t5/Knowledge-Base-Articles/What-is-the-difference-between-TPM-and-AURIX-HSM-KA-01497/ta-p/357643)
- The AURIX security solutions page explains that the HSM is a separate, firewalled compute and storage unit where keys are generated and stored, enabling secure boot, secure flashing and secure debug. It also says TC4x adds a "cybersecurity cluster" aimed at ISO 21434 / UNECE WP.29. PUBLIC (1) — [AURIX security solutions](https://www.infineon.com/cms/jp/product/microcontroller/32-bit-tricore-microcontroller/aurix-security-solutions/); [Infineon automotive cybersecurity](https://infineon.com/cms/en/product/promopages/automotive-cybersecurity); [Infineon car security](https://www.infineon.com/car-security)
- The Infineon cybersecurity page lists a guide, "Increase security in automotive ECUs using 32-bit microcontroller AURIX – Guide to Automotive Cybersecurity" (2020). Its contents and access were not verified — [Infineon automotive cybersecurity](https://infineon.com/cms/en/product/promopages/automotive-cybersecurity)
- The AURIX HSM detailed documentation is not public. Infineon partners with ETAS/ESCRYPT (CycurHSM) for HSM firmware, and that pairing received NIST CAVP certification in 2023 — [Infineon press 2023](https://infineon.com/cms/en/about-infineon/press/market-news/2023/INFATV202311-029.html); [Infineon press 2017](https://infineon.com/cms/en/about-infineon/press/market-news/2017/INFATV201712-015.html)

**Renesas RH850 (ICU-S / ICU-M)**
- The Renesas blog series "Achieving Root of Trust / Secure Boot in Automotive RH850 and R-Car devices" (Satoshi Yamanaka) is PUBLIC. It explains that ICU-S ≈ EVITA light and ICU-M ≈ EVITA medium. With ICU-S, secure-boot code runs on the main CPU. ICU-M has its own processor (ICUP), and application software cannot directly reach its crypto accelerators or secure flash. Both can do SHE-based secure boot, and ICU-M can also do signature-based verification. Rating (1–2), very good for beginners — [Renesas blog part 2](https://www.renesas.com/en/blogs/achieving-root-trust-secure-boot-automotive-rh850-and-r-car-devices-part-2)
- Renesas automotive security overview pages list an ICU-S driver and an ICU-M firmware package. Hardware manuals and ICU-M details are not public (gaps) — [Renesas automotive security](https://www.renesas.com/en/key-technologies/security/automotive-security); [Renesas automotive IoT security](https://www.renesas.com/sg/en/application/technologies/iot-security/automotive-iot-security)

**STMicroelectronics**
- AN5156, "Introduction to security for STM32 MCUs", is PUBLIC and a very beginner-friendly general embedded-security primer (1): threats, root of trust, secure boot, TrustZone and crypto — [AN5156](https://www.st.com/resource/en/application_note/an5156-introduction-to-security-for-stm32-mcus-stmicroelectronics.pdf)
- AN5447 covers secure boot and secure firmware update on TrustZone STM32 (based on MCUboot). AN6007 is "Getting started with STiRoT" (immutable root of trust) for STM32H5. Both are PUBLIC (2). There is also a public ST wiki page on Secure Boot for STM32H5 — [AN5447](https://www.st.com/resource/en/application_note/an5447-overview-of-secure-boot-and-secure-firmware-update-solution-on-arm-trustzone-stm32-microcontrollers-stmicroelectronics.pdf); [AN6007](https://www.st.com/resource/en/application_note/an6007-getting-started-with-stirot-st-immutable-root-of-trust-for-stm32h5-mcus-stmicroelectronics.pdf); [ST wiki](https://wiki.st.com/stm32mcu/wiki/Security:Secure_Boot_for_STM32H5)
- No public Stellar (SR5/SR6) HSE application note was found. Some ST security notes are not public (AN5391 was cited as not publicly available) — [search finding, ST results](https://www.st.com/resource/en/application_note/an5156-introduction-to-security-for-stm32-mcus-stmicroelectronics.html)

**Texas Instruments**
- SPRY339, "Security Enablers on Jacinto 7 Processors" (TDA4x/DRA8x, Jan 2021), is a PUBLIC white paper. It describes a dedicated security processor (HSM-like), secure boot, key handling and debug security (2) — [TI SPRY339](https://ti.com/lit/SPRY339)
- SPRADO0, "Enabling Cybersecurity for High Performance Real-Time Control Systems" (F29H85x C2000 MCUs, Nov 2024), is a PUBLIC white paper that covers secure execution environments and debug security — [TI SPRADO0](https://ti.com/document-viewer/lit/html/sprado0)
- TI lists third-party HSM firmware offerings (ETAS CycurSoC, and others) on tool pages — [ETAS-3P-CYCUR-SOC](https://www.ti.com/tool/ETAS-3P-CYCUR-SOC); [PWRT-3P-HSM-SWS](https://www.ti.com/tool/PWRT-3P-HSM-SWS)

**Microchip**
- The CryptoAutomotive TA100/TA101 are external "HSM" companion chips for secure boot and CAN message authentication. The product page is PUBLIC — [Microchip CryptoAutomotive](https://www.microchip.com/en-us/products/security/security-ics/cryptoautomotive-security-ics); [Microchip automotive security](https://www.microchip.com/en-us/solutions/automotive-and-transportation/automotive-products/automotive-security?utm_bu=scg)
- Microchip runs a free "Shields Up" security webinar series covering CryptoAuthentication ICs such as the ATECC608. Registration may be required — [Microchip Shields Up](https://www.microchip.com/en-us/education/technical-learning-center/webinars/shields-up-webinar-series)

### Inferences
- The best "hands-on + public docs" path for a beginner is NXP S32K144 CSEc (AN5401 + SHE spec). An alternative is a cheap STM32 with ST's AN5156/AN5447. Both work without NDA, and the SHE commands are simple. AURIX/HSE/Stellar HSM programming generally needs NDA documents and commercial firmware.
- Vendor "white papers" are partly marketing. They are good for vocabulary but should be cross-checked with specs.

### Gaps
- No public AURIX HSM application note with technical depth was found. The 2020 Infineon guide was not opened.
- No public Stellar HSE document was found.
- No public Renesas ICU-M white paper PDF was found, only the blogs.
- No TI TMS570/Hercules HSM-specific document was found.
- NXP AN4234 could not be confirmed. AN4235 is the CSE "circle of trust" note, according to forum references.

## Q3. Tool/security-vendor learning material (Vector, ETAS/ESCRYPT, Elektrobit, wolfSSL, etc.)

### Takeaway
Within the search budget I could not confirm a specific free Vector or ETAS HSM e-learning or white-paper URL. Their product pages (MICROSAR HSM, CycurHSM) are public but marketing-level. The most accessible free vendor learning content on automotive HSMs found was wolfSSL's webinars and blog posts, together with the open-source wolfHSM, which supports AURIX TC3xx/TC4xx and NXP S32K3 HSE.

### Cited Findings
- Vector's public cybersecurity application page describes MICROSAR HSM: crypto services, secure key storage and secure boot support. It is marketing-level (1) — [Vector cybersecurity](https://www.vector.com/en/industries/automotive/application-areas/cybersecurity/)
- ESCRYPT/ETAS CycurHSM is an HSM firmware stack that uses the MCU's HSM as trust anchor, with features such as secure boot, secure in-vehicle communication and secure flashing. The public descriptions come via NIST CAVP and distributor pages — [NIST CAVP listing](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=16835); [Macnica ETAS page](https://www.macnica.co.jp/en/business/semiconductor/manufacturers/etas/products/140509/)
- wolfSSL has free webinars, including "Automotive Hardware Security Modules: Functionality, Design, and Applications" (covers AUTOSAR, SHE and PKCS#11 usage) and "Getting Started with wolfHSM for Automotive". wolfHSM supports AURIX TC3xx, TC4xx and S32K3 HSE. Registration is required for webinar recordings (2) — [wolfSSL HSM webinar](https://www.wolfssl.com/live-webinar-automotive-hardware-security-modules-functionality-design-and-applications/); [Getting Started with wolfHSM](https://www.wolfssl.com/getting-started-with-wolfhsm-for-automotive/); [wolfHSM product](https://www.wolfssl.com/products/wolfhsm/); [wolfHSM TC4xx](https://www.wolfssl.com/wolfhsm-now-supports-the-infineon-aurix-tc4xx/); [wolfSSL S32K3 HSE](https://www.wolfssl.com/nxp-s32k3-hardware-security-engine-hse-support-using-wolfssl/)
- An on-demand webinar "Designing Secure Automotive HSM Solutions" is listed on Tech Briefs / Mobility Engineering Tech. Registration is likely needed — [Tech Briefs](https://www.techbriefs.com/component/content/article/53681-designing-secure-automotive-hsm-solutions)
- The Arm white paper "Architecting secure automotive systems" and a related Arm community blog are PUBLIC and explain where HSMs sit in automotive SoCs (2) — [Arm white paper](https://www.arm.com/resources/white-paper/architecting-secure-auto-systems); [Arm blog](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/architecting-secure-automotive-systems)

### Inferences
- The wolfHSM GitHub source is one of the few openly readable implementations of an automotive HSM client/server split. It is useful for a C programmer to study after reading the concepts.

### Gaps
- Not verified: Vector KnowledgeBase / Vector e-learning "Automotive Security" course URLs, Vector YouTube HSM/SecOC webinars, ETAS "CycurHSM" white paper PDFs, Elektrobit (EB tresos / EB zoneo / Argus) HSM material, and Lauterbach HSM debug app notes. Searches returned no direct hits, and these sites should be checked manually (vector.com/int/en/know-how, etas.com, elektrobit.com, lauterbach.com).

## Q4. Beginner-friendly explanatory articles

### Takeaway
Good beginner explanations come from a few vendor KBAs and blogs (Infineon TPM-vs-HSM, Renesas ICU blog, NXP white paper, ST AN5156) and from free university theses and recent arXiv papers. LinkedIn and vendor blog posts are useful for intuition but are not neutral.

### Cited Findings
- arXiv "Automotive HSMs – Architectural Challenges and Security Implications" is PUBLIC and recent (arXiv ID 2608.x, i.e., Aug 2026). It describes HSMs as isolating signature verification and crypto into physically independent processors, and explains secure boot as verifying authenticity and integrity, typically without encrypting firmware. Rating (2) — [arXiv 2608.25216](https://arxiv.org/pdf/2608.25216)
- Politecnico di Torino master's theses on automotive HSM/secure boot are PUBLIC PDFs. Theses usually include gentle background chapters — [PoliTo thesis 27682](https://webthesis.biblio.polito.it/27682/1/tesi.pdf); [PoliTo thesis 39714](https://webthesis.biblio.polito.it/39714/1/tesi.pdf)
- A LinkedIn article "SHE vs HSM vs HSE: Understanding the Evolution of Automotive Hardware Security" gives the evolution story. It is a vendor-style simplification, not a standard — [LinkedIn (vn)](https://vn.linkedin.com/in/duyquanle)
- The book chapter "Automotive-Grade Secure Hardware" in *Building Secure Cars* (Wiley, 2021) is paid/O'Reilly and not free — [O'Reilly](https://oreilly.com/library/view/building-secure-cars/9781119710745/c03.xhtml)

### Gaps
- Blog-level "SecOC explained" articles were not searched within budget.

## Q5. Related embedded security hardware (TPM 2.0, secure elements, TrustZone/PSA) and how they relate to HSMs

### Takeaway
A TPM, a secure element (SE) and an automotive HSM are all "roots of trust" holding keys in protected hardware. The TPM is a standardized (TCG), usually discrete chip with a fixed command set. An SE (ATECC608, SE050, Microchip TA100) is an external tamper-resistant chip. An automotive HSM is usually an on-chip security core inside the MCU, firmware-programmable, fast enough for real-time CAN/SecOC MACs. TrustZone/PSA is CPU-level isolation (software root of trust), not a separate crypto core.

### Cited Findings
- TCG "Trusted Platform Module 2.0: A Brief Introduction" (2019, 4 pages) is PUBLIC and covers discrete, integrated, firmware, software and virtual TPMs. Rating (1) — [TCG resource page](https://trustedcomputinggroup.org/trusted-platform-module-2-0-brief-introduction/); [mirror PDF](https://dcmpx.remotevs.com/org/trustedcomputinggroup/SL/wp-content/uploads/2019_TCG_TPM2_BriefOverview_DR02web.pdf)
- The TPM 2.0 Library Spec Part 1 (Architecture) is a heavy reference (3). A copy is hosted at a university site — [tpm2-part1-architecture](https://www.cs.wm.edu/~smherwig/readings/manuals/tcg/tpm2-part1-architecture.pdf)
- *A Practical Guide to TPM 2.0* (Apress, open access) is downloadable from Springer as a free PDF (2) — [Springer PDF](https://rd.springer.com/content/pdf/10.1007/978-1-4302-6584-9.pdf)
- Infineon KBA explains TPM vs AURIX HSM (1) — [Infineon KBA-01497](https://community.infineon.com/t5/Knowledge-Base-Articles/What-is-the-difference-between-TPM-and-AURIX-HSM-KA-01497/ta-p/357643)
- Infineon also sells a discrete V2X HSM (SLS37), an example of an external "HSM full"-class chip — [Infineon SLS37 V2X HSM](https://www.infineon.com/cms/en/product/security-smart-card-solutions/security-controllers/sls-37/sls37-v2x-hsm/)
- Microchip TA100/TA101 are "external HSM" secure elements for automotive secure boot and CAN authentication — [Microchip CryptoAutomotive](https://www.microchip.com/en-us/products/security/security-ics/cryptoautomotive-security-ics)
- ST AN5447 / AN5156 explain TrustZone-based secure boot (MCUboot/TF-M style) on STM32 — [AN5447](https://www.st.com/resource/en/application_note/an5447-overview-of-secure-boot-and-secure-firmware-update-solution-on-arm-trustzone-stm32-microcontrollers-stmicroelectronics.pdf); [AN5156](https://www.st.com/resource/en/application_note/an5156-introduction-to-security-for-stm32-mcus-stmicroelectronics.pdf)

### Inferences
- Data-center HSMs (Thales Luna, AWS CloudHSM, and similar) are network appliances for PKI and banking keys accessed through PKCS#11. Automotive HSMs are tiny on-chip cores under cost, power and real-time constraints. This contrast is from general knowledge and was not sourced in this research.
- For someone learning embedded Linux: TPM 2.0 (tpm2-tools) and SE050/ATECC608 on a Raspberry Pi-class board are the cheapest hands-on ways to practise "keys in hardware". The concepts transfer to automotive HSMs.

### Gaps
- PSA Certified (psacertified.org) documents and NXP SE050 app notes (e.g., AN12413) were not verified in this session. ATECC608 automotive app note was not found.

## Suggested reading order for a beginner (synthesis from the findings above)
1. Infineon KBA "TPM vs AURIX HSM" and ST AN5156: vocabulary such as root of trust, secure boot and key storage.
2. NXP white paper AUTOSECURITYWP and the Renesas ICU-S/ICU-M blog: what an automotive HSM/SHE is, and the EVITA light/medium idea.
3. The AUTOSAR SHE spec (TR SecureHardwareExtensions) alongside NXP AN5401 (CSEc): concrete commands, key slots, CMAC secure boot. Try it on an S32K144 if possible.
4. The EVITA paper (EURECOM 3433) and the arXiv 2026 HSM survey: full/medium/light and modern HSM architecture.
5. NXP AN13465 (S32K3 HSE secure boot) and the TI Jacinto 7 white paper: modern HSE/SoC security.
6. Only then the AUTOSAR CSM/SecOC SWS (reference), UN R155 text and the UK VCA page (process context), and TCG TPM brief and wolfHSM (related hardware and open-source code).
