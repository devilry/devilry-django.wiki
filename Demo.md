We sometimes have a demo running to make Devilry available to beta-testers. This wiki page is used to get the testers started with the demo.

## Users
The password of all users in the demo is ``test``. We recommend that you try the demo with these users:

- ``thor`` (student, examiner and subjectadmin) - Since the current beta is focused on the subject admin UI, this is probably the user you want to be using.
- ``dewey`` (student) - Use this instead of thor if you really want to test the student UI.
- ``donald`` (examiner)
- ``grandma`` (superuser)

Read the [demo database readme](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md) for more info about the available users in the demo. You can browse users using the superuser panel (as ``grandma``).

## Demo url
http://ec2-54-246-34-133.eu-west-1.compute.amazonaws.com:3000/

## I suddenly get permission denied on everything
This most likely means that a database reset has been performed while you where logged in. Just refresh the page, and you should be asked to log in again (everything you have changed will be lost).

## Current version and remaining issues/features
The demo is currently running the development version of version 1.2, which is now in beta. Some features are still missing, and a few thing do not work. Track our progress towards 1.2 and 1.2.1 here: https://github.com/devilry/devilry-django/issues/milestones.

## Demo database
The demo database is generated using our autodb script, which you can read more about [here](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md).

## What can I do with the demo?
Feel free to do whatever you want. We can easily reset the demo if things get really messed up.

## Email
Email sending do not work with the demo.

## Strange semester/period names!
The demodatabase creates everything relative to the time when it is executed. This makes it hard to make pretty semester names like _Spring 2012_. Instead we create _Spring Cur_ (currently active) and _Spring Old_ (about a year old).

## The Norwegian translation does not work
We will translate the UI as soon as we have tested it more. Translating text that is likely to change creates a lot of extra work. The release candidate(s) and the final release will be available in Norwegian Bokmaal and English.

## Downloading files from the demo does not work!
We do not upload files along with the demo database, so generated deliveries will not have files on disk. Files that you upload in a delivery should work.

## I want to try the OLD administrator interface
The old administrator interface is still available. Just log in as an administrator, like ``thor``, and go to 
http://ec2-79-125-30-153.eu-west-1.compute.amazonaws.com:3000/administrator/

Note that the old administrator interface will most likely be available in version 1.2 in case we have forgotten some use-case that the old interface supported. However, we will remove it soon, so let us know if you miss anything in the new user-interface (except the stuff already listed in the [1.2 milestone list](https://github.com/devilry/devilry-django/issues/milestones)).

## The demo is sloooow
We use an Amazon Web Services EC2 micro instance. It is cheap, but slow.