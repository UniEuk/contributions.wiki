# Taxonomy Page
The _Taxonomy_ page provides the main interface of the EukMap platform to
interact with/inspect the taxonomy: It provides an interactive tree to browse
different versions of the taxonomy and a sidebar showing details about the
active (selected) taxon.

## Visibility
This page is public and can viewed by any visitor of the EukMap website.

Additionally, logged in users can inspect the current _Candidate_ taxonomy, a
preview of the next release, and propose changes if the logged in user has
_Contributor_ privileges.

## Release Taxonomy
### UI Components
[[screenshots/pages/taxonomy-page-release.svg]]
<dl>
  <dt>B.1</dt>
  <dd>
    <p>
      Dropdown box allowing to switch between releases of the taxonomy, the
      current <em>Candidate</em> taxonomy and <em>Proposal</em>.
    </p><p>
      Visitors of the EukMap website, will only be able to switch between
      releases of the taxonomy but do not have access to the <em>Candidate</em>
      taxonomy and <em>Proposals</em>. Logged in users are required to have any
      of the of the <em>Contributor, Reviewer</em>, or <em>Taxonomic
      Coordinator</em> roles to access proposal. Additionally, users must either
      be the owner of a <em>Proposal</em>, be invited to contribute to a
      <em>Proposal</em> or have the <em>Reviewer</em> role to access
      <em>proposed</em> proposals.
    </p>
  </dd>
  <dt>B.2</dt>
  <dd>
    Header (and toolbar) of the <em>taxon sidepanel</em>. It shows the
    (abbreviated) name of the selected and allows to close the sidepanel
    (button on the left) or to switch the <em>Details</em> (button to the right).
  </dd>
  <dt>CL</dt>
  <dd>
    The most recent <em>Change Log</em> entry affecting the selected taxon. When
    a release taxonomy is shown, this is the latest published change affecting
    the taxon. All other changes affecting the taxon are shown on the
    <em>History</em> tab of the <em>taxon sidepanel</em> (<code>T</code>).
  </dd>
  <dt>T</dt>
  <dd>
    Sidepanel showing details about the selected taxon.
  </dd>
  <dt>Tr</dt>
  <dd>
    The <em>Tree Viewer</em> showing the the selected (<em>Release</em>)
    taxonomy.
  </dd>
  <dt>Tr.1</dt>
  <dd>
    <p>
      A <em>leaf node (taxon)</em> in the taxonomy that does not have children.
      Leaf taxa are indicated by an orange circle with white fill. Additionally,
      the name of the taxon is displayed to the right of the circle.
    </p><p>
      A taxon may be active and or selected. The active taxon is highlighted by
      a blue overlay covering the the circle. For the selected taxa, the taxon's
      name is coloured in blue and, additionally, the name is underlined.
    </p>
  </dd>
  <dt>Tr.2</dt>
  <dd>
    A <em>group node (taxon)</em> in the taxonomy that contains other taxa.
    Group taxa are indicated by an orange circle with orange fill. Additionally,
    the name of the taxon is displayed to the left of the circle.
  </dd>
</dl>

## Candidate Taxonomy

### UI Components
[[screenshots/pages/taxonomy-page-candidate.svg]]
<dl>
  <dt>B.3</dt>
  <dd>
    <p>
      Button to create a new _Proposal_ from the current _Candidate_ taxonomy.
    </p><p>
      This toolbar is only available if the user has selected the
      <em>Candidate</em> taxonomy <b>and</b> the user has the any of the
      <em>Contributor, Reviewer,</em> or <em>Taxonomic Coordinator</em> roles.
    </p>
  </dd>
  <dt>CL</dt>
  <dd>
    The most recent <em>Change Log</em> entry affecting the selected taxon. When
    the <em>Candidate</em> taxonomy is shown, this is the latest accepted change
    affecting the taxon in the <em>Candidate</em> taxonomy. All other changes
    affecting the taxon are shown on the <em>History</em> tab of the <em>taxon
    sidepanel</em> (<code>T</code>).
  </dd>
  <dt>Tr</dt>
  <dd>
    The <em>Tree Viewer</em> showing the the <em>Candidate</em> taxonomy.
  </dd>
  <dt>Tr.3</dt>
  <dd>
    A taxon that is not locked by any proposal. Locking the taxon by creating a
    proposal, will allow to propose changes affecting the taxon and any of its
    children.
  </dd>
  <dt>Tr.4</dt>
  <dd>
    A taxon that is locked by a proposal other than the currently selected
    version of the taxonomy. The taxon and any of its children can only be
    changed, if the logged in user has access to the proposal and that proposal
    is selected.
  </dd>
</dl>

## Proposal Taxonomy

### UI Components
[[screenshots/pages/taxonomy-page-proposal.svg]]
<dl>
  <dt>B.4</dt>
  <dd>
    <p>
      <em>Taxonomic</em> toolbar providing access to the <em>taxonomic operations</em>:
      <em>create, rename, move, replace,</em> and <em>delete</em>.
      The <em>update</em> operation can be accessed via the <em>Details</em>
      page (<code>B.5</code>).
    </p><p>
      This toolbar <b>is only available</b> if the user has selected an
      <b>open</b> proposal and the active (selected) taxon <b>is part</b> of the
      proposal (`Tr.6`). If the active (selected) taxon <b>is not part</b> of
      the selected proposal (`Tr.5`), then the toolbar is <b>not available.</b>
    </p>
  </dd>
  <dt>B.5</dt>
  <dd>
    <p>
      A button switching to the <em>Details</em> page in <em>Edit Mode</em>.
    </p><p>
      This button is only available if the user has selected an <em>open</em>
      proposal and the user has permission to propose changes within this
      proposal.
    </p>
  </dd>
  <dt>CL</dt>
  <dd>
    The most recent <em>Change Log</em> entry affecting the selected taxon. When
    a <em>Proposal</em> taxonomy is shown, this is the latest change affecting
    the selected taxon, only considering changes from the selected proposal.
    All other changes affecting the taxon are shown on the <em>History</em> tab
    of the <em>taxon sidepanel</em> (<code>T</code>).
  </dd>
  <dt>Tr</dt>
  <dd>
    The <em>Tree Viewer</em> showing the the selected <em>Proposal</em> taxonomy.
  </dd>
  <dt>Tr.5</dt>
  <dd>
    A taxon that <b>is not part</b> of the selected proposal. This taxon and any
    of its children <b>cannot be changed</b> as part of the selected proposal.
  </dd>
  <dt>Tr.6</dt>
  <dd>
    A taxon, that <b>is part</b> of the selected proposal. Changes affecting the
    taxon and any of its children <b>may be proposed.</b>
  </dd>
</dl>

## Screenshots
* [taxonomy-page-release.svg](screenshots/pages/taxonomy-page-release.svg)
* [taxonomy-page-candidate.svg](screenshots/pages/taxonomy-page-candidate.svg)
* [taxonomy-page-proposal.svg](screenshots/pages/taxonomy-page-proposal.svg)

**NOTE:** \
Opening the SVG will not show the embedded screenshot of the _Taxonomy_ page.
It shows the annotations, only. After downloading the SVG, both the annotations
and the embedded screenshot screenshot will be shown. This seems to be a
limitation of GitHub when accessing (showing) the SVG directly.