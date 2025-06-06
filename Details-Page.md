# Details Page
The _Details_ page provides a secondary interface to interact with/inspect the
taxonomy. Compared to the _Taxonomy_ page, this page is focused on the active
(selected) taxon and shows all available information about the taxon in a
multi-column layout.

It also includes a minimized version of the tree viewer from the _Taxonomy_ page
to change the currently active (selected) taxon. It does not, at this stage,
allow to switch between different copies of the taxonomy and always shows the
copy selected on the _Taxonomy_ page.

**Important:** explicitly discarding changes or leaving the _Details Page_ when
in edit mode will automatically discard any unsaved change **without** asking
for confirmation.

### Visibility
This page is public and can viewed by any visitor of the EukMap website.

The editor mode supported by this page requires users to the _Contributor_
privileges and the user must have selected a _Proposal._ Otherwise, the editor
toolbar (`B.6`) is not shown.

## View Mode
[[screenshots/pages/details-page-view.svg]]

### UI Components
<dl>
  <dt>B.6</dt>
  <dd>
    Toolbar providing buttons to enter _edit mode_ or to close the
    <em>Details</em> page </em> returning to the <em>Taxonomy</em> page.
  </dd>
  <dt>CL</dt>
  <dd>
    Detailed <em>Change Log</em> listing all changes accepted with the selected
    proposal. Each entry in the <em>change log</em> lists the affected taxon, a
    short description of the change (<em>taxonomic operation</em>), the author
    of the change, the reviewer accepting the change, and the date the change
    was accepted.
  </dd>
  <dt>T</dt>
  <dd>
    All information available about the selected taxon, the <em>Change Log</em>
    showing recent changes applied to the taxon, and <em>Tree Viewer</em>
    providing the taxonomic context (neighborhood) of the selected taxon.
  </dd>
  <dt>Tr</dt>
  <dd><p>
      The <em>Tree Viewer</em> showing the selected taxonomy and the selected
      taxon, whose information is shown on the <em>Details</em> page. The viewer
      is linked with <em>Tree Viewer</em> shown on the <em>Taxonomy</em> page,
      i.e. the taxon selected on the <em>Details</em> page will also be selected
      when changing back to the <em>Taxonomy</em> page.
    </p><p>
      In <em>view mode,</em> the <em>Tree Viewer</em> may be used to change the
      currently selected taxon.
    </p>
  </dd>
  <dt>Tr.4</dt>
  <dd>
    Status bar showing the selected copy of the taxonomy and the selected taxon.
    For visitors, the selected taxonomy will always be the (latest) release of
    the taxonomy. Logged in users, additionally, have access to the current
    taxonomy, and possibly draft proposals.
  </dd>
</dl>

## Edit Mode
[[screenshots/pages/details-page-edit.svg]]

### UI Components
<dl>
  <dt>B.7</dt>
  <dd>
    Toolbar providing buttons to <em>discard</em> or <em>save</em> changes.
    Additionally, the tool a button to return to the <em>Taxonomy</em> page.
    Close the <em>Details</em> page while in <em>edit mode</em> has the same
    effect as discarding changes.
  </dd>
  <dt>CL</dt>
  <dd>
    The <em>Change Log</em> remains visible in <em>edit mode.</em> It cannot be
    changed as it is automatically created by the application.
  </dd>
  <dt>T</dt>
  <dd>
    The page shows the same taxon details in <em>edit mode</em> but allows users
    to apply changes to the taxon.
  </dd>
</dl>

## Screenshots
* [details-page-view.svg](screenshots/pages/details-page-view.svg)
* [details-page-edit.svg](screenshots/pages/details-page-edit.svg)

**NOTE:** \
Opening the SVG will not show the embedded screenshot of the _Details_ page.
It shows the annotations, only. After downloading the SVG, both the annotations
and the embedded screenshot screenshot will be shown. This seems to be a
limitation of GitHub when accessing (showing) the SVG directly.