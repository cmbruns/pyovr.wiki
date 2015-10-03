1. [ ] Increment version number in setup.py
  * First two numbers are the Oculus Rift SDK major and minor versions, e.g. "0.7"
  * The third number has 4 digits, and consists of two digits for the OVR patch version, and two digits for the povr release version. e.g. "0.7.0002" for the second release of povr for libOVR version 0.7.0.
1. [ ] Commit changes locally
1. [ ] Pull latest version of branch from github
1. [ ] Resolve any conflicts
1. [ ] Make sure your PYTHONPATH points to the latest version of pyovr
1. [ ] Run the following tests:
  1. [ ] `python examples/glut/rift_glut_triangle2.py` Do you see a nice VR triangle in the Rift?
  1. [ ] `python examples/pygame/RiftDemo.py` Do you see a nice VR cube in the Rift?
  1. [ ] `cd tests` `nosetests` Do all the tests pass?
1. [ ] Commit any new changes
1. [ ] Set a git tag with the latest version number, e.g. "0.7.0002"
1. [ ] Push latest changes to github, INCLUDING TAGS
1. [ ] Create windows installer
  [ ] python setup.py 