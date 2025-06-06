# Release Page
The _Release_ page (`R`) shows information about all public releases of the
taxonomy. It is split into three columns: _list of release_ (left column),
_release details_ (middle column), and the third (right) column holding the
_change log_ and available exports.

The left column lits all release of the taxonomy and provides minimal
information about each release: the release version, the user who published the
release and the date the release was published. The _release details_ (middle
column) provides additional information about the selected release and the right
column provides a list of proposals (changes) that were accepted into the
release and the detailed change log of each proposal.

## Visibility
This page is public and can viewed by any visitor of the EukMap website.

## UI Components
[[screenshots/pages/releases-page.svg]]
<dl>
  <dt>CL</dt>
  <dd>
    Detailed <em>Change Log</em> listing all changes accepted with the selected
    proposal. Each entry in the <em>change log</em> lists the affected taxon, an
    automatically created (short) description of the change (<em>taxonomic
    operation</em>), the author of the change, the reviewer accepting the change,
    and the date the change was accepted.
  </dd>
  <dt>P.1</dt>
  <dd>
    Summary of a <em>proposal,</em> most importantly it shows the author
    responsible for proposing the changes, the review that accepted the changes
    into the current <em>Candidate</em> taxonomy, and the date the changes
    (proposal) was accepted.
  </dd>
  <dt>R.1</dt>
  <dd>
    Release information including the version of the release, the user who
    published the release, the date the release was published, a (optional)
    description summarizing changes in the release, and the unique identifier
    (<em>UUID</em>) of the release.
  </dd>
</dl>

## Screenshots
* [release-page.svg](screenshots/pages/releases-page.svg)

**NOTE:** \
Opening the SVG will not show the embedded screenshot of the _Releases_ page.
It shows the annotations, only. After downloading the SVG, both the annotations
and the embedded screenshot screenshot will be shown. This seems to be a
limitation of GitHub when accessing (showing) the SVG directly.