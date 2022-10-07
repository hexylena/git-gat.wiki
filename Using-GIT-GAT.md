## About

This repository is automatically created from the Galaxy Training Network tutorials on Galaxy admin. It is intended as

- reference material
- a quick way to setup your own galaxy, based on the docs

## Tags

The tags correspond to the different tutorials:

Tutorial | Tag 
--- | ---
ansible-galaxy | https://github.com/hexylena/git-gat/tree/step-1
tus | https://github.com/hexylena/git-gat/tree/step-2
cvmfs | https://github.com/hexylena/git-gat/tree/step-3
singularity | https://github.com/hexylena/git-gat/tree/step-4
tool-management | https://github.com/hexylena/git-gat/tree/step-5
data-library | https://github.com/hexylena/git-gat/tree/step-6
connect-to-compute-cluster | https://github.com/hexylena/git-gat/tree/step-7
job-destinations | https://github.com/hexylena/git-gat/tree/step-8
pulsar | https://github.com/hexylena/git-gat/tree/step-9
gxadmin | https://github.com/hexylena/git-gat/tree/step-10
monitoring | https://github.com/hexylena/git-gat/tree/step-11
tiaas | https://github.com/hexylena/git-gat/tree/step-12
reports | https://github.com/hexylena/git-gat/tree/step-13
ftp | https://github.com/hexylena/git-gat/tree/step-14

## Running

There is a "default" password (you might want to change if you're using this for a public galaxy)

```console
echo -n password > .vault-password.txt
ansible-vault edit group_vars/secret.yml
```

Then you can install missing dependencies and run it.

```console
ansible-galaxy install -p roles -r requirements.yml
ansible-playbook galaxy.yml
```