# AWS GameDay - Pet Store Challenge Tips

Welcome to the AWS GameDay! This guide will help you navigate the challenges using Amazon Q Developer and AgentCore.

## Quick Tips

### 1. Team Name Customization
**[Hint]** To change your team name:
- Select "Team #" (your current name)
- Click "Modify team name"
- Enter your creative team name (the more creative, the better!)

### 2. Tab Management
**[Helpful]** Open the Quest + 2 tools as separate browser tabs. You'll be switching between them frequently during the first 5-10 minutes to access your environment and connect Amazon Q Developer to the remote code server.

### 3. Knowledge Base Challenge
**[Knowledge Base Challenge]** To complete this challenge:
1. Navigate to the Bedrock Console
2. Click "Knowledge Bases" in the left side menu
3. Open each of the 2 Knowledge Bases
4. Select the Data Source
5. Click the "Sync" button
6. Wait ~30 seconds for sync to complete
7. Submit the challenge

### 4. Access Denied Errors
If you encounter access denied errors, verify you've run the shell script as described in `readme.md`.

### 5. AgentCore Runtime Name
**[AgentCore Runtime Name]** Enter the **Agent Name**, not the Agent ID. The ID includes a randomized alphanumeric string after the name, while the Agent Name is what you specified during deployment.

### 6. Connectivity Test
**[Connectivity Test]** In your Code Server, update the placeholder code with Lambda function names:
1. Find the Lambda function names in the "CloudFormation Output" section of the challenge
2. Use find & replace in the code server to update:
   - Inventory Management Lambda function name
   - User Management Lambda function name

### 7. Product Pricing Challenge
**[Product Pricing]** This is pure prompt engineering:
- Use Amazon Q Developer to craft an effective system prompt
- Combine it with the Business Requirements
- Ensure your output matches the expected JSON response format

### 8. Bundle Deal Challenge
**[Bundle Deal]** Amazon Q Developer can help you modify the code and prompts based on the challenge requirements.

### 9. Security Test
**[Security Test]** Apply AWS Bedrock Guardrails:
1. Locate the `apply_guardrail` function in `pet_store_agent.py`
2. Uncomment the function
3. Create a Bedrock Guardrail in the AWS Console
4. Copy the Guardrail ID and add it to the function
5. Use Q Developer to help with code modifications

---

Good luck, and may the best team win! 🚀
