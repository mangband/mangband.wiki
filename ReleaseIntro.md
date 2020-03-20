When we're about to release a new version, it is assumed the codebase is 100% stable.

That means that it has already been extensively tested, and that the release is a straight-forward process of just building the binaries for various platforms and uploading them to github/website.

If you're encountering build errors or some other problems during release it might be a good idea to **STOP** and reflect on what is going on.

Doing a release **and** fixing bugs at the same time is never good.

**DO NOT** sneak in "last minute fixes", put them into unstable branch and let them chill there for about 5-7 years.

## The Cycle.

- [ ] Close the "Backports" ticket.
- [ ] Create new ticket, i.e. "Releasing version X.Y.Z".
- [ ] TEST builds on all platforms.
- [ ] Branch from `develop` to `version-X_Y_Z`.
- [ ] Bump version in the sources (ref the ticket).
- [ ] Undefine DEBUG.
- [ ] Generate the releases.
- [ ] TEST them! (Not just on your dev. machine, send them around).
- [ ] Commit hotfixes (still, into `version-X_Y_Z` branch).
- [ ] Merge `version-X_Y_Z` into master.
- [ ] Tag the release (`git tag -s v1.5.3 -m 'tag version 1.5.3'`).
- [ ] Finally, create the new release on github and mangband.org.
- [ ] Write news, drink wine.
- [ ] Open new "Backports" ticket for next version.
- [ ] Close "Release" ticket.

You can use the above list as a template/TODO list inside your "Release" ticket.

## Updating the flagship server.

`git checkout version-1_1_4` (move to next version).

## Test matrix.

- [ ] Win32. Local server builds and starts.
- [ ] Win32. Client builds and starts.
- [ ] Win32. Client connects to local server.
- [ ] Win32. Client connects to remote server.
- [ ] Win32. Installer builds and works.
- [ ] Win64... _do we now support Win64 or are we still using 32bit version?_
- [ ] Linux32. Local server builds and starts.
- [ ] Linux32. Client builds and starts.
- [ ] Linux32. Client connects to local server.
- [ ] Linux32. Client connects to remote server.
- [ ] Linux64. Local server builds and starts.
- [ ] Linux64. Client builds and starts.
- [ ] Linux64. Client connects to local server.
- [ ] Linux64. Client connects to remote server.
- [ ] OSX. Local server builds and starts.
- [ ] OSX. Client builds and starts.
- [ ] OSX. Client connects to local server.
- [ ] OSX. Client connects to remote server.

Adjust for supported platforms as needed.

## For breaking releases.

In some distant future, we're going to release 1.2.0 which is going to be entirely unstable.

Similar things might happen with other versions. Releases like that should follow a different strategy.

1. Start with an alpha version. Follow the cycle above, but...
2. Mark it as "pre-release" on github.
3. Do not upload to mangband.org.
4. Disable meta-server connectivity or run special testing meta (on test.server)
5. Run the game server on the test.server and hardcode clients to only connect to it.
6. Collect bug reports, fix them.
7. Repeat with "beta" version.
8. Repeat with "rc" version.
9. Remove meta-server and test.server hacks.
10. Do proper release.