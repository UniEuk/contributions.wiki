# Proposals Page

[[screenshots/pages/proposals-page.svg]]

## Description
The _Proposals_ page (`P`) lists all proposals a user can access and details of
the active (selected) proposal, if any. It is split into two columns: The
_proposal list_ (left column), and _proposal details (right column).

The _proposal list_ provides a brief overview of all proposals a user can access.
This includes both proposals created by the user and proposal created by other
users that require review. Proposal requiring review are only listed if the
logged in user has the _Reviewer_ role.

The right column provides details about the active proposal, if the user has
selected a proposal. The columns header includes the proposal's name, its status
and a toolbar that allows the user to edit or delete the proposal, or change the
proposal's status. See [[Proposals]] for a detailed description of the different
status a proposal may assume.

The lower part of the details column provides additional information about the
proposal, like evidences supporting the proposed changes, a detailed list of all
proposed changes (_Change Log_), it allows the creator of the proposal to invite
other users to contribute to the proposal, and it allows discussions amongst the
contributors.

The _Overview_ tab does not currently provide any information.

## Visibility
The page requires users to be logged having the _Contributor, Reviewer,_ or
_Taxonomic Coordinator_ role.

Visitors not logged in, will be asked to log in.

## UI Components
<dl>
  <dt>B.8</dt>
  <dd>
    Toolbar providing a button to create a new proposal.
  </dd>
  <dt>B.9</dt>
  <dd>
    Proposal toolbar allowing to edit or delete the proposal, or to change the
    status of the proposal. See [[Proposals]] for a detailed description of the
    different status a proposal may assume.
  </dd>
  <dt>P.1</dt>
  <dd>
    Summary of a <em>proposal,</em> most importantly it shows the author
    responsible for proposing the changes, the review that accepted the changes
    into the current <em>Candidate</em> taxonomy, and the date the changes
    (proposal) was accepted.
  </dd>
  <dt>P.2</dt>
  <dd>
    Status of the selected proposal, any of: <em>Open (Needs Work), Postponed,
    Proposed, In Review, Accepted,</em> or <em>Rejected.</em> Changes many only
    be made to the taxonomy on a proposal that are <em>Open.</em>
  </dd>
</dl>

## Screenshots
* [proposals-page.svg](screenshots/pages/proposals-page.svg)

**NOTE:** \
Opening the SVG will not show the embedded screenshot of the _Proposals_ page.
It shows the annotations, only. After downloading the SVG, both the annotations
and the embedded screenshot screenshot will be shown. This seems to be a
limitation of GitHub when accessing (showing) the SVG directly.