We sometimes have a demo running to make Devilry available to beta-testers. This wiki page is used to get the testers started with the demo.

## Test database
The test database is generated using our autodb script, which you can read more about [here](https://github.com/devilry/devilry-django/blob/master/src/devilry/devilry/apps/developertools/management/commands/dev_autodb.readme.md).

## Demo url
http://ec2-79-125-30-153.eu-west-1.compute.amazonaws.com:3000/

Login as:

    user: grandma
    password: test

All users in the demo have ``test`` as password. You can find more users using the superadmin panel.

## Superadmin panel url
The superadmin panel is not available via the normal UI. You can access it here:
http://ec2-79-125-30-153.eu-west-1.compute.amazonaws.com:3000/superadmin/

## What can I do with the demo?
Feel free to do whatever you want. We can easily reset the demo if things get really messed up.

## Email
Email sending do not work with the demo.

## The demo is sloooow
We are using an Amazon Web Services EC2 micro instance. They are cheap, but slow.