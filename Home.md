# Just some notes while hashing out gameplan:

## Gameplan

### Thoughts:
- dev/devel
- branch vs release tag
- docker image name/tag scheme
- Include opengl in all docker images, reasonable cuda too...with "requires"???

### GOALs:
- Easy use when installing/updating on workstations (rosinstall??? submodules okay???)
- Minimal patch chain from upstream rethink (left off at Kinetic specifics)
- Avoid branch overload, get appropriate rosinstall reference (direct links) also via file name?

### Techniques:
- kinetic vs noetic (and melodic, indigo too)
- Dev & in-person testing on kinetic & noetic...CI tests on indigo & melodic (only ucb-{kinetic,noetic}-dev) used.
- Separate branch for: develop in specific ROS distro (merged back into main UCB branch in a back-compatible way)
- Branch representing unpatched upstream??? Or just a release tag instead?
- Trigger Docker images based on branch, tag, other? Multiple images from one source? Always specify ROS distro in image tag?  API version???
- Easy choice of branch...given a specific "target" platform???
- What specifies & publishes baseline ROS setup???  Can use same in CI/tests as in Docker image sequence?
- Matching branch & release tags within submodules...elsewhere use commit tags.
- Commit hash as "version" in .rosinstall files related to specific "releases" but branch as version in normal branch code.
- Typechecking info in top-level workspace repo as stubs?  Can stay in sync with submodules okay???
- Cherry pick useful when merging???

### Pool of potential names influencing branch, release, docker image/tag scheme:
- ucb-rethink-indigo
- ucb-rethink-kinetic
- ucb-rethink-melodic
- ucb
- ucb-dev
- ucb-dev-kinetic
- ucb-dev-noetic
- ucb-kinetic
- ucb-kinetic-dev
- ucb-noetic
- ucb-noetic-dev
