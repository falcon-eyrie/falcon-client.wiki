# Bitbucket to GitHub Migration Report

**Migration Date:** 2025-11-07 14:12:51
**Source:** Bitbucket `kloostermannerflab/falcon-client`
**Destination:** GitHub `falcon-eyrie/falcon-client`

## Executive Summary

- **Total Issues Migrated:** 12
  - Real Issues: 12
  - Placeholders: 0
- **Total Pull Requests Processed:** 10
  - Migrated: 10
  - As GitHub PRs: 0
  - As GitHub Issues: 10
- **Total Attachments:** 0

## Table of Contents

1. [Issues Migration](#issues-migration)
   - [Issue Types](#issue-types)
2. [Pull Requests Migration](#pull-requests-migration)
3. [Milestones](#milestones)
4. [User Mapping](#user-mapping)
5. [Attachment Handling](#attachment-handling)
6. [Link Rewriting](#link-rewriting)
7. [Migration Statistics](#migration-statistics)

---

## Issues Migration

**Total Issues:** 12

| BB # | GH # | Title | Reporter | State | Kind | Comments | Attachments | Links | Remarks |
|------|------|-------|----------|-------|------|----------|-------------|-------|---------|
| [#1](https://bitbucket.org/kloostermannerflab/falcon-client/issues/1/main-folder-name-change) | [#1](https://github.com/falcon-eyrie/falcon-client/issues/1) | main folder name change | Davide Ciliberti | closed | bug | 5 | 0 | 2 | - |
| [#2](https://bitbucket.org/kloostermannerflab/falcon-client/issues/2/incorrect-error-message-while-stopping) | [#2](https://github.com/falcon-eyrie/falcon-client/issues/2) | Incorrect error message while stopping | Davide Ciliberti | on hold | bug | 2 | 0 | 0 | - |
| [#3](https://bitbucket.org/kloostermannerflab/falcon-client/issues/3/editable-non-externally-writable-states) | [#3](https://github.com/falcon-eyrie/falcon-client/issues/3) | editable non-externally writable states | Davide Ciliberti | closed | bug | 3 | 0 | 2 | - |
| [#4](https://bitbucket.org/kloostermannerflab/falcon-client/issues/4/send-new-graph-definition-to-server) | [#4](https://github.com/falcon-eyrie/falcon-client/issues/4) | send new graph definition to server | Davide Ciliberti | closed | task | 1 | 0 | 2 | - |
| [#5](https://bitbucket.org/kloostermannerflab/falcon-client/issues/5/change-default-message-filters) | [#5](https://github.com/falcon-eyrie/falcon-client/issues/5) | Change default message filters | Davide Ciliberti | closed | enhancement | 1 | 0 | 1 | - |
| [#6](https://bitbucket.org/kloostermannerflab/falcon-client/issues/6/add-gitignore-file) | [#6](https://github.com/falcon-eyrie/falcon-client/issues/6) | add .gitignore file | Davide Ciliberti | closed | task | 1 | 0 | 2 | - |
| [#7](https://bitbucket.org/kloostermannerflab/falcon-client/issues/7/upload-decoding-error-live-plotting-client) | [#7](https://github.com/falcon-eyrie/falcon-client/issues/7) | upload decoding error live plotting client | Davide Ciliberti | resolved | task | 1 | 0 | 2 | - |
| [#8](https://bitbucket.org/kloostermannerflab/falcon-client/issues/8/error-while-loading-nlx_testyaml) | [#8](https://github.com/falcon-eyrie/falcon-client/issues/8) | error while loading nlx_test.yaml | Davide Ciliberti | closed | bug | 1 | 0 | 2 | - |
| [#9](https://bitbucket.org/kloostermannerflab/falcon-client/issues/9/warnings-not-logged) | [#9](https://github.com/falcon-eyrie/falcon-client/issues/9) | Warnings not logged | Davide Ciliberti | resolved | bug | 1 | 0 | 2 | - |
| [#10](https://bitbucket.org/kloostermannerflab/falcon-client/issues/10/liveplotting-of-true-and-decoded-position) | [#10](https://github.com/falcon-eyrie/falcon-client/issues/10) | Liveplotting of true and decoded position | Davide Ciliberti | closed | proposal | 0 | 0 | 0 | - |
| [#11](https://bitbucket.org/kloostermannerflab/falcon-client/issues/11/separate-the-structure-of-a-graph-file) | [#11](https://github.com/falcon-eyrie/falcon-client/issues/11) | Separate the structure of a graph  file (template)... | marine chaput | closed | enhancement | 1 | 0 | 0 | - |
| [#12](https://bitbucket.org/kloostermannerflab/falcon-client/issues/12/adapt-to-the-unique-falcon-build-command) | [#12](https://github.com/falcon-eyrie/falcon-client/issues/12) | adapt to the unique falcon build command | marine chaput | new | bug | 0 | 0 | 0 | - |

### Issue Types

**Unique Issue Types Found:** 4

**Issue Types:**

- **bug**: 6 issues
- **enhancement**: 2 issues
- **proposal**: 1 issues
- **task**: 3 issues

**Issue Type Mapping Summary:**

- **Using native GitHub issue types:** 12 issues
- **Using labels (fallback):** 0 issues
- **No type specified:** 0 issues

**Successfully mapped to native GitHub types:**

- **bug** (6 issues) → GitHub type **Bug**
- **task** (3 issues) → GitHub type **Task**
- **enhancement** (2 issues) → GitHub type **Feature**
- **proposal** (1 issues) → GitHub type **Feature**

**Note:** Use these types in your `issue_type_mapping` configuration to map to GitHub issue types.

---

## Pull Requests Migration

**Total Pull Requests:** 10

| BB PR # | GH # | Type | Title | Author | State | Source → Dest | Comments | Links | Remarks |
|---------|------|------|-------|--------|-------|---------------|----------|-------|---------|
| [PR #1](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/1) | [Issue #13](https://github.com/falcon-eyrie/falcon-client/issues/13) | Issue | issue #3 : editable states | Fabian Kloosterman | MERGED | `issue3-editable` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #2](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/2) | [Issue #14](https://github.com/falcon-eyrie/falcon-client/issues/14) | Issue | Issue4 client side graph construction | Fabian Kloosterman | MERGED | `issue4-client-s` → `master` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #3](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/3) | [Issue #15](https://github.com/falcon-eyrie/falcon-client/issues/15) | Issue | Issue1 reorganize repo | Davide Ciliberti | MERGED | `issue1-reorgani` → `master` | 6 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #4](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/4) | [Issue #16](https://github.com/falcon-eyrie/falcon-client/issues/16) | Issue | Issue6 gitignore | Davide Ciliberti | MERGED | `issue6-gitignor` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #5](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/5) | [Issue #17](https://github.com/falcon-eyrie/falcon-client/issues/17) | Issue | fix parsing processor methods | Fabian Kloosterman | MERGED | `issue8-fix-pars` → `master` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #6](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/6) | [Issue #18](https://github.com/falcon-eyrie/falcon-client/issues/18) | Issue | issue #9 : warning events now properly f... | Fabian Kloosterman | MERGED | `issue9-warning-` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #7](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/7) | [Issue #19](https://github.com/falcon-eyrie/falcon-client/issues/19) | Issue | upload scripts for live plot of decodig ... | Davide Ciliberti | MERGED | `issue7-liveplot` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #8](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/8) | [Issue #20](https://github.com/falcon-eyrie/falcon-client/issues/20) | Issue | Correction falcon_server and simple_clie... | Luca La Fisca | OPEN | `luca-python3-ve` → `master` | 10 | 0 | Migrated as GitHub Issue<br>One or both branches do not exist on GitHub |
| [PR #9](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/9) | [Issue #21](https://github.com/falcon-eyrie/falcon-client/issues/21) | Issue | Fix/update 4python3-7 | marine chaput | MERGED | `fix/update_4pyt` → `master` | 15 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #10](https://bitbucket.org/kloostermannerflab/falcon-client/pull-requests/10) | [Issue #22](https://github.com/falcon-eyrie/falcon-client/issues/22) | Issue | feature/graph_generator | marine chaput | DECLINED | `issue_11_graph_` → `master` | 8 | 0 | Migrated as GitHub Issue<br>Original PR was declined |

---

## Milestones

No milestone data available.

---

## User Mapping

**Total Users Processed:** 10
  - Successfully Mapped: 5
  - Failed Mappings: 5

| Bitbucket User | GitHub User | Success | Timestamp | Reason |
|----------------|-------------|---------|-----------|--------|
| Davide Ciliberti | dcili | ✅ | 2025-11-07 14:12:51 | Mapped successfully |
| Fabian Kloosterman | fkloosterman | ✅ | 2025-11-07 14:12:51 | Mapped successfully |
| fkloosterman | fkloosterman | ✅ | 2025-11-07 14:12:51 | Mapped successfully |
| Fabian | fkloosterman | ✅ | 2025-11-07 14:12:51 | Mapped successfully |
| Hugo Bohy | N/A | ❌ | 2025-11-07 14:12:51 | No GitHub user found or invalid mapping |
| James Collier | N/A | ❌ | 2025-11-07 14:12:51 | No GitHub user found or invalid mapping |
| Luca La Fisca | N/A | ❌ | 2025-11-07 14:12:51 | No GitHub user found or invalid mapping |
| Unknown (deleted user) | N/A | ❌ | 2025-11-07 14:12:51 | No GitHub user found or invalid mapping |
| marine chaput | MarineChap | ✅ | 2025-11-07 14:12:51 | Mapped successfully |
| thpar | N/A | ❌ | 2025-11-07 14:12:51 | No GitHub user found or invalid mapping |

### Recommendations for Failed Mappings

For users that failed to map:
- Verify that the GitHub user exists and is spelled correctly in the mapping configuration.
- Check if the user has a GitHub account and update the mapping accordingly.
- For account IDs, ensure they are resolved to usernames via API lookup.
- Consider manual intervention: Create GitHub accounts or update mappings in the configuration file.

---

## Attachment Handling

No attachment data available.

---

## Link Rewriting

**Total Links and Mentions Processed:** 18
  - Successfully Rewritten: 17
  - Failed Rewrites: 1

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| #3 | #3 | short_issue_ref | mapped | Issue #1 Comment #4 |
| PR#3 | [#15](https://github.com/falcon-eyrie/falcon-client/issues/15) *(was BB PR `#3`)* | pr_ref | mapped | Issue #1 Comment #4 |
| #3 | #3 | short_issue_ref | mapped | Issue #3 Comment #3 |
| pull request #1 | [#13](https://github.com/falcon-eyrie/falcon-client/issues/13) *(was BB PR `#1`)* | pr_ref | mapped | Issue #3 Comment #3 |
| #4 | #4 | short_issue_ref | mapped | Issue #4 Comment #1 |
| pull request #2 | [#14](https://github.com/falcon-eyrie/falcon-client/issues/14) *(was BB PR `#2`)* | pr_ref | mapped | Issue #4 Comment #1 |
| #5 | #5 | short_issue_ref | mapped | Issue #5 Comment #1 |
| #6 | #6 | short_issue_ref | mapped | Issue #6 Comment #1 |
| pull request #4 | [#16](https://github.com/falcon-eyrie/falcon-client/issues/16) *(was BB PR `#4`)* | pr_ref | mapped | Issue #6 Comment #1 |
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #1 |
| PR#7 | [#19](https://github.com/falcon-eyrie/falcon-client/issues/19) *(was BB PR `#7`)* | pr_ref | mapped | Issue #7 Comment #1 |
| #8 | #8 | short_issue_ref | mapped | Issue #8 Comment #1 |
| pull request #5 | [#17](https://github.com/falcon-eyrie/falcon-client/issues/17) *(was BB PR `#5`)* | pr_ref | mapped | Issue #8 Comment #1 |
| #9 | #9 | short_issue_ref | mapped | Issue #9 Comment #1 |
| pull request #6 | [#18](https://github.com/falcon-eyrie/falcon-client/issues/18) *(was BB PR `#6`)* | pr_ref | mapped | Issue #9 Comment #1 |
| #5 | #5 | short_issue_ref | mapped | PR #9 |
| @{557058:1edf2bd9-6729-482f-a55f-b98a31c666b3} | **Lies Deceuninck** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #10 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #3 |

### Manual Update Instructions

For links that failed to rewrite:
- **Internal Links**: Search for the original Bitbucket issue/PR number in the GitHub repository and replace with the new GitHub link.
- **External Links**: Verify if the external resource still exists and update the URL if necessary.
- **User Mentions**: Ensure the user mapping is correct; update mentions to the corresponding GitHub usernames.
- Use search and replace tools in GitHub or scripts to bulk update failed rewrites.

---

## Migration Statistics

### Issues

- Total issues processed: 12
- Real issues: 12
- Placeholder issues: 0
- Open issues: 1
- Closed issues: 11
- Total comments: 17
- Total attachments: 0

### Pull Requests

- Total PRs processed: 10
- Migrated as GitHub PRs: 0
- Migrated as GitHub Issues: 10
  - Due to merged/closed state: 8
  - Due to missing branches: 1
- Total PR comments: 60

### Pull Request States

- DECLINED: 1
- MERGED: 8
- OPEN: 1

---

## Notes

- All issues maintain their original numbering from Bitbucket (with placeholders for gaps)
- Pull requests share the same numbering sequence as issues on GitHub
- Merged/closed PRs were migrated as issues to avoid re-merging code
- Original metadata (dates, authors, URLs) are preserved in issue/PR descriptions
- All comments include original author and timestamp information
**Migration completed:** 2025-11-07 14:12:51

---

*This report was automatically generated by the Bitbucket to GitHub migration script.*