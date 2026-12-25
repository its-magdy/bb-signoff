# Planned Features

## Hard merge block for Premium workspaces (`--enforce`)

**Status:** implemented as `bb-signoff install --enforce` and `bb-signoff uninstall --enforce`.

Currently, `bb-signoff install` sets a `require_passing_builds_to_merge` branch restriction. On Free and Standard Bitbucket plans, this is advisory — Bitbucket warns before merging but the merge button stays clickable.

Bitbucket Premium workspaces support an additional restriction kind: `enforce_merge_checks`, which fully blocks the merge button until all checks pass.

### Proposed change

Add an `--enforce` flag to `bb-signoff install` that sets both restrictions:

```bash
bb-signoff install --enforce
```

This would:
1. Set `require_passing_builds_to_merge` (existing behavior)
2. Also set `enforce_merge_checks` on the same branch pattern

Making the signoff a hard block for teams on Premium who want strict enforcement.

### References

- [Bitbucket branch restrictions API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-branch-restrictions/#api-repositories-workspace-repo-slug-branch-restrictions-post)
- [Suggest or require checks before a merge](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/)
