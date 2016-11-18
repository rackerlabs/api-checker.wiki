1. Verify that master is stable (mvn clean install)
2. Update the RELEASE.md with the intended release number and enhancements/bugs fixed in this release.  Commit, submit a pull request, merge to master.
3. Perform a maven release via Jenkins
   * (https://jenkins.openrepose.org/job/api-checker/)
4. Open a PR for the `jenkins-working-branch` branch, merge it to `master`, & delete the branch.
   * (https://github.com/rackerlabs/api-checker/compare/jenkins-working-branch)
5. Create a new milestone for next version
   * (https://github.com/rackerlabs/api-checker/milestones)
6. Move incomplete issues to new milestone
7. Close the current milestone