How to add someone as a Global Admin, so they can impersonate users 

1. Go to this document - https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/ansible/vars/functions-config.yml
2. Make sure you're on the master branch
3. Create a PR
4. In that PR, add users's CSS ID to the prod section and function name  `Global Admin`
5. Request a review on the PR
6. Go to #appeals-jenkins-jobs to see when functions have been set