###Follow these steps to create and distribute a new release of pyovr.

1. [ ] Download latest Oculus SDK (https://developer3.oculus.com/downloads/) to folder (eg. E:\Program Files (x86))
1. [ ] Start Oculus client (if it fails, then check that Oculus VR Runtime Service is running in the services tab of your program manager)
1. [ ] If not using Eclipse, make sure your PYTHONPATH points to the top folder of your current pyovr git local copy.
1. [ ] Synchronize local pyovr repository.
  1. [ ] Go to local git working folder (E:\ckbruns\Documents\git\pyovr)
  1. [ ] Far-click inside folder -> Git Commit
  1. [ ] Far-click inside folder -> TortoiseGit -> Pull (origin/master)
1. [ ] Create a new git branch
  1. [ ] Far-click inside pyovr folder -> TortoiseGit -> Switch/Checkout -> Check "Create New Branch" -> change branch to something like "ovr1.8" (1.8 is the SDK version)   
1. [ ] Increment version number in ovr/version.py
  * Open Eclipse 
  * First two numbers are the Oculus Rift SDK product and major versions, e.g. "0.7"
  * The third number has 4 digits, and consists of two digits for the OVR minor/patch version, and two digits for the pyovr release version. e.g. "0.7.0002" for the second release of pyovr for libOVR version 0.7.0.0
  1. [ ] Also update version number and SDK location at top of translate_header.pl
  1. [ ] And update version numbers in README.md (3 locations)
1. [ ] Commit changes locally (Git Commit)
1. [ ] Pull latest version from github (origin/master)
1. [ ] Resolve any conflicts
1. [ ] If the Oculus SDK has changed, open Eclipse
  1. [ ] Rerun translate_header.pl 
  1. [ ] Far-click ovr in left window -> Refresh
  1. [ ] Rename new translated.py file to \_ovr\<Whatever>.py, 
  1. [ ] Update \__init__.py
1. [ ] Run the following tests:
  1. [ ] `python examples/glut/rift_demo_glut.py` Do you see a nice VR triangle in the Rift?
  1. [ ] `python examples/pygame/RiftDemo.py` Do you see a nice VR cube in the Rift?
  1. [ ] Run unit tests: tests/runtests.py
1. [ ] Commit any new changes locally (Git Commit)
1. [ ] Remove any temporary `.py` files from folder ovr, such as `translated.py` (might not be necessary if you just renamed translated.py)
1. [ ] Switch branch back to master
  1. [ ] TortoiseGit -> Switch/Checkout -> switch to Branch master
  1. [ ] TortoiseGit -> Merge -> From Branch, eg. "ovr1.8", that you were just working on
1. [ ] Set a git tag with the latest version number, e.g. "0.7.0002"
  1. [ ] TortoiseGit -> Show log
  1. [ ] Far-click top log message (should have tags master & that branch you were working on) -> Create Tag -> Tag eg. "0.7.0002"
1. [ ] Push latest changes to github, INCLUDING TAGS
  1. [ ] TortoiseGit -> Push (master/master)
  1. [ ] Check box for Include Tags
1. [ ] Create a release at github
  1. [ ] Create a draft release at github, using that new tag
  1. [ ] Write release notes in the space provided
  1. [ ] Create Windows installer (on your local computer)
    1. [ ] cygwin -> browse to pyovr folder (cd /cygdrive/e/.../git/pyovr)
    1. [ ] `python setup.py bdist_msi`
    1. [ ] Drag resulting dist/ovr-blah.win32.msi installer onto github release page
  1. [ ] Publish that github release
1. [ ] Publish release to PyPi
  1. [ ] `python setup.py sdist`
  1. [ ] `python setup.py register -r pypitest`
  1. [ ] `python setup.py sdist bdist_wininst upload -r pypitest`
    1. [ ] Check on https://testpypi.python.org/pypi
  1. [ ] `python setup.py register -r pypi`
  1. [ ] `python setup.py sdist bdist_wininst upload -r pypi`
    1. [ ] Check on https://pypi.python.org/pypi

Why two different binary windows installers? `bdist_msi` has a better uninstall experience, so I use it for the github distribution. But neither PyPi nor the upload command support `bdist_msi`, so I use `bdist_wininst` for the PyPi distributed version.