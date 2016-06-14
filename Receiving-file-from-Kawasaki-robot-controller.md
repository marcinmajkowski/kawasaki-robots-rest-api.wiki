### Saving robot configuration using TCP terminal (captured with Wireshark)
* :computer: **terminal:** save simple.as `0d` `0a`
* **controller:** `2e` `1b` `5b` `31` `36` _(or `34`)_ `44` `1b` `5b` `4b` >
* **controller:** save simple.as `0d` `0a`
* **controller:** `05` `02` `42`
* **controller:** simple.as
* **controller:** `17`
* :computer: **terminal:** `02` `42` `20` `20` `20` `20` `30` `17`
* **controller:** Saving... (simple.as) `0d` `0a`
* **controller:** `05` `02` `44`
* **controller:** _part of file content..._
* **controller:** `17`
* **controller:** _header_ Network Configuration data `0d` `0a`
* **controller:** `05` `02` `44`
* **controller:** _part of file content..._
* **controller:** `17`
* **controller:** _header_ Network Configuration data `0d` `0a`
* **controller:** `05` `02` `44`
* **controller:** _part of file content..._
* **controller:** `17`
* **controller:** _header_ ROBOT DATA `0d` `0a`
* **controller:** `05` `02` `44`
* **controller:** _part of file content..._
* **controller:** `17` `05` `02` `44` _in between lines_
* **controller:** `17` `05` `02` `45` `17` _the end_
* :computer: **terminal:** `02` `45` `20` `20` `20` `20` `30` `17`
* **controller:** File save completed `0d` `0a` >