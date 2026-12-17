# FAQ — IT and security

### Where does our data go?
The index, graph memory, and rules stay on your instance. The stack runs in your cloud accounts or on your machines.

### How are agents isolated?
Every agent works in its own sandbox, within the file and command limits you set. A passkey protects every instance. Nothing is published or sent externally unless the company approves it.

### Can an agent write to our ERP or CRM on its own?
No. Writes to a system of record wait for a person to release them. A person reviews only what breaks a rule.

### How are keys and access handled?
Keys are managed in cloud KMS. Access is delegated and scoped per agent. Containers exist only for the length of a task, on spot or reserved compute.

### Is there an air-gapped option?
Yes, for sensitive data.

### Is there an audit trail?
Yes. Every session, model call, and tool call is on record, and every run writes its own report: units of work, cost per unit, and exceptions.

### Are you SOC 2 or GDPR certified?
No. The stack is **built for SOC 2, GDPR and the EU AI Act** — that is design intent. Machinespeed holds no certification today and does not display an official seal.

### Which models and clouds are supported?
Bring your own: major frontier and open models, major clouds, and on-prem compute. Model routing picks the right model for the task.
