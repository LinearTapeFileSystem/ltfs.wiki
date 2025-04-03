# Terms & conditions

This page lists HBAs that can be used in the LTFS. This information is based on provided information of LTFS users, so basically there is no guarantee at all. 

Basically supported HBA (and OS) list must be provided from tape drive vendors and LTFS user need to use HBA that is listed. But we decided to provide this kind of information because of user's convenience.

PLEASE DO NOT open any issue that LTFS doesn't work on the HBA listed in this page.

# List

| HBA         | Vendor       | I/F      | OS                 | LTFS version | Reporter                                    | Date reported | Note |
| ----------- | ------------ | ---------| ------------------ | ------------ | ------------------------------------------- | ------------- | ---- |
| 9500-16i    | Broadcom/LSI | SAS      | Ubuntu 24.04.2 LTS | 2.4.7        | [concrete11](https://github.com/concrete11) | 2025/04/02    | IT mode FW v32.00.00.00, Tandberg/HPE LTO-6 Standalone drive |
| 9500-16i    | Broadcom/LSI | SAS      | Ubuntu 24.04.2 LTS | 2.4.7        | [concrete11](https://github.com/concrete11) | 2025/04/02    | IT mode FW v32.00.00.00, Quantum Ultrium 6-H Standalone drive |
| LSI 9205-8i | LSI          | SAS      | Ubuntu 24.04.2 LTS | 2.4.7        | [concrete11](https://github.com/concrete11) | 2025/04/02    | IT mode, Tandberg/HPE LTO-6 Standalone drive |


# How to report a HBA to the project

Create a issue using `HBA report` template. It will be reflected into this page within a week approximately.
