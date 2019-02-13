### Create FreeIpa user

Creates home directory on HDFS. Password to be changed

```
ansible-playbook \
-i environments/dev/hosts \
-u ansible play-bdg-account.yml \
--ask-vault-pass \
--extra-vars "account=mwasiak first_name=Mateusz surname=Wasiak account_state=present init_pass=Nsg9cAPs
```
