# ICANN RDAP

This project contains ICANN's open-source implementation of the Registry Data Access Protocol (RDAP).  It includes four Rust packages (crates):

* **`icann-rdap-cli`**: Command-line interface client.
  * The `rdap` command.
  * The `rdap-test` command.
* **`icann-rdap-client`**: Library for making RDAP requests.
* **`icann-rdap-common`**: Library of RDAP data structures.
* **`icann-rdap-srv`**: Simple, in-memory RDAP server.
