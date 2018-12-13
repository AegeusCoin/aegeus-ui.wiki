## Release Process

1. Close the milestone
2. Replace version refs in: [jaxrs](https://github.com/AegeusCoin/aegeus-ui/blob/master/docker/build/docker-build-aegeus-jaxrs.md) and [webui](https://github.com/AegeusCoin/aegeus-ui/blob/master/docker/build/docker-build-aegeus-webui.md)
3. Verify the documentation CID is correct
4. Write the [change log](https://github.com/AegeusCoin/aegeus-ui/blob/master/docs/Changelog.md) & [release notes](https://github.com/AegeusCoin/aegeus-ui/blob/master/docs/ReleaseNotes.md)
5. Prepare the release `mvn release:prepare`
6. Cleanup the release `mvn release:clean` 
7. Checkout the release tag `git checkout 1.0.0.Beta1` 
8. Build the jaxrs + webui docker images
9. Push the tagged/latest jaxrs + webui images
10. Draft a [new release](https://github.com/AegeusCoin/aegeus-ui/releases) in GitHub
11. Add release notes to the GitHub release
12. Publish the GitHub release
13. Announce the release
14. Go and have a celebration