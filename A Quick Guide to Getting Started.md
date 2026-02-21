# A Quick Guide to Getting Started

This guide consolidates the full process from **3 The Process** and integrates practical HSL guidance from [[Controlling Program Flow|Essentials/Controlling Program Flow]], [[Writing Methods|Essentials/Writing Methods]], [[Understanding User-Defined Error Handling|Essentials/Understanding User-Defined Error Handling]], and [[Using Automation|Essentials/Using Automation]].

## 1) Before Programming

Prior to any programming, understand what the project needs as much as possible. Avoid assumptions that can lead to wasted effort and time.

### 1.1 Review the System Configuration

Review the system configuration and discuss with the pre-sales team or system owner. Identify key features, project commitments, and training gaps for the product configuration or included devices. Communicate and address these gaps with management and colleagues.

### 1.2 Review the Requirements

Consider each requirement for the workflow. How will the deck be set up? What is the step-by-step process for completing the method?

Also consider:

- Required throughput versus system capacity
- Access restrictions from system configuration (for example, systems with more than 8 independent channels may not access all deck locations)
- Volumes used and corresponding minimum tips, reagents, and consumables
- Assay parameters such as timing and temperature

Identify any training or knowledge gaps and consult subject matter experts as needed.

### 1.3 Collect Required Labware

Collect required input, output, and intermediate labware. Reuse existing labware definitions whenever possible and create new definitions only when needed. Minimize labware usage where possible.

### 1.4 Identify Liquid Types

List all liquid transfers in the method, including liquid type, volume, and pipetting conditions. Determine which transfers can use existing liquid classes and which require liquid class development.

If liquid class development is required, allocate adequate time and tools. Refer to the **Liquid Handling Reference Guide** (external document) for detailed guidance.

## 2) During Programming

While programming, keep the method understandable for the target user. User-friendly methods are generally more robust and supportable.

### 2.1 Keep it Simple

Do not add functionality beyond workflow requirements. Every extra feature adds complexity, test effort, project scope, and risk.

### 2.2 Make it Readable

Ensure the method is easy to read and interpret by others. Use comments, grouping, variables, and sub-methods consistently, and keep language clear and concise.

Use:

- [[Method Organization Best Practices|Essentials/Writing Methods#method-organization-best-practices]]
- [[Variable Usage Guidelines|Essentials/Data Types#variable-usage-guidelines]]
- [[Sub-Methods and Libraries|Essentials/Writing Methods#sub-methods-and-libraries]]

### 2.3 Avoid Copy/Paste Programming

Copy-pasting repeated steps can produce lengthy methods and incorrect settings. For repetition, use loops or sub-methods.

- Loop patterns: [[Controlling Program Flow|Essentials/Controlling Program Flow#using-repetition-or-loops]]
- Structure patterns: [[Sub-Methods and Libraries|Essentials/Writing Methods#sub-methods-and-libraries]]

### 2.4 Keep it Organized

For most small projects, a one-layer structure (method + sub-methods) is enough. For complex projects, consider additional layers.

Two-layer structure:

![Page 8 Image](image/venus_best_practices_p008_img001.png)

Three-layer structure:

![Page 8 Image](image/venus_best_practices_p008_img002.png)

### 2.5 Use Standard Libraries

Follow [[Writing Libraries - Design Guidelines|Essentials/Writing Libraries#design-guidelines]].

### 2.6 Be Mindful of Method Settings

Use settings such as cLLD and fixed height carefully. Refer to the **Liquid Handling Reference Guide** (external document) for details and best practices.

### 2.7 Avoid Out-of-Bound Inputs

Validate user inputs that can cause volume or sample-count exceptions. Add confirmation checks and enforce variable ranges.

Implementation references:

- Input and flow guards with `if` / `if...else`: [[Controlling Program Flow|Essentials/Controlling Program Flow#using-conditional-statements]]
- Variable declaration and naming: [[Data Types|Essentials/Data Types#naming-conventions]]

### 2.8 Maintain Version Control

All methods should include a version suffix in the file name (for example `MethodName_v1.1`).

- Saving and naming: [[Saving and Exporting|Saving and Exporting#saving]]
- Method file naming format and examples: [[File Naming|Saving and Exporting#file-naming]]
- Commented version history: [[Method Organization Best Practices|Essentials/Writing Methods#method-organization-best-practices]]

### 2.9 Create Test Methods

If the method uses on- or off-deck devices, create simple test methods per device to verify communication, basic control, and labware transport.

These test methods are useful during setup and troubleshooting.

## 3) After Programming

Test in incremental steps to reduce costly repeat runs and thoroughly validate parameters.

### 3.1 Simulate and Review

Use simulation mode to catch programming errors and review generated logs to verify logic under varied conditions.

If the method cannot be run easily in simulation mode, avoid adding extra programming complexity that detracts from the actual runtime operation code.

![Page 9 Image](image/venus_best_practices_p009_img001.jpeg)

For devices without supported simulation mode, use [[GetSimulationMode()|Reference/Built-In Library Functions#getsimulationmode]] and conditionally skip device commands in simulation.

Test extreme cases (for example minimum/maximum sample or plate counts) to mitigate high-risk scenarios before physical runs.

Not all conditions can be tested quickly, so prioritizing higher-risk simulation scenarios is valuable.

### 3.2 Conduct Water Runs

Run and observe water runs to troubleshoot transfer steps. Correct issues and repeat until steps execute properly.

Refer to the **Liquid Handling Reference Guide** (external document) for liquid-transfer methodology.

Ensure the method can complete without errors. Where errors may still occur, implement appropriate automatic recovery.

### 3.3 Test with Actual Liquids

Observe live runs with actual liquids and correct issues such as droplets or imprecise volumes. Review outcomes with stakeholders and incorporate feedback.

Refer to the **Liquid Handling Reference Guide** (external document) for liquid-transfer methodology.

Be mindful of tip and other consumable usage during testing to conserve materials.

### 3.4 Clean Up the Method

Remove unnecessary labware, variables, and steps. If disabled steps remain, add comments explaining why. Clear warnings from the Output window.

![Page 10 Image](image/venus_best_practices_p010_img001.jpeg)

### 3.5 Save and Export

Back up frequently and maintain version control when saving/exporting methods.

- Saving: [[Saving and Exporting|Saving and Exporting#saving]]
- Exporting: [[Saving and Exporting|Saving and Exporting#exporting]]

## 4) HSL Flow and Robustness Checklist (Integrated Essentials)

Use this checklist while implementing the process above.

### 4.1 Control Flow

- Use `if` / `if...else` for explicit branching and guard conditions: [[Conditional Statements|Essentials/Controlling Program Flow#using-conditional-statements]]
- Prefer loops over copy/paste repetition: [[Loops|Essentials/Controlling Program Flow#using-repetition-or-loops]]
- Use `break` for clear early-exit behavior in loops: [[break|Essentials/Controlling Program Flow#using-break-statements]]
- For parallelizable independent operations, use threaded function entry points carefully: [[Parallelism|Essentials/Controlling Program Flow#parallelism]]

### 4.2 Method Structure and Tracing

- Keep one clear entry point (`method`) and modular helper functions: [[Writing Methods|Essentials/Writing Methods]]
- Trace milestones, key computed values, and sub-method boundaries: [[Tracing|Essentials/Writing Methods#tracing]]

### 4.3 Error Handling

- Use `onerror goto` handlers for runtime fault paths
- Use `resume next` only where continuation is intentional and safe
- Clear and inspect `err` state in handlers

Reference: [[Understanding User-Defined Error Handling|Essentials/Understanding User-Defined Error Handling]].

### 4.4 Automation (if applicable)

- Create COM objects via `CreateObject()`
- Use/validate properties and methods with explicit flow guards
- Release object references in special cases where explicit cleanup is required

Reference: [[Using Automation|Essentials/Using Automation]].
