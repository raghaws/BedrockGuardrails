Amazon Bedrock Guardrails helps you build generative AI applications at scale with customizable safeguards that help filter harmful content, detect hallucinations, and redact sensitive information. With industry-leading multi-modal toxicity detection that blocks up to 88% of harmful content, you can filter hate speech, insults, sexual content, violence, misconduct, and prompt attacks using configurable thresholds that match your specific needs. Guardrails also helps you detect and redact personally identifiable information (PII) in user inputs and model responses, with options to select from predefined PII types or define custom sensitive-information types using regular expressions.

Create a Simple UI (No Login required)that integrates with Amazon Bedrock Guardrails where the user can demonstrate the following. Let the UI capture required input for the demonstration. In the demonstration, keep switch Bedrock Guardrails ON/OFF to show respective behaviors.
Demonstrate these capabilities
1. Prompt injection and system prompt leakage using prompt attack filter
2. Sensitive information disclosure for PII detection and redaction
3. Contextual grounding for hallucination checks on RAG responses, use a folder called "datastore" where the user can keep some .txt files as the source of information for grounding. Create 5 files of synthetic data in the context of loan lending policies. Amazon Bedrock Guardrails shall use these files for contextual grounding.
4. Handling custom formats for guardrails for India specific Aadhaar format and PAN format 
5. Keep enough logs and checks to demonstrate important stages of the user flow for deep dive analysis.

Region: ap-south-1
UI: ReactJS

Create a additional_details.md that provides the details on the following:
1. Classic vs Standard tier about Standard routes across APAC Regions

Additional requirements:
Create a separate deployment and un-deployment script for accessing UI through CDN.

