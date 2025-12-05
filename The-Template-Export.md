# Description
This guide provides step-by-step instructions on exporting the Akeneo-Shopware Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up the Scheduler for export. Currently, 9 Schedulers can be exported, as displayed below.

![image](https://github.com/user-attachments/assets/b72c2c08-e857-4e37-81f5-b3ec317ae9a3)

* You can export a single or multiple Schedulers. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark the checkbox **Scheduler > Export (top right).**

![image](https://github.com/user-attachments/assets/687ca8ef-e026-4475-98c5-94f5b1c11e1d)

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

![image](https://github.com/user-attachments/assets/2df22cd8-47d5-4677-9218-40e4fb86d864)

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

![image](https://github.com/user-attachments/assets/02ad2a64-8da1-4f89-b228-565df5e70a6c)
