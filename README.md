# Reza Ramezan

I build and secure production AI agents, and I lead the teams that build them.

I'm Head of AI Engineering at [Fides Innova](https://github.com/FidesInnova), where I designed PharmaDrugFormulation, an agentic AI platform on AWS for drug-formulation research, and coded its agent layer. Before that I was a research team lead at Huawei Canada and research and education lead at the Cardano Foundation. Ph.D., UBC.

### What I work on
- **Agentic AI in production:** LangGraph workflows, MCP tools, RAG, evaluation gates and model routing on AWS
- **Zero-knowledge proofs for agents and devices:** proving what a program or an agent did, without revealing the data
- **Security architecture:** identity, access control and audit for systems that act on their own

### Systems I built
| System | What it is | Where it's used |
|---|---|---|
| **PharmaDrugFormulation** | Agentic AI platform: LangGraph, MCP tools, Bedrock AgentCore, RAG over regulatory documents, human approvals, audit logs, evaluation gates (Fides Innova) | Used by a research firm and an online pharmacy company for drug-formulation research |
| **Model-routing gateway** | Sends each task to the cheapest model that meets its quality bar (Claude, GPT, Llama 70B on vLLM) | About 80% lower model-serving cost than sending every request to the largest model |
| **zk-IoT** | Proofs that device readings came from approved software (Fides Innova) | MotionCertified and EnergyWise of AEGIS Alliance; University of Wyoming oil-and-gas research platform |
| **zk-Database** | Receipts for writes and proofs for reads in a database (PlayFi) | PlayFi's decentralized gaming network, with thousands of users |
| **KnowMe** | Reinforcement-learning anomaly detection for data-centre networks (Huawei Canada) | Huawei data centers, as a module of the network controller |
| **ZKM** | Zero-knowledge virtual machine for verifiable computing (Metis) | Taken from research to production |
| **MACS** | Multi-asset coin selection for UTXO blockchains (Cardano Foundation) | IEEE Blockchain 2023 |
| **Cardano Academy** | Blockchain education and certification program (Cardano Foundation) | Budget approved by the CEO and VPs |

### Selected repositories
| Repository | What it is | Status |
|---|---|---|
| [zk-a2a](https://github.com/TheArchitect2000/zk-a2a) | Zero-knowledge authorization profile for Google's Agent2Agent protocol (Fides Innova) | Open source (Apache-2.0), paper under review |
| [zk-IoT-Verifiable-Computing](https://github.com/TheArchitect2000/zk-IoT-Verifiable-Computing) | Proofs that a committed program produced a device's output, on ARM and RISC-V | In production: AEGIS Alliance's MotionCertified and EnergyWise |
| [zkDatabase](https://github.com/TheArchitect2000/zkDatabase) | Receipts for writes and proofs for reads in a database | Deployed in the PlayFi network (thousands of users) |
| [Agentic-AI-Programming](https://github.com/TheArchitect2000/Agentic-AI-Programming) | Five lectures with code, from one agent to a team of agents on AWS | Course, Cal State San Marcos |
| [Verifiable-Computing-AI-Agents](https://github.com/TheArchitect2000/Verifiable-Computing-AI-Agents) | AI agents built with CrewAI that verify zero-knowledge proofs and manage computation commitments | Prototype |
| [SageMaker-BiomedBERT-FineTune](https://github.com/TheArchitect2000/SageMaker-BiomedBERT-FineTune) | Fine-tune BiomedBERT on Amazon SageMaker AI and serve it from an endpoint | Tutorial with [video](https://www.youtube.com/watch?v=1a6KjvqMS8Y) |

The production agent platform's code belongs to the client and isn't public.

### Network and data-centre security
Before my AI work, I designed and ran network security and firewalls for BC Hydro, Best Buy, Great Canadian Gaming, UBC MedIT, the TELUS KIDC data centre and Huawei DCN, working with Cisco ASA, Palo Alto (with Panorama) and Check Point firewalls. At Best Buy the network-security work across 200 stores satisfied the PCI auditors' report.

### Patents
[KnowMe, US11902110B2](https://patents.google.com/patent/US11902110B2) (reinforcement learning anomaly detection for data-centre networks) ·
[OTI, US12581446B2](https://patents.google.com/patent/US12581446B2) (one-time identifiers for 5G privacy) ·
[EAP-ZKP, US20240171402A1](https://patents.google.com/patent/US20240171402A1) (zero-knowledge authentication at the 5G edge) ·
zk-IoT (provisional patent)

### Research and teaching
12 peer-reviewed papers and 340 citations on [Google Scholar](https://scholar.google.com/citations?user=ifo_BCIAAAAJ) (November 2026).
I teach cloud computing and agentic AI at Cal State San Marcos, and zero-knowledge proof programming and MLOps on [YouTube](https://www.youtube.com/@TheArchitectTraining/playlists).

[Website](https://thearchitect2000.github.io/) · [LinkedIn](https://www.linkedin.com/in/rramezan/) · [Google Scholar](https://scholar.google.com/citations?user=ifo_BCIAAAAJ) · [YouTube](https://www.youtube.com/@TheArchitectTraining/playlists)
