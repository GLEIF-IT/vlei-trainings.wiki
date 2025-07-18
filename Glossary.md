# vLEI Glossary

## A
ACDC (Authentic Chained Data Container)
KERI's native format for Verifiable Credentials (VCs). ACDCs are tamper-evident digital containers for claims or attributes issued by one Autonomic Identifier (AID) to another. They are defined by Schemas, identified by Self-Addressing Identifiers (SAIDs), and can be cryptographically linked together via Edges to form verifiable chains of evidence. The status of an ACDC (e.g., issued, revoked) is tracked in a Transaction Event Log (TEL), which is anchored to the issuer's Key Event Log (KEL).

### Agent AID
An Autonomic Identifier (AID) that is created and managed by a KERIA service on behalf of a client. Its authority to act is delegated from a Client AID.

### AID (Autonomic Identifier)
A self-certifying, self-sovereign identifier that is foundational to KERI. AIDs are generated from and cryptographically bound to a set of key pairs, which are managed by a Controller. This architecture eliminates the need for a central registration authority or blockchain. The control history of an AID is maintained in a secure, append-only Key Event Log (KEL). An AID is also a Self-Addressing Identifier (SAID) derived from its inception event.

### Anchor
A cryptographic seal placed within a key event (such as an interaction or rotation event) that links an ACDC to that specific event, providing cryptographic proof of the ACDC's context and status at that point in time.

## C
### CESR (Composable Event Streaming Representation)
The core text and binary encoding format used for all cryptographic primitives, signatures, and data structures within the KERI and ACDC protocols, ensuring interoperability and compactness.

### Client AID
An Autonomic Identifier (AID) controlled directly by an end-user or application, typically via a Signify client library. It holds the private keys and acts as the delegator, granting specific permissions to an Agent AID that operates on its behalf.

### Controller
The entity that holds the private cryptographic key(s) associated with an Autonomic Identifier (AID). The controller is responsible for managing the AID by creating signed key events, and their possession of the private keys is the ultimate source of authority and control.

## D
### Delegated AID
An Autonomic Identifier (AID) that has received specific, often limited, authority from another AID (the delegator) through a cooperative cryptographic process.

### Delegation
A mechanism in KERI that allows one AID (the delegator) to authorize another AID (the delegate) to perform certain actions, such as signing on its behalf. This is achieved when the delegator anchors the delegate's inception or rotation event in its own Key Event Log (KEL).

### DI2I (Delegated-Issuer-To-Issuee)
An edge operator that creates a rule indicating that the issuer of a child ACDC must be either the issuee of the parent ACDC it links to, or a KEL delegate of that issuee.

### Direct Mode
An operational mode in KERI characterized by direct, synchronous, controller-to-controller communication (e.g., via HTTP or TCP). In this mode, a controller shares its Key Event Log directly with a validator without relying on intermediaries like witnesses.

### Duplicity
A critical integrity failure that occurs when a controller improperly signs two or more different key events at the same sequence number in their Key Event Log. This can be detected by witnesses or watchers.

## E
### ECR (Engagement Context Role) Credential
A type of vLEI credential that indicates a person performs a specific role for a company-defined context (e.g., "Project Manager for Project X"). The role name is defined by and is specific to the issuing legal entity.

### Edges
Cryptographic links embedded within an ACDC that connect it to other ACDCs. These links form verifiable chains or graphs of evidence, allowing a credential's claims to be supported by the claims in other credentials.

### End-Verifiability
A core security principle in KERI ensuring that the control and history of an identifier can be verified by anyone, anywhere, at any time, using only the data within its Key Event Log (KEL). This eliminates the need to trust intermediaries.

### Establishment Events
A category of key events in a Key Event Log (KEL) that specifically define or change the set of cryptographic keys authorized to control an AID. The two primary types are the Inception Event (the first event) and Rotation Events (subsequent key changes).

## G
### GLEIF (Global Legal Entity Identifier Foundation)
The international organization that spearheads the verifiable Legal Entity Identifier (vLEI) system and serves as the ultimate root of trust within that ecosystem.

## I
### I2I (Issuer-To-Issuee)
An edge operator that creates a strict rule where the issuer of a child ACDC must be the same entity as the issuee of the parent ACDC to which it links.

### Inception Event
The very first event in a Key Event Log (KEL). This event creates the Autonomic Identifier (AID) and establishes its initial set of controlling keys and other configuration details, such as the witness list and signing threshold.

### Indirect Mode
An asynchronous operational mode in KERI that uses an infrastructure of witnesses and mailboxes. This mode provides high availability for Key Event Logs (KELs) and is ideal for controllers that may be offline or need to serve many validators.

### IPEX (Issuance and Presentation Exchange)
A credential exchange protocol within the ACDC framework that defines the mechanism and workflow for how ACDCs are securely issued between parties and how they are presented for verification.

## K
### KEL (Key Event Log)
A secure, append-only, hash-chained log associated with each Autonomic Identifier (AID). The KEL contains all signed "key events" (like inception, rotation, and interaction), providing a complete, verifiable history, or provenance, of the control over the AID.

### KERI (Key Event Receipt Infrastructure)
A decentralized key management infrastructure (DKMI) that provides a secure, self-certifying identity layer for the internet. It establishes trust through cryptographic proof and a "never trust, always verify" security model, without reliance on shared secrets or centralized ledgers.

### KERIA
A multi-tenant server implementation of the Signify agent protocol. It runs as a service to manage KERI AIDs, KELs, and ACDCs on behalf of a controller, handling the complexities of the KERI protocol.

### KERL (Key Event Receipt Log)
A witness's local copy of a Key Event Log. A KERL includes not only the original key events from the controller but also the signed receipts from all other witnesses in the AID's witness group, which are used to detect duplicity.

### KLI (KERI Command Line Interface)
The standard text-based tool for managing KERI identifiers, keystores, credentials, and infrastructure directly from a computer's terminal.

## M
### Mailbox
A simple store-and-forward mechanism that enables asynchronous communication in Indirect Mode. A mailbox, often operated by a witness, receives and holds messages on behalf of a controller that may be offline, allowing the controller to retrieve them later.

### Multi-signature (Multisig) Identifier
A group Autonomic Identifier (AID) whose control is shared among a set of participating AIDs. It requires signatures from a predefined number (threshold) of authorized participants to validate any key event, enabling collective governance.

## N
### NI2I (Not-Issuer-To-Issuee)
A permissive edge operator that allows an ACDC to link to a parent ACDC without requiring the issuer of the child credential to be the issuee of the parent.

### Non-transferable AID
An Autonomic Identifier (AID) whose controlling keys are fixed and cannot be rotated. Its Key Event Log consists of only a single inception event, making it permanently bound to its initial key set.

## O
### OOBI (Out-of-Band Introduction)
A discovery mechanism in KERI used to securely introduce an Autonomic Identifier (AID) and link it to a network location (a URL) where information about that identifier (like its KEL or an ACDC schema) can be found. While OOBIs facilitate discovery, trust is only established after full cryptographic verification of the retrieved data.

### OOR (Official Organizational Role) Credential
A type of vLEI credential issued to an individual representing a legal entity in an official capacity (e.g., CEO, Board Member). The role names must adhere to the ISO 5009 standard for official roles.

## P
### Pre-rotation
A highly secure key rotation method for transferable AIDs. In each establishment event, a cryptographic commitment (a digest) to the public keys for the next rotation is embedded. This protects the rotation process from attack, as the future private keys remain unexposed until they are needed for the actual rotation.

### Prefix
The practical, usable string representation of an Autonomic Identifier (AID), which is derived from its initial cryptographic keys and uniquely identifies it.

## Q
### QVI (Qualified vLEI Issuer)
An organization that has been formally accredited by GLEIF to issue verifiable Legal Entity Identifier (vLEI) credentials to legal entities. QVIs act as trusted intermediaries, extending GLEIF's root of trust into the vLEI ecosystem.

## R
### Rotation Event
An establishment event in the Key Event Log (KEL) of a transferable AID that changes its controlling keys from the previously established set to a new set.

### Rules
Optional, machine-readable rules or legal prose (such as Ricardian Contracts) that can be embedded directly within an ACDC to define its terms of use, constraints, or legal standing.

## S
### SAID (Self-Addressing Identifier)
A special type of content-addressable identifier where the identifier itself is a cryptographic digest of the content it represents. The SAID is then embedded back into the data structure, making the data and its identifier mutually tamper-evident. Both ACDCs and their Schemas use SAIDs.

### Schema
A blueprint, typically written in JSON Schema, that describes the required structure, data types, and constraints for the data contained within an ACDC. Schemas ensure interoperability and are themselves identified by SAIDs to guarantee their integrity.

### Signify
A client library (available as Signify Py for Python and Signify TS for TypeScript) that acts as an edge signing client. It enables applications to interact with a KERIA agent while ensuring that private keys never leave the client's device ("signing at the edge").

## T
### TEL (Transaction Event Log)
A secondary, secure, append-only log used for tracking the status (e.g., issuance, revocation) of ACDCs. It is anchored to the issuer's primary Key Event Log (KEL), allowing the validity of a credential to be verified against the issuer's key state.

### TOAD (Threshold of Accountable Duplicity)
A signing threshold specified in an AID's inception or rotation event. It represents the minimum number of unique witness receipts required for a key event to be considered accountable by the controller. This mechanism helps prevent a controller from successfully presenting conflicting versions of its KEL.

### Transferable AID
An Autonomic Identifier (AID) that supports key rotation, meaning its control can be securely transferred to new key sets over time. Its Key Event Log can contain inception, rotation, and interaction events.

## V
### vLEI (verifiable Legal Entity Identifier)
A secure, digitized, and cryptographically verifiable version of the traditional Legal Entity Identifier (LEI). Pioneered by GLEIF, the vLEI system is built on the KERI and ACDC protocols to enable automated authentication and verification of organizations globally.

## W
### Watcher
An entity that maintains copies of Key Event Logs (KELs) to independently monitor and verify the state of AIDs. Watchers provide an additional layer of security by detecting integrity issues like duplicity.

### Witness
An entity (with its own AID) designated by a controller to provide infrastructure services. Witnesses receive, verify, sign (by creating a receipt), and store key events, providing high availability for KELs and ensuring their consistency by making it difficult for a controller to present conflicting log versions (duplicity).
