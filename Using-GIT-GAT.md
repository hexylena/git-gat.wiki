## About

This repository is automatically created from the Galaxy Training Network tutorials on Galaxy admin. It is intended as

- reference material
- a quick way to setup your own galaxy, based on the docs

## Tags

The tags correspond to the different tutorials:

Tutorial | Tag 
--- | ---
ansible-galaxy | step-1
tus | step-2
cvmfs | step-3
singularity | step-4
tool-management | step-5
data-library | step-6
connect-to-compute-cluster | step-7
job-destinations | step-8
pulsar | step-9
gxadmin | step-10
monitoring | step-11
tiaas | step-12
reports | step-13
ftp | step-14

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