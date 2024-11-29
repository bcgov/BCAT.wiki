## Dump database

1. install oc-cli
`brew install openshift-cli`

2. login to openshift
copy and paste to your terminal

![CleanShot 2024-11-29 at 09 36 37](https://github.com/user-attachments/assets/045d9efd-6d2e-43df-9375-ba5b49f367b9)
![CleanShot 2024-11-29 at 09 37 19](https://github.com/user-attachments/assets/556c7f01-d0c4-496d-8798-7c6053e65ebb)

3. port-forwarding from local to openshift db
`oc -n <name_space> port-forward <pod_name> <local port>:5432`

EX:
`oc -n bfe2da-dev port-forward bcat-db-dev-2-ks9gk 6432:5432`

![CleanShot 2024-11-29 at 09 39 43](https://github.com/user-attachments/assets/446771f5-5a35-4a9e-afdf-c1010cc2ed96)
