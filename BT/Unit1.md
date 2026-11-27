# Question 1 : Explain different types of Blockchain. State their advantages and disadvantages. (8 Marks)

Blockchain is classified into three main types based on accessibility, control and participation.

1. Public Blockchain
- A public blockchain is an open network where anyone can join, read transactions and participate in the consensus process.
- It is decentralized and does not require permission from a central authority.
- Transactions are transparent and verified by network participants.
- It provides high security through distributed consensus.
Advantages:
    - High transparency and decentralization.
    - No central authority or single point of failure.
    - Anyone can participate in the network.
Disadvantages:
    - Lower transaction speed due to large number of participants.
    - High energy consumption in Proof of Work networks.
    - Public transaction data may reduce privacy.
Examples: Bitcoin, Ethereum.

2. Private Blockchain
- A private blockchain is controlled by a single organization.
- Only authorized users can access and participate in the network.
- The organization controls permissions, access and validation.
- It provides better privacy and faster transactions.
Advantages:
    - High transaction speed.
    - Better privacy and confidentiality.
    - Easy management and access control.
Disadvantages:
    - Less decentralization.
    - Requires trust in the controlling organization.
    - Possibility of centralized control or manipulation.
Example: Private enterprise blockchain using Hyperledger Fabric.

3. Consortium Blockchain
- A consortium blockchain is managed by multiple organizations collectively.
- Only selected organizations can participate in the network.
- Decision-making and transaction validation are shared among consortium members.
- It is suitable for industries where multiple organizations need to share data securely.
Advantages:
    - Shared control among organizations.
    - Better privacy and efficiency.
    - Lower cost compared to large public blockchain networks.
Disadvantages:
    - Requires cooperation among consortium members.
    - Governance and decision-making can be complex.
    - Less decentralized than public blockchain.
Examples: Banking consortiums, supply-chain networks, enterprise networks using Corda.

Conclusion: Public blockchains provide openness, private blockchains provide organizational control, and consortium blockchains provide shared control among multiple organizations.

# Question 2 : Differentiate between Bitcoin and Ethereum. (4 marks)

- Bitcoin is primarily designed as a digital currency.	
    Ethereum is a programmable blockchain platform.

- Its native cryptocurrency is BTC.	
    Its native cryptocurrency is Ether (ETH).

- Mainly used for peer-to-peer payments and value transfer.
    Used for smart contracts and decentralized applications.

- Originally uses Proof of Work consensus.
    Uses Proof of Stake consensus.

- Limited scripting functionality.
    Supports programmable smart contracts.

- Focuses on decentralized digital money.
    Focuses on decentralized applications and programmable transactions.

# Question 3 : Differentiate between Permissioned and Permissionless Blockchain. (4 Marks)

- Participation requires authorization.	
    Anyone can join the network.

- Participants are identified and verified.	
    Participants may be anonymous or pseudonymous.

- Access and permissions are controlled.	
    Open participation is allowed.

- Generally provides higher speed and privacy.
    Generally provides greater openness and decentralization.

- Used in enterprises and organizations.
    Used in public cryptocurrency networks.

- Example: Enterprise Corda network.
    Example: Bitcoin, Ethereum.

# Question 4 : What is Consensus in Blockchain? Explain its importance. (6 Marks)

Definition
Consensus is a mechanism through which the participating nodes of a blockchain network agree on the validity of transactions and the state of the distributed ledger without depending on a central authority.
Importance of Consensus
1. Agreement: Ensures that all participating nodes agree on valid transactions and the blockchain state.

2. Transaction validation: Verifies transactions before they are added to the blockchain.

3. Prevention of double spending: Prevents the same cryptocurrency from being spent more than once.

4. Security: Helps protect the network against fraudulent and malicious transactions.

5. Decentralization: Enables nodes to make decisions collectively without a central administrator.

6. Consistency: Maintains a consistent and synchronized ledger among network participants.
Working of Consensus
- A participant submits a transaction to the network.
- Nodes verify the transaction.
- The consensus algorithm is applied.
- Network participants agree on valid transactions.
- The approved transactions are added to the blockchain.
Examples of consensus algorithms: Proof of Work (PoW), Proof of Stake (PoS), Proof of Activity, Proof of Burn and PBFT.