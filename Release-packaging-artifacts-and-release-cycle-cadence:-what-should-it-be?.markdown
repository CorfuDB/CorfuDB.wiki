## What are the package/artifacts and release cycle today?

Artifacts:

* Generated automatically by Travis-CI in response to a
  successfully-built-and-tested new commit to the 'master'
  branch.
* Debian i386 and amd64 OS/distro installer packaging
  (architecture neutral, right?)
* Version numbering: snapshot number + Travis-CI build number.
    * Current snapshot number: `0.1`
    * Current build number: `1078`
    * Example package name: `corfu-server_0.1+1078_all.deb`
* Artifacts are stored inside of the CorfuDB Git repo itself.
    * We know that this is not sustainable: the current Git source
      repo is now bloated to 1.8 GBytes.  If a first-time contributer
      or even a dabbler/experimenter wants to clone the source code,
      that person needs to burn a lot of network bandwidth to do so.
    * We need to find a new home for storing these build artifacts.
    * ... and then purge the `debian` and `mvn-repo` branches from the
      Git repo?

Release cycle and cadence: None.  Or, rather, on most commits to the
'master' branch.

## Related discussion that is not present here

1. Code review process

## What should we do?

100% strawman proposal & conversaton starter, not reviewed by anyone
yet.

1. Figure out where we're going to store the artifacts of whatever
build process we come up with.  The kludge of storing them in the
source repo is not sustainable.

1. Continue with the Travis-CI builds for "good" commits to 'master'?

1. Start a monthly release cadence.  With each release, we'll bump up
the release number beyond the current `0.1`.  I suggest incrementing
by 0.1 for each one ... until we're satisfied that some `1.0.0`-worthy
set of features & bugs is appropriate.
    * We've been mostly good about avoiding bugs in the 'master'
    branch.  But that track record probably won't continue forever.
    We will probably want to move to a release branch maintenance
    policy sometime, for example, [GitFlow][GitFlow] (2010) and the
    counter-argument [GitFlow Considered Harmful][GitFlowHarmful] and
    [GitFlow Considered Harmful followup][GitFlowHarmful2]
    (2015).
    * Different strategies make sense for young projects vs. old projects,
    long-term product support requirements, etc. etc.

1. Choose OS/distribution platforms to support.
    * Stay only with Debian?
    * Expand to any other major Linux flavors?
    * OS X?
    * What about "A README + the docs, a JAR file, and the `bin`
      subdirectory shell scripts? 
    * In an ideal world, all tests are always performed for all platforms........

1. Choose the testing process prior to a release
    * What tests?
        * Unit/Functional
        * Integration/system
        * Performance regression
        * ...
    * What (virtual/real) hardware platform(s)?
    * Choose who will be the release test executor/interpreter/thumbs-up person.

1. Do it.

1. Salt and pepper to taste as we gain experience with the process.

[GitFlow]: http://nvie.com/posts/a-successful-git-branching-model/
[GitFlowHarmful]: http://endoflineblog.com/gitflow-considered-harmful
[GitFlowHarmful2]: http://endoflineblog.com/follow-up-to-gitflow-considered-harmful
