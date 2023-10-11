Here is a list of possible issues or unpleasant situations and how to solve them.

1. I am in the docker container and I need to install a package, however, the ``agx`` password is not recognised.
   > That's right, the password for the user within the container is **ros**.

2. If you try to launch Rviz or rqt **on your robot** and you get a Qt error, you need to set the display correctly.
   > In the same terminal, ``export DISPLAY:=1`` and then re-run the command generating the error again. It should be fixed now.
