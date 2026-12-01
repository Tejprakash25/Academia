# UNIT 3 – SOFTWARE TESTING AND QUALITY ASSURANCE

## Question 1: Explain Static Testing Techniques and Their Usefulness. (6 Marks)

Static testing is a testing technique in which software is examined without executing the program.

**Static Testing Techniques**

1. Reviews: Examining documents, requirements or code to identify errors.
2. Walkthroughs: Author explains the work to reviewers to identify defects.
3. Inspection: Formal examination of software artifacts using defined procedures.
4. Static Code Analysis: Analyzing source code without execution.
5. Coding Standard Checks: Checking whether code follows coding guidelines.
6. Requirement Review: Checking requirements for completeness, consistency and correctness.

**Usefulness**

- Detects defects at an early stage.
- Reduces the cost of fixing errors.
- Improves software quality.
- Identifies coding standard violations.
- Prevents defects from reaching later stages.

Conclusion: Static testing helps detect defects early without executing the software.

---

## Question 2: Explain Dynamic Testing Techniques. (6 Marks)

Dynamic testing is performed by executing software and checking whether its actual output matches the expected output.

1. Black Box Testing: Tests functionality without knowing internal code.
2. White Box Testing: Tests internal logic, paths and code structure.
3. Boundary Value Analysis: Tests values at the boundaries of input ranges.
4. Equivalence Partitioning: Divides input data into groups expected to behave similarly.
5. Decision/Condition Testing: Tests decisions and conditions in the program.
6. Path Testing: Tests different execution paths through the program.

Conclusion: Dynamic testing detects defects by executing software using different inputs and checking the results.

---

## Question 3: Differentiate between Black Box Testing and White Box Testing. (6 Marks)

- Black box testing examines external functionality.
  White box testing examines internal code and logic.

- Black box testing does not require knowledge of source code.
  White box testing requires knowledge of source code.

- Black box testing focuses on inputs and outputs.
  White box testing focuses on statements, branches and execution paths.

- Black box testing is based on requirements and specifications.
  White box testing is based on program structure.

- Black box testing is commonly performed by testers.
  White box testing is commonly performed by developers or technical testers.

- Black box testing detects missing or incorrect functionality.
  White box testing detects logical errors and code defects.

---

## Question 4: Explain Experience-Based Testing Techniques. (6 Marks)

Experience-based testing uses the tester's knowledge, experience and intuition to identify defects.

1. **Error Guessing**
   - Tester predicts areas where errors are likely to occur.
   - Based on previous experience and knowledge.
   - Example: Testing blank input, invalid passwords or division by zero.

2. **Exploratory Testing**
   - Tester learns, designs and executes tests simultaneously.
   - No strict predefined test cases are required.
   - Helps discover unexpected defects.

3. **Ad-hoc Testing**
   - Testing is performed informally without a predefined plan.
   - Tester randomly checks software functionality.
   - Example: Randomly clicking buttons to identify crashes.

Conclusion: Experience-based testing is useful for discovering unexpected defects that formal test cases may miss.

---

## Question 5: Explain Unit Testing and Integration Testing with Approaches. (6 Marks)

**Unit Testing**

Unit testing tests individual components or modules independently.

- Tests small parts of software.
- Usually performed by developers.
- Detects errors in individual functions or modules.
- Example: Testing a login validation function independently.

**Integration Testing**

Integration testing tests the interaction between combined modules.

- Checks communication between components.
- Detects interface and data flow errors.
- Performed after unit testing.

**Integration Testing Approaches**

1. Top-Down: Testing begins from top-level modules and moves downward using stubs.

2. Bottom-Up: Testing begins from lower-level modules and moves upward using drivers.

3. Big Bang: All modules are integrated together and tested at once.

4. Sandwich/Hybrid: Combines top-down and bottom-up approaches.

Conclusion: Unit testing verifies individual modules, while integration testing verifies their interaction.

---

## Question 6: Explain System Testing and Acceptance Testing. (6 Marks)

**System Testing**

- Tests the complete integrated software system.
- Verifies whether the system meets specified requirements.
- Performed after integration testing.
- Includes functional and non-functional testing.
- Example: Testing an entire banking application.

**Acceptance Testing**

- Verifies whether software is acceptable to the customer or end user.
- Checks business requirements.
- Usually performed by customers or end users.
- Determines whether the software is ready for release.
- Example: Customer testing an online banking system before deployment.

Conclusion: System testing validates the complete system, while acceptance testing confirms that it meets user and business needs.

---

## Question 7: Explain Regression Testing and Performance Testing with Examples. (6 Marks)

**Regression Testing**

Regression testing is performed after changes in software to ensure that previously working functionality is not affected.

Importance

- Detects defects introduced by new changes.
- Ensures existing functionality still works.
- Maintains software stability.
- Useful after bug fixes and updates.

Example: After modifying the payment module, testing login, cart and payment functions again.

**Performance Testing**

Performance testing evaluates the speed, stability and responsiveness of software under different workloads.

Types

1. Load Testing: Tests software under expected user load.
2. Stress Testing: Tests software beyond normal capacity.
3. Spike Testing: Tests sudden increases in workload.
4. Endurance Testing: Tests performance over a long duration.

Example: Testing whether an e-commerce website can handle 10,000 simultaneous users.

Conclusion: Regression testing ensures changes do not break existing functionality, while performance testing evaluates system speed and stability.