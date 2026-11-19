# Voting member attendance
- [X] John McCarten, Wētā FX
- [ ] Kimball Thurston, Wētā FX
- [ ] Troy Tobin, RSP
- [X] Juan Buhler, Imageworks
- [X] Jonathan Swartz, NVIDI

# Agenda
* Discuss PR update
* [@sam.richards](https://academysoftwarefdn.slack.com/team/U0191QYUGET) to discuss Damicus
* [@Vincent](https://academysoftwarefdn.slack.com/team/U0BGWU65FQR) to discuss the REST server
* [@Vincent](https://academysoftwarefdn.slack.com/team/U0BGWU65FQR) incoming changes to make show use case approvals more explicit

# Actions
- John: Merge the current PR into main.
- John: Continue chasing John Murtick at the LF to get legal guidance regarding the amount of human transformation required for purely generated files.
- John: Reach out to Kimball to let him know JT will be contacting him.
- JT: Reach out to Kimball regarding scale.
- JT: Share the Scale Conference link in the Slack channel.
- Juan: Continue to follow up with the contact at Order Desk.
- Juan: Try to get in touch with the group at Sony doing AI provenance work to see if they can adopt or unify with the current standard.
- Sam: Post the link to the Damakus webpage in the meeting channel.
- Sam: Arrange a follow-up meeting with Michele Scaletti to discuss Damicus and RMTC integration.

# Notes

## Project Progress and Action Items

The team reviewed action items from the previous meeting, with John reporting that he had addressed Juan's comments and pushed a new version of the PR. Juan mentioned potential collaboration with a Sony group working on AI provenance, while John noted ongoing efforts to obtain legal guidance regarding pure generated files from LF. The team confirmed the John Hopkins workshop will take place March 1-4, though Linda's specific updates about Ubuntu 20 dependency installation were not provided as she was not present on the call. Several follow-up actions remain pending, including reaching out to Kimball and continuing discussions with the LF regarding legal guidance.

## Damicus Framework Integration Discussion

Sam presented the Damicus framework, a classification system developed to help studios and vendors define policies for AI model usage across five dimensions: data, model, infrastructure, code, and use cases. The framework uses a color-coded system to visually indicate risk levels and includes predefined classifications for common policies. John expressed interest in integrating Damicus with RMTC's existing license and rights system, suggesting that RMTC could use Damicus classifications to enforce model access controls and add watermarked metadata to outputs. Vincent demonstrated a new web-based REST API interface for RMTC that allows browsing and querying of models, datasets, and rights, which represents a move from the previous PyQt production-style UI to something more suitable for legal teams and external production use.

John: Check in with MovieLabs to see the status of proposing RMTC as the implementation of their standards.