How to use X11 via ssh and sudo:

				xauth list |grep \:$(echo $DISPLAY|cut -d ":" -f2|cut -d "." -f1) > /tmp/xauth
				chmod 666 /tmp/xauth
				sudo su – [new user]
				cat /tmp/xauth |xargs -l xauth add  