# Referencing Issues from Commit Messages

On GitHub, this can be done by just mentioning the issue in the commit message. I.e. "#1", no need to preface it with "addresses", "references", "see" or any other of the trac words; doing so is still a good practice, though.

Closing tickets is performed similarly to trac, just say "fixes #1" (or "closes" or "fix" or "close", for a full list, see [1]) in your commit.

[1]: https://help.github.com/articles/closing-issues-via-commit-messages/

All commits **MUST** reference a ticket. We can't enforce this (even with git-hooks), and with forks, it becomes even trickier to do so. Still, this approach has many book-keeping benefits, and we would really really really appreciate it, if you would follow this rule.

Even if you're applying a one-liner directly to `develop` (see below), you'd ideally first create a ticket, explaining it, and only then commit, closing it from the commit message.

# Branch layout

`develop` is for latest hodgepodge mess of everything (similary to `trunk` we had in svn).

`master` represents the latest released version. It should only be touched during release cycle.

`version-1_1_X` is for latest stable version. As soon as we tag/release this version, no further commits are allowed on this branch, and we fork a new one, changing it's version accordingly. Version bumping (in the sources) should happen closer to the release, not early on.

# Branching and Merging

For smallish fixes, changes could be applied to `develop` branch directly.

For larger fixes and enhancements, please create a separate branch.

If you're branching from `develop`, `develop-bug3454` or `develop-theme` are acceptable names.

Ideally, someone else would merge it, to give it a code review.

# Working with Pull Requests

Even though commits from within the Pull Requests likely won't have relevant ticket numbers, **your** merging commits absolutely should. Also, "commit squashing" is good if the branch contains WIP commits.