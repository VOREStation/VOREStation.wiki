Welcome to the VOREStation code wiki! There's a lot that needs to be added here, but for now, this page will just explain what the labels mean on different issues. Eventually this will be moved to another page.

All labels are defined below:

<hr>

## Type
All issues and pull requests must be labeled with a type tag. The types are defined as follows:

### Bug
- An existing functionality is not behaving as desired. If the bug is known to affect Polaris code too, ensure you report it there as well, and leave a link to the Polaris Github issue in the issue posted here.

### Feature
- Either an existing functionality is behaving as desired but is being changed, or a new functionality is being added. If this is a change to the map, use the "Map" tag instead.

### Fluff
- The issue regards a specific player, such as custom items, or a changes to an existing whitelist.

### Icon
- The issue regards a change to a .dmi file.

### Map
- The issue regards a change to the map. If the change is to correct an error, use the "Bug" label instead.

### Refactor
- Functionality should not be changed, but the code is being reorganized to be more easily read or allow for future improvements.

### Misc
- Desired changes do not affect the code at all, such as changes to the README.md file, or licensing information.

### Vore-related
- The issue is directly relevant to vore.

<hr>

## Priority
All issues are to be given a priority. Some pull requests are given priority, but this is not required. Priority is defined as follows from most to least urgent as follows:

### BLOCKER
- (As a bug) The entire game cannot be started or cannot run to the end of a round because of this bug.<br>
**Example:** The server crashes after 10 minutes of gameplay.
- (As a feature) The feature must be added as a requirement for why players come to play on the server.<br>
**Example:** Adding the ability to eat people.

### Severe
- (As a bug) A certain job or feature is essentially unusable because of a bug.<br>
**Example:** Stun batons do not stun people.
- (As a feature) An existing functionality is being reworked to behave distinctly differently than before.<br>
**Example:** Replacing cloning with re-sleeving.

### Moderate
- (As a bug) A certain job or feature clearly does not behave as intended, but the bug does not prevent the feature from working.<br>
**Example:** Guns unload from the bottom of the magazine instead of the top.
- (As a feature) An existing functionality is improved or changed to better perform its original purpose.<br>
**Example:** Making it so guns can be held in two hands for better accuracy.

### Minor
- (As a feature or bug) The issue is purely cosmetic, or the issue has no impact on gameplay, or the issue describes a bug that requires such extensive and elaborate steps to reproduce that no sane person would stumble on it by accident.<br>
**Example:** Alien blood is red instead of green.

<hr>

## Task
Some issues and pull requests must have certain tasks finished before they can be completed. These tasks are defined as follows:

### Explain better
- The issue is explained poorly, and will be closed if it is not explained better soon.

### Needs Testing
- As an issue, the code must be tested to confirm a bug's existence, or how to reproduce it.
- As a pull request, the code being showcased in the pull request must be tested to ensure it functions as desired before being merged.

### Requires Discussion
- Admin and community input is required before the issue or pull request can be finalized.

<hr>

## Status
Issues and pull requests may be assigned certain status tags. These statuses are defined as follows:

### Approval Pending
- Awaiting approval by admins.

### Cannot Merge
- Only appears in pull requests. The code cannot be merged due to conflicts or game-breaking bugs. If the problems are not resolved, pull requests with this tag should be closed after at least a week of inactivity.

### Cannot Reproduce
- Only appears in bug issues. The bug cannot be seen following the currently given steps to reproduce. Issues with this tag should be closed.

### Do Not Merge
- Only appears in pull requests. Do not merge the code until the tag is removed by the same person who added it, or by an overriding developer.

### Duplicate
- The issue or pull request was already handled previously. When assigning this tag, link in the comments to the prior issue/pull request and close the newer one. In the case of bugs, if the old issue has been closed, re-open it and remove the "Resolved" or "Works In Latest Build" tag.

### Hotfixed
- Only appears in bug issues. The aformentioned bug was fixed, but the fix is temporary, and should be replaced with a better solution as soon as possible.

### Invalid
- Only appears in issues. The aformentioned issue either talks about a bug that has already been solved, or a feature that already exists.

### Resolved
- Only appears in issues. The aformentioned issue is satisfied by an upcoming pull request or commit. When the changes are merged, the resolved issue should be closed. (To do this automatically, include "Fixes" or "Resolves" followed by the issue # in the description of the PR/commit.)

### Successfully Tested
- Only appears in pull requests. The code shown in the pull request has been tested to ensure quality.

### Won't Add
- Only appears on features. The changes suggested by the aformentioned feature will not be added due to the feature being undesired.

### Won't Fix
- Only appears on bugs. The aformentioned bug will not be fixed due to the bug not being worth fixing, or not possible to fix.

### Works In Latest Build
- Only appears in issues. Similar to the Resolved tag, the aformentioned issue is satisfied by a prior pull request or commit, but the point at which the issue was satisfied is unknown, except that it is currently satisfied.

<hr>

## Misc. Tags
These tags do not fit into other tag categories at this time.

### Do Not Merge
- Only appears in pull requests. The pull request is not to be merged until this tag is removed.

### Poorly Explained
- The issue or pull request's description doesn't provide sufficient information about its self.