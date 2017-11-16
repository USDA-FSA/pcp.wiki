## Summary
The 2.0.0 update may contain breaking changes since this delivery is quite big, so this page was set up to document as much as possible steps to be taken my the PCP dev team to implement

### What's changed or new

The **Short Answer** is https://github.com/USDA-FSA/pcp/milestone/1?closed=1. The **Detailed answer** is below, they are either **New** features or **Updated** items. I would **_tackle the updates/changes first_** to avoid conflicts - most are very simple - before diving into the new features.

## Download

1. [Sharepoint UX Prototype directory](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/)
1. **or** PCP repo's [Releases](https://github.com/USDA-FSA/pcp/releases/tag/2.0.0)

## UPDATED

### Update fsa-style dependency version

You'll need to do this **before doing anything else** below. Follow the steps listed on **[fsa-style-dependency](https://github.com/USDA-FSA/pcp/wiki/Implementing-2.0.0---fsa-style-dependency)**

### Add labels to Price Discovery

* https://github.com/USDA-FSA/pcp/issues/9 and https://github.com/USDA-FSA/pcp/issues/38
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_discovery-labels.webm) 
* UX Prototype: 
    * [Mixed](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_discovery.html)
    * [All Complete](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_discovery__complete.html)

### Anchor link vs flat button

* https://github.com/USDA-FSA/pcp/issues/30

### Content Tabs and Stepped Tabs: anchor or button

* https://github.com/USDA-FSA/pcp/issues/36

### Rift Marker as `<button>`

* https://github.com/USDA-FSA/pcp/issues/17

### Title Action Bar button is now `fsa-btn--large`

* https://github.com/USDA-FSA/pcp/issues/19

### Badge as `<button>` instead of `<span>`

* https://github.com/USDA-FSA/pcp/issues/10

### Sticky table header rows

* https://github.com/USDA-FSA/pcp/issues/29

## NEW

Newly-delivered design features.

### Phase: Initialize

* https://github.com/USDA-FSA/pcp/issues/42
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_initialize.webm) 
* [UX Prototype](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_discovery.html)

### Phase: Closing
* https://github.com/USDA-FSA/pcp/issues/8
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_closing.webm) 
* [UX Prototype](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_closing.html)

### Phase: Review

* https://github.com/USDA-FSA/pcp/issues/27 
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_review.webm) 
* [UX Prototype](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_review.html)

### Phase: Publish

* https://github.com/USDA-FSA/pcp/issues/3 
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_publish.webm) 
* [UX Prototype]()

### Empty Adjustments Panel

* https://github.com/USDA-FSA/pcp/issues/34
* [Screencast](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/screencasts/2.0.0_empty-adjustment-panel.webm) 
* [UX Prototype](https://sharepoint.fsa.usda.net/mgr/itsd/architecture/EA_Team/Shared%20Documents/ARCHITECTURE%20DOMAINS/LOB%20-%20Commodity%20Ops/PCP%20II%20Project/UX/Design/prototypes/master/workflow_mapping__empty-state-panel.html)
