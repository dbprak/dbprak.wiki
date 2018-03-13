[DB Project](Home) / [External Access](External_Access)
# External Access

**WARNING**: We are only responsible for the [Terminal Rooms](Terminal_Rooms) and the provided [VM image](VM). Please understand that we may not be able to help you in case of specific problems on your own machine. Also remember that your solutions will be executed and evaluated on Lara, so make sure everything works on Lara as well. Also, make sure you have openssh/PuTTY installed.

<a name="TOC"></a>
## Table of Contents

- [Operating System](#os)
- [SSH Port Forwarding](#ssh)
- [Interface to DB2](#db2)

<a name="os"></a>
## Operating System [⤴](#TOC)

Since Lara is a Linux system, we obviously recommend you to use it on your own environment as well. Nevertheless, it should be no problem to perform the following steps on Windows or Mac, but keep in mind the above warning, which should be even more emphasized if you are using a non-Linux environment.

<a name="ssh"></a>
## SSH Port Forwarding [⤴](#TOC)

The only ports on Lara that are open for connections from outside our internal network are the SSH port 22 and the HTTP ports 80 and 8080. However, applications may connect to internally-open ports transparently by using port forwarding. In our case, we need to connect to the DB2 port via JDBC. Therefore, you should start a new SSH session with the following command:

```
ssh -L 55010:localhost:55010 user@lara.informatik.uni-kl.de
```

Now you may configure your DB2 interfaces and your JDBC/SQLJ programs to connect to localhost on port 55010, just like you would do on Lara. Note that it only works when the SSH session above is connected.

On Windows, you may use the [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) client. Just look for the port forwarding options.

**WARNING**: We also allow X forwarding, but please use it with care to keep a low memory footprint. If graphical applications are consuming too much memory, we may kill them without any further notice (Yes, we are talking about Firefox and Eclipse).

<a name="db2"></a>
## Interface to DB2 [⤴](#TOC)

On Lara, we provide the DB2 Control Center (``db2cc``) to manage your database graphically and execute/analyze queries. It may not look much user friendly, but it works flawlessly and it is lightweight enough to allow several concurrent users on Lara.

You can also access all the DB2 functionality via command line. Queries can either be read from a file or typed interactively, and it suffices for all the purposes of this practical course—the graphical interfaces are not needed at all.

For a more intuitive (and visually appealing) experience, try [DBeaver](https://dbeaver.jkiss.org/) which is also pre-installed on the [VM](VM).