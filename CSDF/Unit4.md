# Unit 4 

# Question 1: Explain the various methods of collecting digital evidence and the general procedure for evidence collection. (8/9 Marks)

Digital evidence collection is the process of gathering digital information from computers, mobile devices, networks and storage devices for investigation.

**Methods of Collecting Digital Evidence**

1. Physical Collection: Seizing computers, hard disks, USB drives and mobile devices.
2. Live Collection: Collecting evidence from a running system, such as RAM, running processes and network connections.
3. Dead Acquisition: Collecting evidence from a powered-off device or storage media.
4. Remote Collection: Collecting evidence remotely through a network.
5. Network Collection: Capturing network traffic and communication data.

**General Procedure for Evidence Collection**

1. Obtain legal authorization before collection.
2. Identify devices and potential sources of evidence.
3. Secure the crime scene and prevent unauthorized access.
4. Photograph and document the scene and devices.
5. Collect volatile evidence before it disappears.
6. Seize and label relevant devices and storage media.
7. Create forensic images using appropriate tools.
8. Calculate hash values to verify integrity.
9. Maintain documentation and chain of custody.

Conclusion: Proper collection procedures ensure digital evidence remains reliable and suitable for forensic investigation.

---

# Question 2: Discuss the legal aspects of collecting and storing digital evidence. (9 Marks)

Digital evidence must be collected and stored according to legal requirements to ensure its authenticity, integrity and admissibility.

1. Legal Authorization: Evidence should be collected with appropriate permission, warrant or legal authority.

2. Privacy: Investigators must respect privacy rights and avoid unnecessary collection of personal information.

3. Relevance: Only evidence relevant to the investigation should be collected.

4. Integrity: Evidence must not be modified, deleted or tampered with.

5. Authenticity: Evidence must be verified to prove that it is genuine and comes from the claimed source.

6. Chain of Custody: Every person handling evidence must be recorded.

7. Proper Storage: Evidence should be stored securely with restricted access.

8. Documentation: All collection, examination and storage activities must be documented.

9. Admissibility: Evidence must be collected and preserved using legally acceptable procedures.

Conclusion: Following legal procedures ensures that digital evidence is reliable, protected and acceptable in legal proceedings.

---

# Question 3: What is Chain of Custody? Explain its process and methods to prevent contamination of digital evidence. (9 Marks)

**Chain of Custody** is the chronological documentation of the collection, transfer, storage, examination and handling of digital evidence.

It establishes who handled the evidence, when it was handled and where it was stored.

**Process of Chain of Custody**

1. Collection: Collect evidence from the crime scene.
2. Identification: Assign a unique identification number to every evidence item.
3. Documentation: Record the date, time, location and collector's details.
4. Packaging: Properly seal and label the evidence.
5. Transfer: Record every transfer of evidence between individuals.
6. Storage: Store evidence in a secure location.
7. Examination: Record who accessed or examined the evidence.
8. Verification: Use hash values to confirm that evidence has not changed.

**Methods to Prevent Contamination**

- Use write blockers when accessing storage devices.
- Work on forensic copies instead of original evidence.
- Restrict access to authorized personnel.
- Use proper packaging and labeling.
- Maintain complete handling records.
- Avoid connecting evidence devices to unnecessary networks.
- Use clean and controlled forensic environments.

Conclusion: Chain of custody maintains the integrity, authenticity and legal reliability of digital evidence.

---

# Question 4: Explain the steps involved in processing digital evidence from a crime scene. (9 Marks)

Digital evidence processing involves systematically examining collected evidence to identify useful information while preserving its integrity.

1. Identification: Identify potential digital evidence and relevant devices.

2. Securing the Scene: Prevent unauthorized access and protect devices.

3. Documentation: Photograph the scene and record device details, connections and condition.

4. Collection: Collect computers, mobile devices, storage media and other relevant evidence.

5. Preservation: Protect collected evidence against alteration or damage.

6. Acquisition: Create forensic images or copies of the original evidence.

7. Examination: Search for files, deleted data, logs, emails and other relevant information.

8. Analysis: Interpret the evidence to establish facts, timelines and activities.

9. Reporting: Document the investigation, tools used, findings and conclusions.

Conclusion: Proper evidence processing ensures accurate investigation while maintaining evidence integrity and reliability.

---

# Question 5: Explain the different types of digital evidence collected in Computer Forensics. (8/9 Marks)

Digital evidence is any information stored or transmitted electronically that can be used during an investigation.

1. Computer Files: Documents, images, videos, spreadsheets and other files.

2. Deleted Files: Files removed by users but potentially recoverable from storage devices.

3. Email Evidence: Email messages, headers, attachments and sender/receiver details.

4. Browser Evidence: Browsing history, cookies, downloads and search history.

5. System Logs: Records of system events, login activities and errors.

6. Network Evidence: IP addresses, network traffic, communication records and connection logs.

7. Mobile Evidence: Call records, messages, contacts, photos and application data.

8. Metadata: File creation dates, modification dates, authors and other file properties.

9. Volatile Evidence: Temporary information such as RAM contents, active processes and current network connections.

Conclusion: Different types of digital evidence help investigators reconstruct activities and establish facts about an incident.

---

# Question 6: What is Volatile Evidence? Why is it important to collect it quickly? (8 Marks)

**Volatile Evidence** is digital information that is temporarily stored and may disappear when a computer or device is powered off or restarted.

Examples

- RAM contents.
- Running processes.
- Active network connections.
- Logged-in users.
- Open applications.
- Temporary system information.
- Encryption keys stored in memory.

**Importance of Collecting Volatile Evidence Quickly**

1. Loss of Data: Volatile information may disappear when the system is shut down.
2. Running Processes: Helps identify currently running suspicious applications.
3. Network Connections: Reveals active connections and possible attackers.
4. User Activity: Identifies logged-in users and ongoing activities.
5. Malware Investigation: Helps detect malware running in memory.
6. Encryption: May help recover encryption keys or data available in memory.

Conclusion: Volatile evidence must be collected promptly because it may be permanently lost when the system is powered off.

---

# Question 7: Explain the methods and techniques used to verify and authenticate computer forensic images. (9 Marks)

Forensic image verification ensures that the copied digital evidence is identical to the original source and has not been altered.

1. **Hash Verification**
   - Generates a hash value for the original device and forensic image.
   - Both hash values are compared.
   - Matching values indicate that the image is identical at the bit level.
   - Algorithms include MD5 and SHA-256.

2. **Write Blocker**
   - Prevents modification of the original storage device.
   - Allows investigators to read data without changing it.
   - Helps maintain evidence integrity.

3. **Bit-by-Bit Imaging**
   - Creates an exact copy of the storage device.
   - Copies allocated, unallocated and potentially deleted data.

4. **Image Comparison**
   - Compares the original source and forensic copy.
   - Detects differences or unexpected modifications.

5. **Tool Verification**
   - Uses trusted and validated forensic tools.
   - Ensures the imaging process is accurate and repeatable.

Conclusion: Hash verification, write blockers and validated imaging techniques help establish the authenticity and integrity of forensic images.

---

# Question 8: Explain Duplication and Preservation of Digital Evidence. (8/9 Marks)

**Duplication of Digital Evidence**

Duplication is the process of creating an exact forensic copy of the original digital evidence for examination and analysis.

Methods

1. Bit-by-Bit Copy: Copies every bit of the storage device, including deleted and unallocated areas.
2. Forensic Imaging: Creates a forensic image using specialized forensic software.
3. Write Blocking: Prevents changes to the original device during copying.
4. Hash Verification: Confirms that the copy matches the original evidence.

**Preservation of Digital Evidence**

Preservation means protecting digital evidence from modification, loss, damage or contamination.

Methods

1. Secure the Crime Scene: Restrict unauthorized access.
2. Proper Packaging: Use suitable packaging and seal evidence.
3. Labeling: Record identification details, date, time and collector.
4. Secure Storage: Store evidence in controlled and secure locations.
5. Chain of Custody: Record every handling and transfer.
6. Integrity Verification: Calculate and verify hash values.
7. Access Control: Allow only authorized personnel to access evidence.
8. Documentation: Maintain complete records of all forensic activities.

Conclusion: Duplication allows safe examination of evidence, while preservation ensures that original evidence remains unchanged and reliable.