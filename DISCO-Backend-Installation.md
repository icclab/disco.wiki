As stated above, DISCO Backend requires the hurtle_cc_sdk to be installed before it can run. Please refer to the respective [Github pages](https://github.com/icclab/hurtle_cc_sdk). 

DISCO Backend's installation has been made as easy as possible: cloning from Github, installing it with the setuptools package of Python and done. Still, a few points have to be taken into account for this procedure.

The packages git, pip, python-dev and a few others are probably installed already from the step before. (the hurtle_cc_sdk installation) What DISCO Backend requires additionally is a python package for xml:

`sudo apt-get install -y python-lxml`

As soon as every needed library is installed, DISCO can be cloned and installed:

```
git clone https://github.com/icclab/disco.git
cd disco
sudo python setup.py install
```

At this point, the DISCO Backend is installed and the [configuration](DISCO-Backend-Configuration) can start.