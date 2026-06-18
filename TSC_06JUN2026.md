AWSF RMTC TSC Meeting - June 5, 2026
 
### Voting member attendance
[X] John McCarten, Wētā FX
[ ] Kimball Thurston, Wētā FX
[X] Troy Tobin, RSP
[X] Juan Buhler, Imageworks
[X] Jonathan Swartz, NVIDIA
 
##Agenda
 
* PRs
* Ticket review
* Dataset technical limitations discussion
* Update on RMTC Weta PRs
 
## Action Items
* John to complete setup of the new GitHub runner with Niall Leningham and expose it for repository replication.
* John to merge the remaining PR related to Claude usage, pending any objections.
* Juan to attend TAC working group meetings, provide updates from those sessions, and improve communication between the TSC and working groups.
* John to refactor the asset manager system to support composite asset managers, including file system support and potential Hugging Face integration.
* John to make the storage backend selection (e.g. Neo4j vs Apache AGE) configurable and move Neo4j-specific setup into a separate implementation where appropriate.
* John to update the entity schema documentation in Confluence to reflect recent code changes (sessions, jurisdictions, parties, etc.).
* Troy to develop additional licensing and rights-management examples for the examples folder, including potential internal studio approval register scenarios.
* John to prepare and circulate TAC annual review materials (project overview, contributor statistics, demo, logos, and contributor information) for feedback before submission to Kimball.
* All team members to review the upcoming code drop in develop, especially the new dataset and asset management functionality.
* Jonathan to continue following up on CLA status with leadership and provide updates when available.
* Interested team members to attend the TAC review session on the 24th to help answer questions and provide feedback.
 
##Notes
 
### Quick Recap
 
The meeting focused on reviewing progress, open tickets, and upcoming deliverables for the RMTC project.
 
John led the discussion through agenda items including PR reviews, contributor updates, infrastructure work, and preparation for the upcoming TAC annual review on the 24th.
 
Key topics included:
* Progress on the new GitHub runner for repository replication.
* Review and closure of outstanding pull requests.
* Design of a composite asset manager system capable of switching between storage backends (e.g. file systems and Hugging Face) based on URI schemes or patterns.
* Feedback from Jonathan on making the asset manager extensible through regex-based routing.
* A deep dive into rights and licensing use cases for AI models and datasets, presented by Troy, covering permissive licenses, show-restricted models, in-house trained models, research-only models, and time-bound licenses.
* Discussion of dataset concepts such as collections and aggregations, including current limitations in the implementation that need refinement.
 
Overall, the team agreed that most of the proposed licensing scenarios can be supported within the current system design, with a few edge cases requiring additional consideration.
 
###Project Updates and Asset Manager Architecture
 
John reported progress on internal repository replication infrastructure, with Niall Leningham assisting in setting up a GitHub runner to mirror repositories to the Wētā FX GitHub organisation.
 
Most pull requests have now been reviewed and closed, leaving one final PR related to Claude usage pending merge approval.
 
A major discussion focused on the asset manager architecture. John outlined a plan for a composite asset manager that can route asset operations to different backends (such as local file systems or Hugging Face) based on URI schemes. Jonathan suggested making the routing extensible through regex pattern matching, which the group agreed would make the system more flexible and future-proof.
 
The team also discussed:
* Representation at TAC working group meetings.
* Improving communication between the TSC and working groups.
* Updating Confluence documentation for the evolving entity schema.
* Making the graph database backend more configurable and reducing Neo4j-specific assumptions in the open-source implementation.
 
###Licensing and Rights Management Scenarios
 
Troy presented several real-world rights-management scenarios for AI models and datasets, including:
* Fully permissive/open models.
* Models restricted to specific productions or shows.
* In-house trained models with internal-only usage rights.
* Research-only models that may later receive commercial licenses.
* Time-bound licenses that expire after a defined period.
 
John explained that the RMTC design can support most of these scenarios through:
* Rights transformations.
* Unique artifact URIs.
* Explicit license revocation and replacement workflows.
 
The discussion also highlighted some edge cases, particularly around derivative models and URI uniqueness, which may require additional design constraints.
 
###System Edge Cases and Dataset Concepts
 
John and Troy discussed whether rights changes should propagate through symlinked assets. The consensus was that symlink-based rights mutation should be avoided because it introduces ambiguity and operational risk.
 
John suggested that Troy create concrete examples in the examples folder once the new code drop is available, rather than testing against the current in-progress develop branch.
 
The team also reviewed the current dataset architecture, including collections and aggregations. John noted that the current implementation has some limitations and assumptions that need refinement before broader adoption.
 
###TAC Annual Review Preparation
 
The TAC annual review on the 24th will include:
* A project overview.
* Governance and contributor information.
* Contributor statistics.
* A live or recorded demo of an updated production use case.
 
John will circulate draft materials for review before final submission to Kimball.
 