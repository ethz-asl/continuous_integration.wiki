## General requirements for any Job!
* Turn on the **SSH-Agent** if you don't bind (e.g. via [labels](#binding-a-job-to-labels)) it to the master node.
(see [ssh-agent](#ssh-agent))

## Optional requirements
* If the job needs a **roscore** running there are two options:
 * `--roscore` or `-r` argument for `run_build.sh` (see [roscore](#roscore))
 * use the **rostest** package (see [rostest documentation](http://docs.ros.org/kinetic/api/catkin/html/howto/format2/rostest_configuration.html))

* If the job requires additional **system dependencies** or **setup steps**, a prepare script can be used.
For this, the `--prepare-system-script` or `-x` argument for `run_build.sh` needs to be set.
See [prepare-script](#prepare-script).
The script can run `sudo apt-get install`, other commands requiring sudo permissions are not possible.

## Binding a job to labels or nodes
If a Job is bound to a label or a node then Jenkins builds the job only on the specified node or a node (master or slave) with a matching label (see [label](#label)).
By binding a job to a certain label, a job can be restricted to certain operating systems / build environment.

The following labels are supported:
* ubuntu-trusty (with ROS indigo)
* ubuntu-xenial (with ROS kinetic)
* ubuntu : (the "current" Ubuntu. Still Trusty)
* osx (with ROS indigo)

---

### SSH-Agent
[[img/ssh-agent-setup.jpg]]

### ROSCORE
[[img/roscore.jpg]]

### Prepare Script
Assuming the script is in `tools/ci/prepare-jenkins-slave.sh` and the repository gets extracted into `src/` (Local subdirectory for repo) then this makes Jenkins run it **after** cloning the repository and its dependencies and **before** build.
[[img/prepare-script.png]]
`$WORKSPACE/` **is optional here and not recommended** because it is implicitly relative to `$WORKSPACE` through the working directory. Furthermore, mind the possibility of white spaces in the `$WORKSPACE` variable (e.g. through label expressions). The example above would fail then because of missing quotes `"..."`.  (TODO get a better example)
#### Example prepare-scripts:
* [continuous_integration](https://github.com/ethz-asl/continuous_integration/blob/master/prepare-build.sh)
* [mav_install](https://github.com/ethz-asl/mav_tools/blob/master/mav_install/prepare-jenkins-slave.sh)
* [multiagent_mapping](https://github.com/ethz-asl/multiagent_mapping/blob/master/tools/ci/prepare-jenkins-slave.sh)

### Label
This binds the job to the label `ubuntu-test`:
[[img/jenkins-label.jpg]]
