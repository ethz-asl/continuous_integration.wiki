##General requirements for any Job!
* Turn on the **SSH-Agent** if you don't bind (e.g. via Label) it to the master node.
See [ssh-agent](#ssh-agent).

## Optional requirements
* If the job needs a **roscore** running it must have a `--roscore` or `-r` argument for `run_build.sh`.
See [roscore](#roscore).
Instead of starting a roscore, the **rostest** package can be used.
See [rostest documentation](http://docs.ros.org/kinetic/api/catkin/html/howto/format2/rostest_configuration.html).

* If the job requires additional **system dependencies** or **setup steps**, a prepare script can be used.
For this, the `--prepare-system-script` or `-x` argument for `run_build.sh` needs to be set.
See [prepare-script](#prepare-script).
The script can run `sudo apt-get install`, other commands requiring sudo permissions are not possible.

## Binding a job to labels
Jenkins builds a job only on a slave with a matching label.
By binding a job to a certain label, a job can be restricted to certain slaves or operating systems.
See [label](#label).

The following labels are supported:
* ubuntu-trusty
* ubuntu-xenial
* osx

---

### SSH-Agent
[[img/ssh-agent-setup.jpg]]

### ROSCORE
[[img/roscore.jpg]]

### Prepare Script
[[img/prepare-script.png]]
Example scripts:
* [continuous_integration](https://github.com/ethz-asl/continuous_integration/blob/master/prepare-build.sh)
* [mav_install](https://github.com/ethz-asl/mav_tools/blob/master/mav_install/prepare-jenkins-slave.sh)
* [multiagent_mapping](https://github.com/ethz-asl/multiagent_mapping/blob/master/tools/ci/prepare-jenkins-slave.sh)

### Label
[[img/jenkins-label.jpg]]
