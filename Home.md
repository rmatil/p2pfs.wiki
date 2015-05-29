Installation
===========

## Requirements
This project requires FUSE to be installed on the running machine. See [Install FUSE](https://bitbucket.org/raccc/comsys_challenge_task/wiki/install-fuse-jna) for how to do this.

## Current project build
The current `jar` file of this project is located in `target/group3-0.0.1-SNAPSHOT-jar-with-dependencies.jar`

## Deployment
Use [`setup.sh`](https://bitbucket.org/raccc/comsys_challenge_task/src/baa3c44d7fc466e239987df02fcdad177f0ab9e1/setup.sh?at=master) file to deploy this project to a list of IP addresses using `ssh`, `scp` and a RSA private key for all devices.

# Architecture

* [Bootstrap Server](https://bitbucket.org/rmatil/comsys_bootstrap_server/overview)
* [Architectural Overview](https://bitbucket.org/raccc/comsys_challenge_task/wiki/architectural-overview)
* [Persistence Layer](https://bitbucket.org/raccc/comsys_challenge_task/wiki/persistence)
* [Version Archiver and Conflict Resolution Strategy](https://bitbucket.org/raccc/comsys_challenge_task/wiki/version-archiver)
* [Lazy Loading of Files](https://bitbucket.org/raccc/comsys_challenge_task/wiki/lazy-loading)
* [Filename conventions](https://bitbucket.org/raccc/comsys_challenge_task/wiki/filename-conventions)

# Setup project for developing

In order to install P2PFS on devices with ARM architecture, JNA in version `> 4.1.0` is required. 
As FuseJna with JNA in version 3.5.2 is the only public hosted version (in maven central repository),
you have to build FuseJna from source. However, we did that already, and the corresponding 
`jar` file is included in `lib/fuse-jna-1.0.3-uber.jar`. 


* Clone Project: `git clone git@bitbucket.org:raccc/comsys_challenge_task.git`
* In Eclipse make sure, you have the `m2e` plugin installed.
* Import the repo as Maven Project
* You may have to install FuseJna in version `1.0.3` to your local repo by executing the following:
  `mvn install:install-file -Dfile=path/to/fuse-jna-1.0.3-uber.jar -DgroupId=net.fusejna -DartifactId=fuse-jna -Dversion=1.0.3 -Dpackaging=jar`
  FuseJna in version `1.0.3` is located in the projects path `lib/fuse-jna-1.0.3-uber.jar`.

Once you have set up the project, you may want to consider the following links:

* [How to create an Uber JAR with all project dependencies](https://bitbucket.org/raccc/comsys_challenge_task/wiki/Create%20an%20Uber%20JAR%20with%20all%20project%20dependencies)
