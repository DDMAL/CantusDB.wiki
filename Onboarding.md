## DRAC

First, you will need to get access to the DRAC (Digital Research Alliance of Canada, formerly Compute Canada) servers.

In order to get access, you need to follow the steps below.

1. Register here: [https://ccdb.computecanada.ca/security/login](https://ccdb.computecanada.ca/security/login). You need to provide the following information:

```
Sponsor: jbain
CCRI: qgy-361-01
Fountain School of Performing Arts, Dalhousie University
```

2. After the registration is complete, ask Jennifer to approve your account. Make sure that you can log into [the main Alliance site](https://ccdb.computecanada.ca/security/login).

3. Fill out [this form](https://docs.google.com/forms/d/e/1FAIpQLSeU_BoRk5cEz3AvVLf3e9yZJq-OvcFCQ-mg7p4AWXmUkd5rTw/viewform).

```
Project Name: Platform and Infrastructure for Medieval Music Studies
Cloud: Arbutus
```

4. After getting access, verify that you can log into [The Openstack dashboard](https://arbutus.cloud.computecanada.ca/) with the same credentials as you use for the main Alliance site.

## Setting Up Server SSH

1. Navigate to the User directory on your computer

2. On Mac, press `shift + CMD + .` to show hidden folders

3. Click on the `.ssh` folder, and then `config`

4. Ask a server administrator (Liam or Pouya as of 25 April 2026) to send you the config file to paste.

5. Open Terminal on your Mac and type `ssh cantusdb.staging` or `ssh cantusdb.prod` depending on the server.

