We aim to release a new version of Climate Connect weekly. 

Currently, we use a two branching method (develop and master).

We have a weekly reminder to merge develop into master, which should automatically deploy changes to prod.

## Release steps
1. Review changes from develop into master
1. Push a tag commit, updating relevant version files (e.g. `package.json`) and git tag the new release
1. Merge to master