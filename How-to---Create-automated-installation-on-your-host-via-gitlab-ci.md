You can use the ansible scripts of one of our "Virtual-Boxes" to perform an installation on your host. The best way to do this is to use an automated CI process such as gitlab-ci or github actions. You can then start the installation fully automatically with a simple click in the browser or even use a scheduled installation. We demonstrate this here using the example of gitlab-ci.

Steps
* Create a private git repository in your gitlab instance - the _config-repo_. This repository will contain all your private configuration like URLs, mail-adresses, passwords, ....
* Create an "installation-" or "work-user" on your host and assure the host can be reached via ssh from the gitlab instance.
* Create SSH-keys that can be used by the gitlab-ci.
```
test ! -d .tmp && mkdir .tmp
ssh-keygen -t rsa -b 2048 -N '' -f .tmp/gitlab-ci
echo "# Gitlab-CI" >> authorized_keys && cat .tmp/gitlab-ci.pub >> authorized_keys
echo "Set Gitlab-CI Variable 'SSH_PRIVATE_KEY' to:" && base64 .tmp/gitlab-ci -w 0
echo "Set Gitlab-CI Variable 'SSH_KNOWN_HOSTS' to:" && ssh-keygen -H -F YOUR-HOST
```
* Set these variables (*SSH_PRIVATE_KEY* and *SSH_KNOWN_HOSTS*) in the config-repo in gitlab: **Settings -> CI / CD -> Variables**
* Add the public-ssh-key from the `authorized_keys` file to the `~/.ssh/authorized_keys` of your "work-user" on your host.
* Create the _.gitlab-ci.yml_ in your _config-repo_
```
stages:
  - deploy

.deploy_job:
  image: registry.gitlab.com/tibhannover/docker-ansible-playbook:2.9.22
  stage: deploy
  before_script:
    - 'which ssh-agent || ( apt-get update -y && apt-get install openssh-client -y )'
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | base64 -d | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
    - echo "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
    - chmod 644 ~/.ssh/known_hosts
  script:
    - ansible-playbook -v -i ${INVENTORY_FILE} prerequisites.yml
    - ansible-playbook -v -i ${INVENTORY_FILE} box/system.yml

Develop Update:
  variables:
    INVENTORY_FILE: inventory_DEV.yml
  extends: .deploy_job
  only:
    - master
  when: manual
```
* Create the local _prerequisites.yml_ playbook in your _config-repo_. There you can execute all tasks needed for the actual installation - for example cloning the box or loading ansible roles from the Ansible-Galaxy.
```
---
- hosts: all
  tasks:
    - name: checkout box locally
      git:
        repo: 'https://github.com/TIBHannover/one-of-our-boxes'
        dest: '{{ inventory_dir }}/box'
        force: yes
        version: '{{ box_version }}'
      delegate_to: localhost
    
#    - name: install required ansible-galaxy roles
#      shell: ansible-galaxy install -r box/requirements.yml
#      delegate_to: localhost
```
* Create the inventory-file for your host in the _config-repo_, for example _inventory_DEV.yml_
```
# Have a look at the available ansible groups and variables under "box/ansible/group_vars" of your box thoroughly.
# Set the ansible connection variables and group-variables thoroughly for each group
edusharing:
  hosts:
    your.host.org:
      # connection variables
      ansible_ssh_user: user              # your "work-user"
      ansible_become_method: su           # become_method for root privileges, if necessary in the box
      ansible_become_password: changeme
      ansible_become_flags: '-'

      # group variables
      # Set all group-specific ansible variables here that are required to install the Box.

another-group:
  hosts:
    your.other.host.org:
      ...
```
* Now you should be able to execute the installation via the gitlab-ci of your _config-repo_ -> go to [URL OF YOUR config-repo]/pipelines/latest and click the Update-Button
