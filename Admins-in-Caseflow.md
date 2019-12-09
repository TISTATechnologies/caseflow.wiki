A write up of all the ways we use the term Admin in Caseflow

## System Admin

### Functionality

System Admins have full access to the application.

### Technical Implementation

Access to System Admin is controlled via Ansible. The user list is maintained as CSSIDs in the [Appeals Deployment repo](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/vars/functions-config.yml)

That config feeds into Caseflow through the [Functions class](https://github.com/department-of-veterans-affairs/caseflow-commons/blob/master/app/services/functions.rb) in Caseflow Commons.

The config feeds into Caseflow where calls to `user.admin?` give users full access to the app.

## Global Admin

### Functionality

Global Admin grants the specified users the ability to act as another user, called **User Impersonation** by the front end & Caseflow users.

Currently User Impersonation power is generally granted to Caseflow engineers, PMs, and support.

There is no way to tell in the system if an action was taken by the user directly, or by the user as impersonated by one of the Global Admins.

Global Admin is specified per application+environment (Cert prod, Cert preprod, Cert UAT, efolder prod, etc), but only prod environments have any at the moment.

### Adding a Global Admin

1. go to the [Configuration document](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/vars/functions-config.yml)
2. make sure you're on the master branch and create a PR
3. add the user's CSS ID to the `Certification > Prod > Global Admin` grant list.
4. Request a review of the PR in the DSVA slack.

### Technical Implementation

Access to Global Admin is controlled via Ansible. The user list is maintained as CSSIDs in the [Appeals Deployment repo](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/vars/functions-config.yml#L144)

That config feeds into Caseflow through the [Functions class](https://github.com/department-of-veterans-affairs/caseflow-commons/blob/master/app/services/functions.rb) in Caseflow Commons.

The config feeds into the Caseflow User Controller. Global Admins are able to access the `log_in_as_user` functionality, allowing them to update their session to be that user. The fact that they are global admin is stored into Session, and recovered upon logging out of the impersonated user.

## Organization Admin

TODO