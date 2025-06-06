# Candidate Page

[[screenshots/pages/candidate-page.svg]]

## Description
The _Candidate_ page (`C`) shows information about changes that have been merged
into the current _Candidate_ taxonomy. It is split into three columns:
_candidate information_ (left column), _accepted proposals_ (middle column), and
the _change log_ (right column).

The _candidate information_ column, currently, does not provide any information.
Later it may provide information about the state of the _Candidate_ taxonomy:
total taxa, and taxa that have been changed since the latest release (created,
renamed, updated, moved, deleted). The middle column lists all proposals that
have been accepted into the _Candidate_ taxonomy since the latest public release.
Additionally, it lists changes that have been applied to the _Candidate_
taxonomy, directly. The right column shows a detailed _change log_ of changes
accepted with the proposal selected in the middle column.

## Visibility
The page requires users to be logged in but does not require specific privileges.

Visitors not logged in, will be asked to log in.

## UI Components
<dl>
  <dt>CL</dt>
  <dd>
    Detailed <em>Change Log</em> listing all changes accepted with the selected
    proposal. Each entry in the <em>Change Log</em> lists the affected taxon, an
    automatically created (short) description of the change (<em>taxonomic
    operation</em>), the author of the change, the reviewer accepting the change,
    and the date the change was accepted.
  </dd>
  <dt>P.1</dt>
  <dd>
    Summary of a <em>proposal,</em> most importantly it shows the author
    responsible for proposing the changes, the review that accepted the changes
    into the current <em>Candidate</em> taxonomy, and the date the changes
    (proposal) were accepted.
  </dd>
</dl>

## Screenshots
* [candidate-page.svg](screenshots/pages/candidate-page.svg)

**NOTE:** \
Opening the SVG will not show the embedded screenshot of the _Candidate_ page.
It shows the annotations, only. After downloading the SVG, both the annotations
and the embedded screenshot screenshot will be shown. This seems to be a
limitation of GitHub when accessing (showing) the SVG directly.