# Setup of Linux server #

Our Linux server (currenly lara) has to run the following services:

* DB2 instances for the students and for PRISE
* JBoss server for PRISE and for student sandboxes in WS Larazon
* SSH server
* Denyhosts service to protect against attacks
* Remote desktop access for the terminal rooms
* HTTP server and Wiki
* SVN server (deprecated since WS 13/14)

# Accounts #

At the beginning of the semester, we have to greate the groups ``dbgrpXX``, where XX is the two-digit group number (01, 02, ...). Before 2014, we had one DB2 instance for each group, but since then there is only one instance for all students, so these groups may not be necessary anymore (see future setup below).

Each student has an account following the 8-characters naming rule (see [Admin scripts](Scripts)), having  its ``dbgrpXX`` as primary group. The scripts allow all acounts to be created from a CSV file.

To create accounts, please see the instructions on [Admin scripts](Scripts).

## Permission ##

The script should create accounts using `UMASK=027`, meaning that home folders will have `rwxr-x---` as permission. This is very important because otherwise students can look into each other's home folders and potentiall steal solutions.

Make sure all permissions are correct with:

```
sudo ls -l /home
```

# SSH server #

The most fundamental service in Lara is, of course, the SSH daemon. As far as we know, no additional setup is required and the standard configuration works just fine.

(TODO) The SSH daemon should follow strict security policies. Denyhosts is one step in that direction, but additional measures may be required. We have been nothing but lucky to have never had any security problems.

# Denyhosts #

Lara runs a **denyhosts** daemon, which is a defense against brute force attacks via SSH. The daemon simply blocks IPs which attempt unsuccessfully to login three times in a row. This is very important given that Lara is accessible from the whole Internet (not just the internal Uni network).

One problem that occurs often is that students are blocked for forgetting their username or password. When that happens, they should contact us by email. Their IP addresses can be unblocked using the `unblock` script in the dbprak-admin repository. To check which IPs were blocked recently, take a look at the file `/var/log/auth.log`.

# HTTP Server and Wiki #

Lara runs an Apache server where the project Wiki is hosted. We know very little about this setup, because it has been in place since 2007 or so, and nobody had to maintain it so far.

(TODO) It is highly recommended to move that Wiki into a BitBucket repository or something like that, using manual copy and paste of the contents. This would be great, because we eliminate the maintenance overhead and delegate that to an external service.

# Remote desktop #

Lara runs both xrdp and rdesktop daemons to support remote access with a graphical interface. However, since this would consume way too much memory (imagine 10 users running Firefox concurrently), we don't even tell the students that this is possible.

In the future, we could simply eliminate these daemons. See the discussion below.

## Planned future setup ##

(discussion by Caetano)

In the future, it would be better to separate our current lara setup into two servers: one for student access and one for PRISE and DB2.

In the earlier days (say, until 2008), the students would usually come to the terminal room to work on the project. I suspect that in the very early days, it was actually the only way to work on Lara since there was no remote access. Now that we have 15-20 students every semester, it is unfeasible, not only because of space, but also because of the server's resources. The advent of PRISE also substantially increased the demand on lara.

My suggestion is that we use a separate server to install DB2 and run PRISE on. This server would be accessible only from our internal network (except for the PRISE HTTP port). All the functionality related to remote access, terminal room (xrdp), and student accounts should then be kept on a separate server. The easiest option right now is that the latter remains on lara, so that as few changes as possible are required.

At some point, I actually think the terminal rooms can be used for something else. I am pretty sure nobody actually used it in the last two semesters. We may still offer the possibility of a physical space where they can work with their own laptop. For the very rare case that a student does not have an own computer (or cannot use his own for some reason), we can offer a simple desktop with the basic "client" environment installed.
