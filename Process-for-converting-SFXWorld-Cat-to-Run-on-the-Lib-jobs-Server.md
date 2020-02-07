## Practices
1. create PRs against the master branch
1. use environment variables instead of yaml in the ruby_ap_config
   * all files get loaded in for the deploy user when they login
1. Use rubocop to to keep the ruby code looking similar
1. Use byebug for helping to debug issues with the code

## Infrastructure
1. Two servers lib-jobs-staging1 & lib-jobs-prod1
1. two playbooks one for each server (Generally each server set staging & prod)
1. Playbook points to role(s), and variable files (`princeton_ansible/group_vars/lib-jobs`)
   * pulibrary.lib-jobs - Setup the infrastructure for the server
     * includes dependent roles [see here](https://github.com/pulibrary/princeton_ansible/blob/master/roles/pulibrary.lib-jobs/meta/main.yml#L15)
         * ruby
         * deploy user
         * database
     * additional tasks
         * add in ruby ruby_app_config [see here](https://github.com/pulibrary/princeton_ansible/blob/master/roles/pulibrary.lib-jobs/tasks/main.yml#L4)
         * add in directory structure for sfx capistrano [see here](https://github.com/pulibrary/princeton_ansible/blob/master/roles/pulibrary.lib-jobs/tasks/main.yml#L11)
         * added a library [see here](https://github.com/pulibrary/princeton_ansible/blob/master/roles/pulibrary.lib-jobs/tasks/main.yml#L18)

## Steps

1. setup princeton_ansible on the developers' systems
   See either [Ansible Fiesta](https://github.com/pulibrary/ansible_fiesta/blob/master/fiesta_lesson_0.md) or [Princeton Ansible](https://github.com/pulibrary/princeton_ansible#install-prerequisites)
1. Created a pulibrary.lib-jobs role in princeton-ansible
   1. Initialized the role https://github.com/pulibrary/princeton_ansible#create-a-new-role
   1. Added dependent roles in meta/main.yml
   1. Added templates in templates/ruby_app_config
   1. Added vault princeton_ansible/group_vars/lib-jobs/vault.yml
   1. Added test (copied from libwww) molecule/default/tests/test_default.py
   1. Ran molecule tests (just to test existence of sfx_env.yml)
      1. `molecule converge`
      1. `molecule verify`
1. Create a playbook in princeton_ansible and ran it on the server (lib-jobs-staging1.princeton.edu)
1. Created tests using rspec for sfx_worlcat
1. Ran rubocop to reformat the code in sfx_worldcat
1. Introduced byebug for helping to debug issues with the code in sfx_worldcat
1. Fix any bugs found when running tests in sfx_worldcat
1. Created and ran playbook for production (lib-jobs-prod1.princeton.edu) in princeton_ansible
1. Installed capistrano in sfx_worldcat and used it to deploy sfx_worldcat to servers
1. SSHed onto the server and ran sfx_worldcat see [running sfxworld_cat instructions](https://github.com/pulibrary/sfx_worldcat#to-run-the-script-on-the-server)

## Troubleshooting & Tips

* `git config --global core.editor "atom --wait"` to set your git editor to atom
* `export LIBRARY_PATH=$LIBRARY_PATH:/usr/local/opt/openssl/lib/` may be needed to set LIBRARY_PATH env variable
* `git branch --merged | grep -v "\*" | grep -v "master" | grep -v "develop" | grep -v "staging" | xargs -n 1` cleans up local branches that are no longer out on github
