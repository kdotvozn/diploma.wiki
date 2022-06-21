We can install Jenkins manually or using Ansible if we need to do it or remotely or just faster.

To configure the ansible to install Jenkins, run these commands:

## Write IP in inventory.txt
```
[Jenkins]
Jenkins_ubuntu  ansible_host={{ ip }} ansible_ssh_user=ubuntu ansible_ssh_private_key_file=~/.ssh/key.pem
```

## Create main.yml

Write the following text in main.yml:

```yaml
---
- name: Deploy a web application
  hosts: all
  become: yes

  roles:
    - { role: jenkins }
```
 
If you perform installation using Ansible on Jenkins machine, in `main.yml` change "hosts: all" to "hosts: localhost"

## Create role

In `roles` directory, run following command:
```
ansible-galaxy init jenkins

## Ansible Jenkins role

* Create tasks for install and configure tomcat server

File `roles/jenkins/tasks/main.yml`:

```yaml
---

- name: Install java
  apt:
    name: openjdk-11-jdk
    state: latest

- name: Add an Apt signing key, uses whichever key is at the URL
  ansible.builtin.apt_key:
    url: https://pkg.jenkins.io/debian/jenkins.io.key
    state: present

- name: Add Jenkins repository
  command: sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

- name: Install jenkins
  apt:
    name: jenkins
    update_cache: yes

- name: cat file
  shell: cat /var/lib/jenkins/secrets/initialAdminPassword
  register: cat_content_file

- name: echo file
  debug:
    msg: "{{ cat_content_file.stdout }}"
```

## Run

To run, type:
```
ansible-playbook -i inventory.txt main.yml
```




Useful links:
https://www.jenkins.io/doc/tutorials/tutorial-for-installing-jenkins-on-AWS/#configure-jenkins
https://www.youtube.com/watch?v=ZuAdOsPfQfk