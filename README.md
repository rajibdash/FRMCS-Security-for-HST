# FRMCS Security for HST(High Speed Train)

A need for modern, flexible, mission-critical communication system.
**FRMCS** stands for **Future Railway Mobile Communication System**.

It is the next-generation global communication standard being developed by the International Union of Railways (UIC) in partnership with 3GPP (the body that defines LTE/5G standards). 
FRMCS is designed to replace the legacy GSM-R system currently used in railway operations.

__Key points__:
* __Purpose__: Provide a secure, reliable, and interoperable communication system for railways worldwide.
* __Technology__: Based on 5G (3GPP standards), ensuring high capacity, low latency, and support for mission-critical applications.
* __Replacement__: GSM-R will be phased out by around 2030, with FRMCS becoming the global standard.
* __Capabilities__:
Mission-critical voice communication for train operations (like driver–controller calls).
High-speed data for signaling systems such as ETCS (European Train Control System).
Support for automation, predictive maintenance, and real-time monitoring.
* __Harmonization__: Ensures interoperability across countries so trains can move seamlessly across borders with one unified communication system.
In short: FRMCS = 5G for Railways - a modern, flexible communication system enabling safer, more efficient, and future-proof railway operations.

__How FRMCS fits into 5G NR features__:
* __Network Slicing__ → Dedicated slices for signaling, operations, and passenger services
FRMCS can reserve dedicated network slices for railway services, ensuring mission-critical communication is always prioritized over regular traffic.
Example: one slice for signaling (ETCS), another for passenger services (Wi-Fi, infotainment).
* __URLLC (Ultra-Reliable Low Latency Communication)__ → Critical for train control, ATO, and safety systems
Critical for applications like train control, automatic train operation, and collision avoidance - where milliseconds matter.
mMTC (Massive Machine Type Communications): Supports IoT sensors across the railway ecosystem (trackside, rolling stock, maintenance systems).
IoT sensors for track monitoring, rolling stock, predictive maintenance.
* __MCX (Mission-Critical Services)__ → Secure voice, video, and data for drivers, dispatchers, and field staff
Ensures secure voice, video, and data communications for train drivers, dispatchers, and field staff.
* __Cross-Border Roaming__ → Seamless train operations across national networks
5G NR standards make FRMCS interoperable across different countries/operators, something GSM-R struggled with.
FRMCS leverages 5G NR’s advanced features to deliver a dedicated, safe, and future-proof communication backbone for railways.

__Key Benefits__
* Enhanced safety and reliability
* Future-proof with 5G evolution
* Enabler of automation and digitalization in railways

Research into a security framework for High-Speed Train (HST) and High-Speed
UE (HSU)/High Speed Cell communications as railways transition from the Global 
System for Mobile Communications – Railway (GSM-R) to the Future Railway Mobile
Communication System (FRMCS). FRMCS uses 5G NR TDD (_DDDDDDDSUU_) frame structure 
at a 30kHz subcarrier spacing (SCS) with a 5ms periodicity

## Security context

FRMCS is based on 5G New Radio (NR) and a 5G core. It's standardized security
mechanisms improve on the legacy GSM-R security model, but the move to an
IP-based, software-defined core also introduces and expands attack surfaces:
* a. core services
* b. network functions
* c. interfaces
* d. orchestration and management systems
* e. connections to operational railway networks. 

Security solution therefore needs to protect both telco infrastructure and safety-critical 
rail operations.

A multi layered approach should include strong identity and access controls,
macro/micro segmentation between networks and functions, secure configuration and
software lifecycle management, continuous monitoring, and tested incident response 
and recovery. Controls and recovery procedures should be designed and assessed against 
railway safety and availability requirements, including safe operation during communication 
failures.

## Subscriber identity privacy

In 5G, the permanent subscription identifier is the SUPI (which can use an
IMSI-based format). The Subscription Concealed Identifier (SUCI) protects the
SUPI when it is sent over the radio interface by concealing it with the home
network's public key. This reduces exposure of the permanent identifier and
helps prevent straightforward subscriber tracking from that identifier.

SUCI is an identity-privacy mechanism, not a complete location-privacy or
network-authentication solution. Radio observations and other metadata may
still allow correlation or location inference, and SUCI does not by itself
authenticate railway or mobile-network infrastructure. Authentication,
authorization, and endpoint trust must be provided by the applicable 5G
security procedures and deployment controls.

## Core Security Specifications for FRMCS in 5G

The security model utilizes the robust, built-in security features of the 5G core while implementing dedicated rail-specific overrides:
* **Network Slicing Isolation**: Safety-critical train control data (such as ETCS Level 2/3) and Automatic Train Operation (ATO) run on completely isolated cryptographic network slices.
  These slices are isolated from passenger internet traffic to prevent Denials of Service (DoS) or cross-network intrusion.
* **Mutual Zero-Trust Authentication**: FRMCS uses 5G primary authentication via EAP-AKA' or 5G-AKA, requiring mutual authentication between the train’s On-Board Unit (OBU) and the trackside 5G Core network.
* **Strong Ciphering & Integrity**: Data planes and control planes use 256-bit encryption algorithms (such as NIA3/NEA3) to safeguard mission-critical messaging against eavesdropping and injection attacks.
* **Hardened MCX (Mission-Critical Services) Security**: Secure mission-critical voice, video, and data (MCPTT, MCVideo, MCData) are protected using end-to-end encryption (E2EE) at the application layer, managed by dedicated security layers like SCAS (Security Assurance Specifications)

## Operational Availability & Cyber Resiliency

Because a loss of communication requires high-speed trains to default to an immediate safety stop, availability is treated as a security requirement:
* **Geo-Redundant Core Networks**: FRMCS requires a geo-separated control infrastructure. If a regional 5G core node goes offline due to a cyberattack or equipment failure, an automated failover switches to a secondary node seamlessly.
* **Overlapping Radio Coverage**: Trackside deployment relies on multi-layered redundancy using harmonized railway bands (900 MHz and 1900 MHz). If an active base station is jammed or fails, overlapping cells immediately pick up the train's OBU without dropping the session.
* **Coexistence and Migration Security**: During the migration phase (targeted to run through the mid-2030s), secure boundaries are established between the legacy GSM-R and the incoming 5G network to prevent legacy 2G protocol vulnerabilities from exposing the 5G core.

## High-Speed Train (HST) Specific Challenges & Mitigations

High-Speed Challenge | Security & Operational Impact | FRMCS 5G Technical Specification / Mitigation
| --- | --- | --- |
| Severe Doppler Effect	| Can cause signal degradation, making encryption synchronization fail and causing communication timeouts. | Advanced radio planning combined with Dynamic Quality of Service (QoS) Slicing and automated radio frequency tracking.|
| Rapid Inter-Cell Handovers | High-velocity cell switching creates attack windows for rogue base stations (IMSI catchers). | 5G GOP (Group Object Policy) and seamless, pre-authenticated handovers that check the cryptographic identity of the upcoming cell before the jump occurs.|
| Border Crossings | Multi-operator or international transit exposes critical signaling to differing public/private infrastructure.	| Cross-border Interworking Functions (IWF) and unified global subscriber identifiers ensuring identical security profiles are maintained across borders.|


## References
1. https://www.ericsson.com/en/blog/2024/10/mapping-a-route-to-5g-rail-corridors
2. https://www.nokia.com/transportation/railways/frmcs/
3. https://github.com/aminfakhereldine/TrainSec
4. https://github.com/tsylla/5grail-emu5gnet
5. https://github.com/UICrail
6. https://github.com/kulemandev
7. https://github.com/kulemandev/FRMCS_traffic_STGDataset
