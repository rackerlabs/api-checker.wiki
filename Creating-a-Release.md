1. Verify that master is stable (mvn clean install)
2. Update the RELEASE.md with the intended release number and enhancements/bugs fixed in this release.  Commit, submit a pull request, merge to master.
3. Perform a maven release via Jenkins (https://jenkins.inova.dfw1.ci.rackspace.net/job/api-checker/)
4. Create a new milestone for next version
5. Move incomplete issues to new milestone
6. Close the current milestone