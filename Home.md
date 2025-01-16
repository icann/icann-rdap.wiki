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

## Paging Output

The client has a built-in (embedded) pager. Use of this pager is controlled via the `RDAP_PAGING`
environment variable and the `-P` command argument.

It takes three values:

* "embedded" - use the built-in pager
* "auto" - use the built-in pager if the program is being run from a terminal
* "none" - use no paging

For example, `-P embedded` will default to using the built-in pager.

By default, the client will not use a pager.

When set to "auto", the client determines if a pager is appropriate.
This is done by attempting to determine if the terminal is interactive or not. If the terminal
is not interactive, paging will be turned off otherwise it will be on.

## Output Format

By default, the client will attempt to determine the output format of the information. If it determines the shell
is interactive, output will be in `rendered-markdown`. Otherwise, the output will be JSON.

You can explicitly control this behavior using the `-O` command argument or the `RDAP_OUTPUT` environment variable
(see below).

## Directing Queries To A Specific Server

By default, the client will use the RDAP bootstrap files provided by IANA to determine the authoritative server
for the information being requested. These IANA files have the "base URLs" for the RDAP servers.

You can override this behavior by either specifying a base "object tag" from the IANA object tags registry or with
an explicit URL.

An object tag can be specified with the `-b` command argument or the `RDAP_BASE` environment variable (see below).
For example, `-b arin` will direct the client to find the ARIN server in the RDAP object tag registry.

An explicit base URL can be specified using the `-B` command or the `RDAP_BASE_URL` environment variable.

## Caching

By default, the client will cache data based on the request URL and "self" links provided in the RDAP results.

This can be turned off with the `-N` command parameter or by setting the `RDAP_NO_CACHE` environment variable to "true".

## Logging

The client logs errors, warning, and other information on its processing. This can be controlled with the
`--log-level` command argument or the `RDAP_LOG` environment variable.

## Secure Connections

By default, the client will use secure connections. The following arguments and environment variables can be used
to modify this behavior:

* `-T` or `RDAP_ALLOW_HTTP` : RDAP servers should be using HTTPS. When given or set to true, HTTP will be allowed.
* `-K` or `RDAP_ALLOW_INVALID_HOST_NAMES` : Allows HTTPS connections in which the host name does not match the certificate.
* `-I` or `RDAP_ALLOW_INVALID_CERTIFICATES` : Allows HTTPS connections in which the TLS certificate is invalid.

## Retries

By default, the client will retry queries if given an HTTP 429 response. The following arguments and environmental variables
can be used to modify this behavior:

* `--max-retries` or `RDAP_MAX_RETRIES`: Number of retries to attempt. Default is 1.
* `--max-retry-secs` or `RDAP_MAX_RETRY_SECS`: Maximum number of seconds to wait before a retry if the `retry-after` value is greater.
* `--def-retry-secs` or `RDAP_DEF_RETRY_SECS`: Default number of secons to wait before a retry if no `retry-after` value is provided by the server.

## Configuration

Configuration of this program may be set using environment variables or
using an environment variables configuration file in the configuration
directory of this program. An  example is automatically written to the
configuration directory. This configuraiton file may be customized by
uncommenting out the provided environment variable settings.

The location of the configuration file is platform dependent.

On Linux, this file is located at $XDG_CONFIG_HOME/rdap/rdap.env or
$HOME/.config/rdap/rdap.env.

On macOS, this file is located at
$HOME/Library/Application Support/rdap/rdap.env.

On Windows, this file is located at
{FOLDERID_RoamingAppData}\rdap\config\rdap.env.

## Resetting

Use the `--reset` argument to reset all client state. This will remove the RDAP and IANA caches and
reset the `rdap.env` file (see above) to the default.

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
* Expect gTLD conformance: `rdap-test -g gtld icann.org`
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

## Paging Output

Unlike the `rdap` command, the `rdap-test` command does not page output.

## Output Format

By default, this command will attempt to determine the output format of the information. If it determines the shell
is interactive, output will be in `rendered-markdown`. Otherwise, the output will be JSON.

You can explicitly control this behavior using the `-O` command argument or the `RDAP_TEST_OUTPUT` environment variable
(see below).

## Directing Queries To A Specific Server

The `rdap-test` command will use the RDAP bootstrap files provided by IANA to determine the authoritative server
for the information being requested. These IANA files have the "base URLs" for the RDAP servers.

Unlike the `rdap` command, no explicit base URL can be specified.

## Caching

The `rdap-test` command will cache IANA bootstrap files, but does not caching of RDAP responses.

## Logging

The `rdap-test` command logs errors, warning, and other information on its processing. This can be controlled with the
`--log-level` command argument or the `RDAP_TEST_LOG` environment variable.

## Secure Connections

By default, the `rdap-test` command will use secure connections. The following arguments and environment variables can be used
to modify this behavior:

* `-T` or `RDAP_TEST_ALLOW_HTTP` : RDAP servers should be using HTTPS. When given or set to true, HTTP will be allowed.
* `-K` or `RDAP_TEST_ALLOW_INVALID_HOST_NAMES` : Allows HTTPS connections in which the host name does not match the certificate.
* `-I` or `RDAP_TEST_ALLOW_INVALID_CERTIFICATES` : Allows HTTPS connections in which the TLS certificate is invalid.

## Retries

By default, the `rdap-test` command will retry queries if given an HTTP 429 response. The following arguments and environmental variables
can be used to modify this behavior:

* `--max-retries` or `RDAP_TEST_MAX_RETRIES`: Number of retries to attempt. Default is 1.
* `--max-retry-secs` or `RDAP_TEST_MAX_RETRY_SECS`: Maximum number of seconds to wait before a retry if the `retry-after` value is greater.
* `--def-retry-secs` or `RDAP_TEST_DEF_RETRY_SECS`: Default number of secons to wait before a retry if no `retry-after` value is provided by the server.

## Configuration

The `rdap-test` command uses the same configuration techniques and file as the `rdap` command. However,
environment variables are `RDAP_TEST_XXXX` intead of `RDAP_XXXX` (where XXXX is a specific variable).

## Resetting

Use the `rdap` command `--reset` argument to reset all configuration and state. This will remove the IANA caches and
reset the `rdap.env` file (see above) to the default.