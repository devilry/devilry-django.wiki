We sometimes have a demo running to make Devilry available to beta-testers. This wiki page is used to get the testers started with the demo.

## Users
The password of all users in the demo is ``test``. We recommend that you try the demo with these users:

- ``thor`` (student, examiner and subjectadmin) - Since the current beta is focused on the subject admin UI, this is probably the user you want to be using.
- ``dewey`` (student)
- ``donald`` (examiner)
- ``grandma`` (superuser)

Read the [demo database readme](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md) for more info about the available users in the demo. You can browse users using the superuser panel (as ``grandma``).

## Demo url
http://ec2-79-125-30-153.eu-west-1.compute.amazonaws.com:3000/

## I suddenly get permission denied on everything
This most likely means that a database reset has been performed while you where logged in. Just refresh the page, and you should be asked to log in again (everything you have changed will be lost).

## Current version
The demo is currently running the development version of version 1.2, which is now in beta. Some features are still missing, and a few thing do not work. Track our progress towards 1.2 and 1.2.1 here: https://github.com/devilry/devilry-django/issues/milestones.

## Demo database
The demo database is generated using our autodb script, which you can read more about [here](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md).

## What can I do with the demo?
Feel free to do whatever you want. We can easily reset the demo if things get really messed up.

## Email
Email sending do not work with the demo.

## The demo is sloooow
We use an Amazon Web Services EC2 micro instance. It is cheap, but slow.