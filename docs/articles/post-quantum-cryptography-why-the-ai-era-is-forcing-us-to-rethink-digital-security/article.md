# Post-Quantum Cryptography Why the AI Era Is Forcing Us to Rethink Digital Security

**Farooq Chaudhary - 2026-12-18**

> Disclaimer: This post reflects public information available as of December 4, 2026. Post-quantum cryptography, AI-assisted cryptanalysis and government guidance are changing rapidly, and some details remain undisclosed. Statements, timelines and recommendations may change, so please check the references and official sources for the latest information.

In early December 2026, U.S. agencies and eight major technology companies urged organizations to move to post-quantum cryptography (PQC) as soon as possible. This guide explains what that means, what is and is not known, and what a team can do now. No cryptography background is needed.

## At a glance

- **Today's public-key cryptography has a known long-term weakness.** A large quantum computer could break RSA and elliptic-curve cryptography. None exists yet.
- **PQC is the fix, and it is ready.** NIST published three PQC standards in 2024. They run on ordinary computers.
- **AI adds a second, separate pressure.** Officials say AI-assisted mathematics has produced discoveries that affect some systems. Details are withheld, and no one has shown AI breaking modern encryption.
- **Recorded data is the hidden risk.** Traffic captured today could be decrypted later.
- **Start with visibility.** Find where your cryptography lives, then migrate in phases and stay able to change algorithms.

## Why cryptography matters

You use cryptography dozens of times a day without noticing: a WhatsApp message, a banking session, the padlock in a browser, a VPN, a cloud file, a prompt sent to an AI assistant.

![Cryptography sits underneath everyday digital activity and provides four guarantees.](./images/figure1.png)

Almost all of that protection rests on a few mathematical problems that are hard for today's computers. The question behind this post is simple: what if the hardness of those problems changes?

## Cryptography in simple terms

Encryption scrambles data so only the right party can read it. Decryption reverses it. Two families do the work.

![Symmetric and asymmetric cryptography work together in almost every secure connection.](./images/figure2.png)

In practice, public-key math sets up a secret and signs identities, and a fast symmetric cipher such as AES then protects the data. The public-key part is the part a quantum computer would threaten.

## Quantum computing, briefly

A classical bit is 0 or 1. A qubit can be in a blend of both until it is measured. That does not make quantum computers faster at everything. They are strong at a narrow set of problems, and two of those matter here.

![A large quantum computer would threaten public-key cryptography, not symmetric cryptography.](./images/figure3.png)

Shor's algorithm (1994) can, in theory, factor large numbers and solve the elliptic-curve problem efficiently, which would break RSA and ECC. It needs a large, error-corrected machine. Today's devices are far from that, and none has broken properly configured, widely deployed RSA or ECC at practical scale.

## What is post-quantum cryptography?

PQC is a new generation of public-key algorithms designed to resist both classical and quantum attacks. It is ordinary software and hardware. It does not need a quantum computer. In August 2024 NIST published its first three standards.

![NIST's first three post-quantum standards.](./images/figure4.png)

Table: Traditional versus post-quantum public-key cryptography

|  | Traditional (RSA, ECC) | Post-quantum (ML-KEM, ML-DSA, SLH-DSA) |
|:-|:-|:-|
| **Hard problem** | Factoring, elliptic-curve discrete logarithm | Lattices (ML-KEM, ML-DSA); hash functions (SLH-DSA) |
| **Quantum risk** | Broken by a large quantum computer | No known efficient quantum attack |
| **Size** | Small keys and signatures | Larger keys, ciphertexts and signatures |
| **Maturity** | Decades of deployment | Newer; standardized 2024; real-world use growing |
| **Runs on** | Classical computers | Classical computers |

> PQC does not promise permanent security. These algorithms are well studied, but cryptography is a field where confidence is earned over time. That is why the later sections stress the ability to change algorithms.

## Why the AI era makes this urgent

Two pressures now arrive together. They are different and should not be confused.

![Quantum computing and AI-assisted mathematics are separate pressures with one shared response.](./images/figure5.png)

On November 30, Anthropic published four mathematics papers on the lattice problems behind ML-KEM and ML-DSA. The main result is a theoretical quantum algorithm. Cloudflare's analysis concludes it would need billions of error-corrected qubits and has no practical effect on deployed parameters. An independent group of cryptographers said it "falls far short of compromising the current NIST standards".

On December 2, the NSA said frontier AI companies had responsibly disclosed "recent discoveries that impact the security of some cryptographic systems currently in use". The discoveries have not been made public. As Cloudflare puts it, AI "doesn't change whether a cryptographic system is secure. It changes how quickly we understand its exact security level".

![What is public and assessed, what is stated but withheld, and what is speculation.](./images/figure6.png)

## The December announcements

The sequence matters, because the details are easy to blur.

![The events of November 30 to December 3, and the dates already on the calendar.](./images/figure7.png)

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement. It appeared late on December 2 (U.S. time) and was widely reported on December 3. It reads, in part: "We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible".

![Four voices point the same way. The statement does not say which companies made disclosures.](./images/figure8.png)

- **NSA, ONCD and CISA** frame this as urgent but not an emergency: no "immediate and widespread threat," yet "expeditiously upgrade".
- **NIST** supplies the standards and the retirement schedule: quantum-vulnerable public-key algorithms deprecated after 2030 and disallowed after 2035.
- **The companies** ship the software people actually use, so their backing speeds up the move from guidance to deployment.

What it means: businesses and governments should treat migration as a planned program now. Everyday users mostly benefit automatically as browsers, apps and cloud services upgrade. Cloudflare reports that 73% of human traffic to it is already post-quantum encrypted.

## Harvest now, decrypt later

An attacker does not need a quantum computer today. They only need to record encrypted traffic and wait.

![Recorded traffic can be unlocked years later, so the exposure begins when data is captured.](./images/figure9.png)

Example: a hospital network sends patient records to a research partner over a connection protected by classical key exchange. A third party copies the traffic in transit. The records must stay confidential for 25 years. If a capable attacker exists within that period, the copies become readable, and no intrusion into the hospital is needed.

> This is why key exchange comes first. Signatures only need protecting from the moment a forger could exist, so they are less urgent than confidentiality for long-lived data.

## What changes for enterprise and network security

PQC touches nearly everything that uses public-key cryptography. The practical differences are mostly about size and compatibility.

![Post-quantum keys and signatures are bigger. Values are from the NIST FIPS standards and common TLS deployments.](./images/figure10.png)

Table: Where PQC shows up and what to check

| Area | What changes | What to check |
|:-|:-|:-|
| **TLS and HTTPS** | Hybrid key exchange (X25519MLKEM768) is already widely supported | Larger handshakes through load balancers, proxies and middleboxes |
| **IPsec VPNs** | IKEv2 can combine several key exchanges (RFC 9370) | Gateway and client support; fragmentation of larger messages |
| **SSH** | Recent OpenSSH versions support hybrid post-quantum key exchange | Versions on servers, jump hosts and network devices |
| **PKI and certificates** | Post-quantum signatures are larger, and public PKI support is still early | Certificate lifetimes, HSM and CA support, chain size |
| **Cloud and devices** | Providers are adding PQC options | Firmware and hardware limits, vendor roadmaps, long-lived embedded gear |

![Hybrid and crypto-agility are two ways to stay safe while the algorithms settle.](./images/figure11.png)

Hybrid means running a classical and a post-quantum algorithm together, so a flaw in one does not expose the data. Crypto-agility means designing systems so the algorithm is a setting, not a rewrite. For engineers, expect compatibility testing, performance checks on handshakes, and careful handling of larger packets.

> Customers and partners are likely to ask about PQC readiness for networking and infrastructure products. This post makes no statement about HPE product support. Refer to official HPE product security and roadmap communications.

## What organizations should do today

![Seven actions in three phases: know, prepare and move.](./images/figure12.png)

- **1. Inventory.** Find where cryptography is used: protocols, libraries, certificates, hardware and third-party services.
- **2. Assess risk.** Rank systems by how long their data must stay secret and how long migration will take.
- **3. Flag vulnerable algorithms.** RSA, ECDSA, EdDSA, DH and ECDH are the public-key families to plan to replace.
- **4. Ask vendors.** Request PQC support timelines for products and cloud services you depend on.
- **5. Test.** Try ML-KEM hybrids in a lab or pilot, and measure latency, packet size and compatibility.
- **6. Plan in phases.** Start with key exchange for long-lived sensitive data, then signatures and PKI.
- **7. Keep watching.** The situation is evolving. Follow NIST, NSA, CISA and your vendors.

## The future of cybersecurity

Security is moving toward architectures that expect change: algorithms that can be swapped, inventories that stay current, and defenders who use AI as well as defend against it. Quantum hardware will keep maturing, and AI-assisted mathematics may shorten the time it takes to understand any algorithm's real strength.

![Adaptable security sits at the meeting point of AI, quantum computing, standards and collaboration.](./images/figure13.png)

No single organization can do this alone. Standards bodies, vendors, researchers, security teams and governments each hold a piece. The recent statements are an example of that collaboration, and also a reminder to prepare early.

## Conclusion

Migrating to PQC is a strategic program, not a routine software update. It needs inventory, ownership, vendor coordination and years of phased work. The evidence so far does not show that AI has broken modern encryption, or that a quantum computer can. It does show that officials and industry consider the transition urgent enough to plan now.

Questions for your team:

- Do we know where our public-key cryptography is used?
- Which of our data must stay confidential beyond 2035?
- Could we change an algorithm quickly if we had to?
- Which vendors have told us their PQC plans?

## References

**[1]** ONCD, NSA and CISA, Joint statement on recent advances in cryptographic and cybersecurity capabilities (Dec 2, 2026). https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities

**[2]** NSA, NSA advises immediate transition to post-quantum cryptography (Dec 2, 2026). https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

**[3]** Google, Joint statement on post-quantum cryptography (Dec 3, 2026). The same statement is hosted by OpenAI and Anthropic. https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/

**[4]** Reuters, U.S. tech companies tell organizations to migrate to advanced encryption as soon as possible (Dec 3, 2026), via Investing.com. https://www.investing.com/news/stock-market-news/us-tech-companies-tell-organizations-to-migrate-to-advanced-encryption-as-soon-as-possible-5063298

**[5]** Cloudflare, Post-quantum cryptography is still safe (updated Dec 3, 2026). https://blog.cloudflare.com/pq-is-still-safe/

**[6]** NIST, Post-Quantum Cryptography project (FIPS 203, 204 and 205). https://csrc.nist.gov/projects/post-quantum-cryptography

**[7]** NIST IR 8547, Transition to Post-Quantum Cryptography Standards. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf

**[8]** Cloud Security Alliance, Research note on the NSA's immediate PQC directive and private disclosures. https://labs.cloudsecurityalliance.org/research/csa-research-note-nsa-immediate-pqc-directive-private-disclo/
