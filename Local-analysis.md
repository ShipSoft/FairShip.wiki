1. Install vagrant https://www.vagrantup.com/
2. Create a directory for your SHiP work and create VM from there:
```
mkdir ship-work
cd ship-work

vagrant init alexeym/scientificlinux-6.5
vagrant up --provider virtualbox
```

3.  In the same dir, save your ssh config
```
vagrant ssh-config | sed 's/Host\ default/Host\ shipvm/g' >> ~/.ssh/config
```

4. Cool, now you can `ssh -Y shipvm`

