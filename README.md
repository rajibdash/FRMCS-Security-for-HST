# FRMCS Security for HST(High Speed Train)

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
