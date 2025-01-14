This project contains ICANN's open-source implementation of the Registry Data Access Protocol (RDAP).  It includes four Rust packages (crates):

* **`icann-rdap-cli`**: Command-line interface client.
  * The [`rdap`](#rdap-command) command.
  * The [`rdap-test`](#rdap-test-command) command.
* **`icann-rdap-client`**: Library for making RDAP requests.
* **`icann-rdap-common`**: Library of RDAP data structures.
* **`icann-rdap-srv`**: Simple, in-memory RDAP server.

# `rdap` Command

The `rdap` command is a command-line interface (CLI) client for RDAP.

## Basic Queries

* Domain: `rdap example.com`
* TLD: `rdap .com`
* IP Address: `rdap 192.0.2.1`
* CIDR: `rdap 10/8`
* ASN: `rdap as64496`
* URL: `rdap https://rdap.iana.org/domain/com`

## Command Help

* brief: `rdap -h`
* extended: `rdap --help`

## Exit Codes

Here's a summary of the `rdap` command exit codes, based on [`error.rs`](https://github.com/icann/icann-rdap/blob/main/icann-rdap-cli/src/bin/rdap/error.rs):

| Exit Code | Description | Category |
|---|---|---|
| 0 | Success | Success |
| 10 | `termimad` error | Internal Error |
| 11 | `minus` error | Internal Error |
| 40 | I/O error | I/O Error |
| 42 | Client error (within `RdapClient`) | I/O Error (rdap client) |
| 43 | I/O error (within `RdapClient`) | I/O Error (rdap client) |
| 60 | Response error (within `RdapClient`) | RDAP Server Error |
| 62 | Parsing error (within `RdapClient`) | RDAP Server Error |
| 63 | JSON error (within `RdapClient`) | RDAP Server Error |
| 70 | Bootstrap unavailable (within `RdapClient`) | Bootstrap Error |
| 71 | Bootstrap error (within `RdapClient`) | Bootstrap Error |
| 72 | IANA response error (within `RdapClient`) | Bootstrap Error |
| 100 | JSON error | RDAP Error |
| 101 | IANA error | RDAP Error |
| 102 | Invalid bootstrap file | RDAP Error |
| 103 | Bootstrap not found | RDAP Error |
| 104 | No registrar found | RDAP Error |
| 105 | No registry found | RDAP Error |
| 200 | Unknown output type | User Error |
| 201 | Error on checks | User Error |
| 202 | Invalid query value (within `RdapClient`) | User Error |
| 203 | Ambiguous query type (within `RdapClient`) | User Error |
| 204 | Domain name error (within `RdapClient`) | User Error |
| 250 | Poison error (internal to rdap client) | Internal Error |

# `rdap-test` Command

The `rdap-test` command is a command-line interface (CLI) testing utility. The purpose of this command is to help
RDAP service operators improve their services. This command does not cover all issues with RDAP and is intended as
yet another tool to help improve RDAP. This command is not a substitute for more comprehensive tools such the
[ICANN RDAP Conformance Tool](https://github.com/icann/rdap-conformance-tool).

The `rdap-test` command can directly output JSON and has a set of exit codes making it easy to integrate into CI/CD pipelines
and other software development practices. This command can also use RDAP bootstrapping, including referral chasing, enabling
the tests for finding of authoritative RDAP services.

## Basic Queries

* Domain: `rdap-test icann.org`
* Domain @ registrar: `rdap-test -r icann.org`
* URL: `rdap-test https://rdap.iana.org/domain/com`
* JSON format: `rdap-test -O json icann.org`

## Command Help

* brief: `rdap-test -h`
* extended: `rdap-test --help`

## Exit Codes

| Exit Code | Description                                       | Category          |
| --------- | ------------------------------------------------- | ---------------- |
| 0         | Success                                          | Success          |
| 1         | Tests completed with execution errors.          | Test Failure     |
| 2         | Tests completed, warning checks found.           | Test Warning     |
| 3         | Tests completed, error checks found.             | Test Failure     |
| 10        | Internal error related to terminal display (termimad) | Internal Error   |
| 40        | I/O Error or Test Execution Error                  | I/O Error        |
| 42        | RDAP Client Error - Client                      | RDAP Client Error |
| 43        | RDAP Client Error - I/O                          | RDAP Client Error |
| 60        | RDAP Client Error - Response                     | RDAP Client Error |
| 62        | RDAP Client Error - Parsing Error                 | RDAP Client Error |
| 63        | RDAP Client Error - JSON                         | RDAP Client Error |
| 70        | RDAP Client Error - Bootstrap Unavailable        | RDAP Client Error |
| 71        | RDAP Client Error - Bootstrap Error              | RDAP Client Error |
| 72        | RDAP Client Error - IANA Response                | RDAP Client Error |
| 100       | JSON error                                        | RDAP Error       |
| 101       | IANA error                                        | RDAP Error       |
| 102       | Invalid IANA bootstrap file                      | RDAP Error       |
| 103       | Bootstrap not found                               | RDAP Error       |
| 104       | No registrar found                                | RDAP Error       |
| 105       | No registry found                                 | RDAP Error       |
| 200       | Unknown output type                               | User Error       |
| 202       | RDAP Client Error - Invalid Query Value           | RDAP Client Error |
| 203       | RDAP Client Error - Ambiguous Query Type         | RDAP Client Error |
| 204       | RDAP Client Error - Domain Name Error             | RDAP Client Error |
| 250       | RDAP Client Error - Internal Poison Error        | RDAP Client Error |
