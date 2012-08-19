We sometimes have a demo running to make Devilry available to beta-testers. This wiki page is used to get the testers started with the demo.

## Test database
The test database is generated using our autodb script, which you can read more about [here](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md).

## Demo url
http://ec2-79-125-30-153.eu-west-1.compute.amazonaws.com:3000/

- For a superuser, login as ``grandma``.
- For a user that is student, examiner and admin, login as ``thor``.
- For an examiner, login as ``donald`` or ``scrooge``.
- For bad student, login as ``johnsmith``.
- For a medium student, login as ``dewey``.
- For a good student, login as ``odin``.
- For a node admin, login as ``duckburghadmin`` or ``ifiadmin``.

All users in the demo have ``test`` as password. You can find more users using the superadmin panel.


## What can I do with the demo?
Feel free to do whatever you want. We can easily reset the demo if things get really messed up.

## Email
Email sending do not work with the demo.

## The demo is sloooow
We use an Amazon Web Services EC2 micro instance. It is cheap, but slow.