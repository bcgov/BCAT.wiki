## Dump database
We take `dev` as example in the following:

1. install oc-cli
`brew install openshift-cli`

2. login to openshift

- copy and paste to your terminal

![CleanShot 2024-11-29 at 09 36 37](https://github.com/user-attachments/assets/045d9efd-6d2e-43df-9375-ba5b49f367b9)
![CleanShot 2024-11-29 at 09 37 19](https://github.com/user-attachments/assets/556c7f01-d0c4-496d-8798-7c6053e65ebb)

3. port-forwarding from local to openshift db
`oc -n <name_space> port-forward <pod_name> <local port>:5432`

EX:
`oc -n bfe2da-dev port-forward bcat-db-dev-2-ks9gk 6432:5432`

![CleanShot 2024-11-29 at 09 39 43](https://github.com/user-attachments/assets/446771f5-5a35-4a9e-afdf-c1010cc2ed96)

4. now you can connect to openshift db with `port: 6432` locally

- grab the db creds from secrets

![CleanShot 2024-11-29 at 09 42 21](https://github.com/user-attachments/assets/0f553264-a644-4572-84cf-7040c143e311)

- dbeaver (optional)

![CleanShot 2024-11-29 at 09 43 45](https://github.com/user-attachments/assets/47aaf90b-166d-4246-a1b1-f135e0ac22c6)

5. dump db
`pg_dump -U trdbbcatd -h localhost -p 6432 -x -s -Fc  bcat > dump.dump`

6. restore db locally
`pg_restore -h localhost  -U db2inst1 --no-owner --role=db2inst1 -v -e -c -C -d template1 dump.dump`