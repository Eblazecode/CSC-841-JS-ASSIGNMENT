# Test Plan and Test Report

| ID | Feature | Test input/action | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| T01 | Student create | Valid student fields | Student appears in list | | |
| T02 | Validation | Empty full name | Clear validation message | | |
| T03 | Duplicate | Existing matric number | Duplicate rejected | | |
| T04 | Search | Existing matric number | Matching student shown | | |
| T05 | Update | Change department | Updated value displayed | | |
| T06 | Delete | Confirm deletion | Record removed | | |
| T07 | Registration | Register for course | Registration appears | | |
| T08 | Duplicate registration | Register same course again | Duplicate blocked | | |
| T09 | Persistence | Refresh application | Demo data restored | | |
| T10 | API failure | Simulate failed request | Error state displayed | | |
| T11 | Safe rendering | Submit text containing HTML-like characters | Displayed as text, not executed | | |
| T12 | Accessibility | Navigate using keyboard | Main actions reachable | | |

Add further unit, integration and manual tests. Attach evidence where appropriate.
