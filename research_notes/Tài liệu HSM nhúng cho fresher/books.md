# Books for Learning Embedded/Automotive HSM (beginner / fresh graduate)

Research date: 2026-12-03. Reader profile: C + MCU experience (AGV robot), learning embedded Linux, no crypto background, reads English.
Note: www.oreilly.com could not be fetched directly in this session (network block); O'Reilly/Packt details below come from search-result snippets of those pages, not full-page reads. Amazon review pages were not reached; reader opinions come from Goodreads/IEEE/Hackaday/publisher blurbs.

## Q1. Which books specifically cover automotive or embedded HSMs? (verified existence, edition, HSM-related chapters)

### Takeaway
The single best "HSM in a car" book for a beginner is Dennis Kengo Oka's *Building Secure Cars* (Wiley, 2021), which has a dedicated Chapter 3 "Automotive-Grade Secure Hardware" (types of HSMs, root of trust, secure boot, secure flashing, debug access). Ahmad Nasser's *Automotive Cybersecurity Engineering Handbook* (Packt, 2023) is the newer complement that ties HSM/secure boot to ISO/SAE 21434 and UN R155. Most other "embedded security" books are older (2008–2012) or attack-focused.

### Cited Findings

**Tier B – core embedded/automotive books that cover HSMs**

- **Building Secure Cars: Assuring the Automotive Software Development Lifecycle** — Dennis Kengo Oka; John Wiley & Sons, Hoboken NJ, 2021, 1st edition (only edition); print ISBN 9781119710745, ~320 pp. — [TAMU library catalog](https://libcat.library.tamu.edu/Record/in00004687310); [MPDL ebooks record](https://ebooks.mpdl.mpg.de/ebooks/Record/EB002012254)
  - Chapter 3 "Automotive-Grade Secure Hardware": 3.1 Need for Automotive Secure Hardware; 3.2 Different Types of HSMs; 3.3 Root of Trust: Security Features Provided by Automotive HSM (secure boot, secure in-vehicle communication, host flashing, debug access, logging) — [O'Reilly ch.3 listing](https://oreilly.com/library/view/building-secure-cars/9781119710745/c03.xhtml); ToC fragments via [TUM catalog](https://search.ub.tum.de/vufind/Record/DE-604.BV047308145)
  - Book "provides some background on automotive hardware security modules (HSMs) that serve as the root of trust" — [O'Reilly ch.13 summary](https://www.oreilly.com/library/view/building-secure-cars/9781119710745/c13.xhtml)
  - Also covers security testing automation in the SDLC (ch.4+) and ch.12 continuous monitoring, vulnerability management, incident response, secure OTA updates — [TUM catalog](https://search.ub.tum.de/vufind/Record/DE-604.BV047308145)
  - Not free; available on Perlego / O'Reilly subscription and as eBook — [Perlego](https://www.perlego.com/book/2387699/building-secure-cars-assuring-the-automotive-software-development-lifecycle-pdf)

- **Automotive Cybersecurity Engineering Handbook: The automotive engineer's roadmap to cyber-resilient vehicles** — Dr. Ahmad MK Nasser; Packt, October 2023, 392 pp, ISBN 9781801076531. Author described as principal security architect for NVIDIA's autonomous-driving software platform. — [O'Reilly listing](https://www.oreilly.com/library/view/-/9781801076531/); [AbeBooks](https://www.abebooks.co.uk/9781801076531/Automotive-Cybersecurity-Engineering-Handbook-engineers-1801076537/plp)
  - Focus on compliance with ISO/SAE 21434 and UNECE R155/R156; chapters on threat landscape, standards, functional-safety interaction — [O'Reilly Part 1](https://www.oreilly.com/library/view/automotive-cybersecurity-engineering/9781801076531/B17055_Part_1.xhtml)
  - Ch.2 "Cybersecurity basics for automotive use cases" (crypto basics) — [Packt ch.2](https://packtpub.com/en-ro/product/automotive-cybersecurity-engineering-handbook-9781801076531/chapter/chapter-2-cybersecurity-basics-for-automotive-use-cases-3/section/summary-summary)
  - Ch.8 Vehicle-level security controls; Ch.9 ECU-level security controls — HSM used to sign software images/calibration sets and to generate key pairs; Part 3 covers multi-stage secure boot, hypervisor virtualization, OS isolation — [Packt ch.8](https://www.packtpub.com/en-cl/product/automotive-cybersecurity-engineering-handbook-11-9781801076531/chapter/chapter-8-vehicle-level-security-controls); [Packt ch.9](https://packtpub.com/en-cl/product/automotive-cybersecurity-engineering-handbook-9781801076531/chapter/chapter-9-ecu-level-security-controls-12/section/summary-summary); [O'Reilly Part 3](https://www.oreilly.com/library/view/automotive-cybersecurity-engineering/9781801076531/B17055_Part_3.xhtml)
  - Example code on GitHub (PacktPublishing) — [Packt preface](https://subscription.packtpub.com/book/security/9781801076531/pref/preflvl1sec05/download-the-example-code-files)

- **Building Secure Automotive IoT Applications** — Dr. Dennis Kengo Oka, Sharanukumar Nadahalli, Jeff Yost, Ram Prasad Bojanki; Packt, August 2024, ~358–360 pp, ISBN 9781835465509. — [O'Reilly listing](https://www.oreilly.com/library/view/-/9781835465509/); [Packt "who this book is for"](https://packtpub.com/en-au/product/building-secure-automotive-iot-applications-9781835465509/chapter/preface-pref/section/who-this-book-is-for-preflvl1sec02); also on [Leanpub](https://leanpub.com/buildingsecureautomotiveiotapplications)
  - Detailed chapter-level HSM coverage NOT verified (only part listings seen).

- **Embedded Systems Security: Practical Methods for Safe and Secure Software and Systems Development** — David Kleidermacher & Mike Kleidermacher; Newnes (Elsevier), 2012 (Apr 2012), 396 pp, ISBN 9780123868862. David K. was CTO of Green Hills Software. — [Elsevier shop](https://shop.elsevier.com/books/embedded-systems-security/kleidermacher/978-0-12-386886-2); [MPDL record](https://ebooks.mpdl.mpg.de/ebooks/Record/EB001919334/Description)
  - Covers data-protection protocols, networking, cryptography ("embedded cryptography"), system architecture, hypervisors, OS, storage; "short and to-the-point real case studies" — [O'Reilly listing](https://www.oreilly.com/library/view/embedded-systems-security/9780123868862/); [Bookshop.org](https://bookshop.org/a/13627/9780123868862)
  - Only one edition (2012) → dated (pre-ISO 21434, pre-PQC), but still useful on secure-OS/architecture thinking.

- **Automotive Cybersecurity: Security-Bausteine für Automotive Embedded Systeme** — Manuel Wurm; Springer Vieweg, April 2022, ISBN 978-3-662-64227-6, DOI 10.1007/978-3-662-64228-3. **German language.** Describes technical security building blocks at every architecture level from the ECU outward; references SHE spec and V2X HSM protection profiles. — [Springer/Apress page](https://www.apress.com/gp/book/9783662642276); [Springer chapter 5](https://link.springer.com/chapter/10.1007/978-3-662-64228-3_5)
  - Dedicated HSM chapter not confirmed. Not suitable for this reader unless they read German.

**Tier C – attack-focused / older / specialized automotive books**

- **The Car Hacker's Handbook: A Guide for the Penetration Tester** — Craig Smith; No Starch Press, March 2016, 304 pp (expansion of a 2014 free e-book). — [No Starch](https://nostarch.com/carhacking); [SAE Mobilus](https://saemobilus.sae.org/books/car-hackers-handbook-a-guide-penetration-tester-b-981)
  - Free (legal) online version of the earlier 2014 edition at OpenGarages (Craig Smith offered it free; downloaded 300,000 times in 4 days) — [OpenGarages handbook](https://opengarages.org/handbook/ebook/); [Gigazine](https://gigazine.net/gsc_news/en/20180210-car-haker-handbook). Archive.org PDF copies of the 2016 book exist but legality unverified — avoid.
  - Teaches CAN bus, diagnostics, ECU hacking from attacker side; good motivation for why HSMs exist. Dated (2016; pre-21434).

- **Offensive Automotive Cybersecurity** — Dr. Ahmad MK Nasser & Dr. Dennis Kengo Oka; Packt, 2026 (listed May 2026), ISBN 9781836648635. Expects basic understanding of cybersecurity, embedded systems and networking. — [Packt preface](https://subscription.packtpub.com/book/security/9781836648635/pref/preflvl1sec01/preface); [reference-global](https://reference-global.com/book/9781836648628); [O'Reilly listing](https://www.oreilly.com/library/view/offensive-automotive-cybersecurity/9781836648635/)
  - Newest title found; full ToC/HSM coverage not verified.

- **Automotive Cyber Security: Introduction, Challenges, and Standardization** — Shiho Kim & Rakesh Shrestha; Springer Singapore, 2020, 1st ed., ISBN 9789811580529. Chapters incl. in-vehicle networking, AUTOSAR embedded security, cyber security for ECU, in-/inter-vehicle communication security. — [SpringerProfessional](https://www.springerprofessional.de/en/automotive-cyber-security/18414380); [TAMU catalog](https://libcat.library.tamu.edu/Record/in00004431382/Description)
  - No dedicated HSM chapter seen in snippets.

- **Embedded Security in Cars: Securing Current and Future Automotive IT Applications** — eds. Kerstin Lemke, Christof Paar, Marko Wolf; Springer, hardcover Nov 2005 / eBook 2006 (ISBN 978-3-540-28384-3). "First of its kind"; chapters on secure software flashing, immobilizers, digital tachographs, in-vehicle communication, side-channel attacks, automotive DRM. — [Springer](https://link.springer.com/10.1007/3-540-28428-1); [Univ. Patras ToC](https://find.library.upatras.gr/Record/978-3-540-28428-4/TOC?lng=en)
  - Described as "an accessible, non-mathematical introduction" — [Goodreads](https://www.goodreads.com/book/show/854050); IACR book review exists — [IACR review PDF](https://iacr.org/books/2010_sp_LemkePaarWolf_Embedded%20Security%20in%20Cars.pdf)
  - Historically important (EVITA-era authors), but very outdated (2006).

- **Practical Embedded Security: Building Secure Resource-Constrained Systems** — Timothy Stapko; Elsevier/Newnes, 2008 (©2008; some listings Oct 2007), ~284 pp, ISBN 9780750682152. Covers SSL, wireless protocols, choosing/optimizing crypto for constrained systems; PIC and Rabbit case studies. — [Elsevier shop](https://shop.elsevier.com/books/practical-embedded-security/stapko/978-0-7506-8215-2); [TAMU catalog](https://libcat.library.tamu.edu/Record/in00002433972)
  - **Outdated** (2008, old MCUs, no HSM/TrustZone/21434 content). Flag as skip/low priority.

- **Automotive Cybersecurity: An Introduction to ISO/SAE 21434** — David Ward & Paul Wooderson (HORIBA MIRA; Ward was SAE expert on the ISO/SAE 21434 JWG); SAE International, 2021, 1st ed., ~104 pp, SAE code R-495. Covers defining cybersecurity for automotive cyber-physical systems, establishing a company cybersecurity process, assurance/certification. — [SAE Mobilus R-495](https://saemobilus.sae.org/content/r-495); [Schweitzer](https://www.schweitzer-online.de/en/buch/Ward/Automotive-Cybersecurity/9781468600803/A63511428/)
  - Process/standard book, not HSM hardware. Short → good quick primer on ISO 21434. ISBN differs by listing (978-1-4686-0080-3 vs -0081-0, likely print vs ebook).

**Background on HSM/SHE/EVITA (from project docs, for context):** EVITA specified three HSM variants (full, medium, light); HIS specified SHE, a crypto accelerator with secure key storage based on the EVITA HSM-light. — [EVITA HSM paper](https://evita-project.org/Publications/WG11.pdf); [NXP automotive security white paper](https://www.nxp.com/docs/en/white-paper/AUTOSECURITYWP.pdf)

### Inferences
- For "HSM in automotive ECUs" specifically, Oka (2021) ch.3 + Nasser (2023) ch.8–9 together cover the topic best among published books; no book found is devoted entirely to automotive HSM/SHE — that detail lives in vendor app notes (NXP, Infineon AURIX, Renesas), the EVITA deliverables, and the SHE spec.
- Oka's book is the most beginner-friendly of the automotive ones (process-oriented, moderate length); Nasser's is broader and more engineering-handbook style (medium difficulty).
- Kleidermacher (2012) and Stapko (2008) are the only "embedded security" classics but are dated; recommend reading selectively.

### Gaps
- No full ToC for *Building Secure Automotive IoT Applications* or *Offensive Automotive Cybersecurity*; HSM coverage unverified.
- Could not verify Kleidermacher's exact chapter on secure boot/TPM/key storage (ToC only partly seen).
- Did not verify *Hacking Connected Cars* (Alissa Knight, Wiley 2020) or *Practical IoT Hacking* (No Starch) — not researched due to tool-call budget.
- Amazon star ratings/reviews were not retrieved for any title.

## Q2. Which beginner-friendly cryptography / hardware-security books best prepare a reader to understand what an HSM does?

### Takeaway
Tier A foundation: *Understanding Cryptography* 2nd ed. (Paar, Pelzl, Güneysu, Springer 2024) paired with Paar's free 23–24 recorded lectures is the most beginner-friendly path for symmetric/asymmetric crypto, hashing, MACs and key establishment; *Serious Cryptography* 2nd ed. (No Starch, 2024/25) and *Real-World Cryptography* (Manning, 2021, with a dedicated "Hardware cryptography" chapter on secure elements/HSM/TPM/TEE) are excellent practical companions.

### Cited Findings

**Tier A – foundation (read first)**

- **Understanding Cryptography: From Established Symmetric and Asymmetric Ciphers to Post-Quantum Algorithms (2nd ed.)** — Christof Paar, Jan Pelzl, Tim Güneysu; Springer Berlin Heidelberg, 2024 (hardcover 16 May 2024, eBook 15 May 2024), XXI + 543 pp, ISBN 978-3-662-69006-2. — [SpringerLink](https://link.springer.com/978-3-662-69006-2); [Springer](https://www.springer.com/book/9783662690079)
  - New in 2nd ed.: post-quantum cryptosystems chapter, SHA-3 chapter, updates covering 15 years of developments — [Springer](https://www.springer.com/book/9783662690079); [RUB/CASA press release](https://casa.rub.de/en/news/casa/news/understanding-cryptography-springer-releases-second-edition-of-the-most-widely-used-cryptography-textbook) (calls it "the most widely used cryptography textbook")
  - 1st edition (2010) — [SpringerLink 1st ed.](https://link.springer.com/doi/10.1007/978-3-642-04101-3)
  - **Free companion:** videos of a two-semester course (from intro through key establishment), also on YouTube; slides/notes on authors' site — [crypto-textbook.com movies](https://crypto-textbook.com/movies.php); lecture count given as 23 (site) vs 24 (RUB) — [RUB open](https://open.ruhr-uni-bochum.de/index.php/suche?title=ecc)
  - Difficulty: beginner–intermediate (engineering-oriented, minimal math assumed); prerequisite: basic algebra.

- **Serious Cryptography: A Practical Introduction to Modern Encryption, 2nd Edition** — Jean-Philippe Aumasson (co-designer of BLAKE2/BLAKE3/SipHash); No Starch Press, August 2024 per No Starch (copyright 2025; some retailers Nov 2024), 376 pp, ISBN 9781718503847. New chapter on cryptocurrency/blockchain protocols; thoroughly updated. — [No Starch](https://nostarch.com/SeriousCrypto); [Penguin Random House](https://penguinrandomhouse.com/books/762965/serious-cryptography-2nd-edition-by-jean-philippe-aumasson)
  - Reviews: Sven Dietrich (IEEE Cipher, Nov 2024) — mixes explanation with technical detail, will keep it as reference — [IEEE Cipher](https://www.ieee-security.org/Cipher/BookReviews/2024/Aumasson-by-dietrich.html); Ben Rothke (Goodreads, Jan 2025) says the update is worth having, written primarily for developers — [Goodreads](https://www.goodreads.com/book/show/210454225.Serious_Cryptography__2nd_Edition_A_Practical_Introduction_to_Modern_Encryption); Yehuda Lindell blurb "enjoyable introduction" — [Penguin AU](https://www.penguin.com.au/books/serious-cryptography-2nd-edition-9781718503847)
  - Difficulty: beginner–intermediate; less hand-holding than Paar but more practical.

- **Real-World Cryptography** — David Wong; Manning, 2021, ISBN 9781617296710. Ch.13 "Hardware cryptography": smart cards & secure elements, hardware security modules, TPMs, TEEs. Described as aimed at beginners. — [Manning livebook ch.13](https://livebook.manning.com/book/real-world-cryptography/chapter-13); [O'Reilly](https://oreilly.com/library/view/real-world-cryptography/9781617296710)
  - Author's free blog post "HSM vs TPM vs secure enclave": an HSM is essentially a larger secure element; a TPM 2.0 is a secure MCU with hardware RNG, secure memory, crypto ops, tamper resistance; hardware is "not a panacea" — [cryptologie.net](https://cryptologie.net/posts/hardware-solutions-to-highly-adversarial-environments-part-2-hsm-vs-tpm-vs-secure-enclave/)
  - Manning livebook lets you read parts free online.

**Tier B/C – hardware-security / root-of-trust books**

- **The Hardware Hacking Handbook: Breaking Embedded Security with Hardware Attacks** — Jasper van Woudenberg & Colin O'Flynn; No Starch Press, 2021, ISBN 9781593278748. Hands-on labs (fault injection, side-channel power analysis); ChipWhisperer helpful but not required. — [Penguin Random House](https://penguinrandomhouse.com/books/564697/the-hardware-hacking-handbook-by-colin-oflynn-and-jasper-van-woudenberg); [No Starch](https://www.nostarch.com/hardwarehacking)
  - Hackaday (2022): "one of the more complete introductions", theory useful even without equipment — [Hackaday](https://hackaday.com/2022/08/05/books-you-should-read-the-hardware-hackers-handbook); O'Reilly labels it intermediate-to-advanced — [O'Reilly](https://oreilly.com/library/view/the-hardware-hacking/9781098129835)
  - Relevance: explains WHY keys must live in an HSM/secure element (side-channel, fault attacks on MCUs). Good fit for someone with MCU experience.

- **A Practical Guide to TPM 2.0: Using the New Trusted Platform Module in the New Age of Security** — Will Arthur, David Challener (with Kenneth Goldman); Apress (ApressOpen), 2015, ISBN 978-1-4302-6583-2. **FREE / open access** (ApressOpen free noncommercial license). — [SpringerLink (free)](https://link.springer.com/book/10.1007/978-1-4302-6584-9); [OAPEN PDF](https://library.oapen.org/handle/20.500.12657/28157); [DOAB](https://directory.doabooks.org/handle/20.500.12854/56804); [TCG announcement](https://trustedcomputinggroup.org/apress-trusted-computing-group-members-ibm-intel-corporation-johns-hopkins-university-release-new-book-practical-guide-tpm-2-0-using-trusted-platform-module-ne/)
  - Ch.2 "Basic Security Concepts" is a good crypto primer in hardware context — [Springer ch.2](https://link.springer.com/chapter/10.1007/978-1-4302-6584-9_2)
  - TPM is the PC/server analogue of an automotive HSM; concepts (key hierarchy, sealed storage, attestation, measured boot) transfer. Caution: freecomputerbooks.com page lists wrong authors.
  - Difficulty: intermediate; dated 2015 but TPM 2.0 is still current.

**Tier C – advanced / reference**

- **Trusted Execution Environments** — Carlton Shepherd & Konstantinos Markantonakis; Springer Cham, 2024, 1st ed., ISBN 978-3-031-55560-2 (eBook 978-3-031-55561-9), ~196–224 pp. Covers smart cards, CPU protection rings, building TEEs from TPM, Arm TrustZone, Intel SGX, enclave computing, deployment issues and attacks. Aimed at practitioners/researchers. — [Royal Holloway](https://pure.royalholloway.ac.uk/en/publications/trusted-execution-environments/); [TUM catalog](https://search.ub.tum.de/vufind/Record/DE-604.BV049901589); [Schweitzer](https://www.schweitzer-online.de/en/buch/Shepherd/Trusted-Execution-Environments/9783031555602/A69685077/)

### Inferences
- Suggested reading order for this reader: (1) Paar lectures + *Understanding Cryptography* ch. on AES, hash, MAC, RSA/ECC, key establishment → (2) *Real-World Cryptography* ch.13 or Wong's blog for HSM/TPM/SE vocabulary → (3) Oka *Building Secure Cars* ch.3 → (4) Nasser handbook → (5) *Hardware Hacking Handbook* / TPM 2.0 guide / TEE book as depth.
- CMAC (key for SHE/AUTOSAR SecOC) is covered in general-crypto books under MACs; Paar/Aumasson are the most accessible sources for it (chapter-level verification of "CMAC" not done).

### Gaps
- Did not verify free texts *Crypto 101* or Boneh–Shoup *A Graduate Course in Applied Cryptography* (both widely cited free resources) within budget.
- Did not verify whether Paar's slides are free downloads (site says they are "provided").
- Did not verify *Cryptography Engineering* (Ferguson/Schneier/Kohno, 2010) or *Hardware Security: A Hands-on Learning Approach* (Bhunia/Tehranipoor).

## Q3. Newer (2023–2026) books, free/legal online books, and Vietnamese-language books

### Takeaway
Newest relevant titles: Nasser 2023, Oka et al. 2024, Paar 2nd ed. 2024, Serious Cryptography 2nd ed. 2024/25, Shepherd TEE 2024, and Nasser & Oka *Offensive Automotive Cybersecurity* 2026. Legally free: TPM 2.0 guide (ApressOpen), Paar's video lectures, 2014 Car Hacker's Handbook (OpenGarages), parts of Real-World Cryptography (Manning livebook). No Vietnamese-language book on embedded/automotive HSM was found.

### Cited Findings
- 2023: *Automotive Cybersecurity Engineering Handbook* (Packt, Oct 2023) — [O'Reilly](https://www.oreilly.com/library/view/-/9781801076531/)
- 2024: *Building Secure Automotive IoT Applications* (Packt, Aug 2024) — [O'Reilly](https://www.oreilly.com/library/view/-/9781835465509/); *Understanding Cryptography* 2nd ed. (May 2024) — [SpringerLink](https://link.springer.com/978-3-662-69006-2); *Serious Cryptography* 2nd ed. — [No Starch](https://nostarch.com/SeriousCrypto); *Trusted Execution Environments* — [Royal Holloway](https://pure.royalholloway.ac.uk/en/publications/trusted-execution-environments/)
- 2026: *Offensive Automotive Cybersecurity* (Packt, May 2026) — [reference-global](https://reference-global.com/book/9781836648628)
- Not a book but very recent and directly on topic: arXiv paper "Automotive HSMs – Architectural Challenges and Security Implications" (arXiv 2608.25216, 2026) — [arXiv](https://arxiv.org/pdf/2608.25216); SAE paper "Automotive Security Solution Using Hardware Security Module (HSM)" 2024-28-0037 — [SAE Mobilus](https://saemobilus.sae.org/papers/automotive-security-solution-using-hardware-security-module-hsm-2024-28-0037)
- Free/legal: TPM 2.0 guide — [OAPEN](https://library.oapen.org/handle/20.500.12657/28157); Paar videos — [crypto-textbook.com](https://crypto-textbook.com/movies.php); Car Hacker's Handbook 2014 online — [OpenGarages](https://opengarages.org/handbook/ebook/); EVITA project deliverables free — [EVITA HSM paper](https://evita-project.org/Publications/WG11.pdf)
- Vietnamese: search found no Vietnamese book on embedded security/automotive crypto; only HUST SoICT network-security lecture slides (course material, not a book), a Vietnamese Altium article on MCU security features (secure boot, crypto accelerators), and TÜV SÜD Vietnam ISO 21434 training — [HUST SoICT lec01](https://users.soict.hust.edu.vn/tungbt/it4263/lec01.pdf); [Altium VI](https://resources.altium.com/vi/p/advanced-security-features-modern-32-bit-mcus); [TÜV SÜD VN](https://www.tuvsud.com/vi-vn/services/training/instructor-led-courses/automotive-cybersecurity-training-and-certification)

### Inferences
- Packt/O'Reilly subscriptions (or the student's university library via SpringerLink) are the most cost-effective way to access most of the core list.
- Old editions to deprioritize: Stapko 2008, Lemke/Paar/Wolf 2006, Kleidermacher 2012, Car Hacker's Handbook 2016, Paar 1st ed. 2010, Serious Cryptography 1st ed. 2017.

### Gaps
- No Reddit/r/embedded thread recommendations surfaced in search; community opinion is limited to Hackaday, IEEE Cipher, Goodreads blurbs.
- Packt books generally lack independent reviews in what was found.
- Vietnamese search was a single query; a library (e.g., VISTA, university catalogs) search might find translated general crypto texts.
