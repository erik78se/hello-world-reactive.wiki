Welcome to the layer-hello-world wiki!

This tutorial covers basics of developing a juju charm with a "base layer".

A "base layer" (as I interpret it) is a charm that holds some common functionality, perhaps package installations you normally use or deploys code common to all your applications in charms you develop.

The layer we will develop here will do very little.

Make sure to complete the "hello-world" tutorial before starting this one.

# Setup a fresh workspace

* Create the needed directories 
  mkdir -p ~/git/juju/{layers,charms,interfaces}

* Clone the hello-world charm into your 'charms' directory. We are going to continue on this charm.
  cd ~/git/juju/charms
  git clone git@github.com:erik78se/hello-world.git
  