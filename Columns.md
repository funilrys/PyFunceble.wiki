As `PyFunceble.py` have several columns, it's may be a good idea to document them! :smile:

--------------------------------------------------------------------------------

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=8 orderedList=false} -->

<!-- code_chunk_output -->

* [Domains](#domains)
* [Status](#status)
	* [ACTIVE](#active)
	* [INACTIVE](#inactive)
	* [INVALID](#invalid)
* [Expiration Date](#expiration-date)
	* [Unknown](#unknown)
	* [A date](#a-date)
* [Source](#source)
	* [HTTP Code](#http-code)
	* [IANA](#iana)
	* [NSLOOKUP](#nslookup)
	* [SPECIAL](#special)
		* [Context](#context)
		* [List of `SPECIAL` cases](#list-of-special-cases)
			* [`*.blogspot.*`](#blogspot)
			* [`*.canalblog.com`](#canalblogcom)
			* [`*.doubleclick.net`](#doubleclicknet)
			* [`*.liveadvert.com`](#liveadvertcom)
			* [`*.skyrock.com`](#skyrockcom)
			* [`*.tumblr.com`](#tumblrcom)
			* [`*.wordpress.com`](#wordpresscom)
			* [IP with range](#ip-with-range)
* [HTTP Code](#http-code-1)
	* [List of categorized HTTP status code](#list-of-categorized-http-status-code)
		* [As active](#as-active)
		* [As potentially active](#as-potentially-active)
		* [As inactive or potentially inactive](#as-inactive-or-potentially-inactive)

<!-- /code_chunk_output -->

--------------------------------------------------------------------------------

# Domains

This column is one of the basic ones as it gives us the name of the last tested domain or IP.

--------------------------------------------------------------------------------

# Status

There's 3 possible output for this column.

## ACTIVE

This status is returned when **one of the following cases** is met:

- We can extract the expiration date from `Lookup().whois()`.

  - _Please note that we don't check if the date is in the past._

- `Lookup().nslookup()` don't return an error.

  - _Please note that we don't read the returned value._

- `HTTOCode().get()` return one the following code `[100, 101, 200, 201, 202, 203, 204, 205, 206]`.

## INACTIVE

This status is returned when **all the following cases** are met:

- We can't extract the expiration date from `Lookup().whois()`.
- `Lookup().nslookup()` return `server can't find domain-name.me: NXDOMAIN`.

## INVALID

This status is returned when **the following case** are met:

- Domain does not match `^(?=.{0,253}$)(([a-z0-9][a-z0-9-]{0,61}[a-z0-9]|[a-z0-9])\.)+((?=.*[^0-9])([a-z0-9][a-z0-9-]{0,61}[a-z0-9]|[a-z0-9]))$`

- IP does not match `^(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)`

- Domain extension is unregistered in **[IANA](https://www.iana.org/domains/root/db) Root Zone Database**.

  - Understand by this that the extension **is not present in the `iana-domains-db.json` file**.

# Expiration Date

There's two possible output for this column.

## Unknown

`Unknown` is returned when we could not extract the expiration date from `Lookup().whois()` outputs.

## A date

Only if we could extract the expiration date from `Lookup().whois()`, the date becomes formatted like `02-jan-2017`.

--------------------------------------------------------------------------------

# Source

At the time I write this, there's 5 possible output for this column.

## HTTP Code

This source is returned when **all the following cases** are met:

- We can't extract the expiration date from `Lookup().whois()`.
- The `INACTIVE` status is the one returned by other methods.
- `HTTPCode().get()` outputs is one the following `[100, 101, 200, 201, 202, 203, 204, 205, 206]`.

## IANA

This source is always returned when the domain has the status `INVALID` as invalid comparison data come from the **[IANA](https://www.iana.org/domains/root/db) Root Zone Database**.

## NSLOOKUP

This source is always returned when the taken decision of the status of the domain/IP comes from `Lookup().nslookup()` outputs.

## SPECIAL

### Context

As _PyFunceble_ grows, I thought that a bit of filtering for special cases would be great no I introduced SPECIAL into the sources.

Please consider all 3 digits number that are listed in this section as the HTTP status code catched by `HTTPCode().get()`.

### List of `SPECIAL` cases

#### `*.blogspot.*`

- All `404` are returned as `INACTIVE`
- All `301` which are blocked by Google or does not exist are returned as `INACTIVE`
- All `302` which are blocked by Google are returned as `INACTIVE`

#### `*.canalblog.com`

- All `404` are returned as `INACTIVE`

#### `*.doubleclick.net`

- All `404` are returned as `INACTIVE`

#### `*.liveadvert.com`

- All `404` are returned as `INACTIVE`

#### `*.skyrock.com`

- All `404` are returned as `INACTIVE`

#### `*.tumblr.com`

- All `404` are returned as `INACTIVE`

#### `*.wordpress.com`

- All `301` which match `doesn’t exist` are returned as `INACTIVE`

#### IP with range

- All IPv4 with a range (for example `0.0.0.0/24`) are returned as `ACTIVE`

--------------------------------------------------------------------------------

# HTTP Code

_Consider the following as not fixed and open to modifications._

This section represents how each HTTP codes are considered into `PyFunceble`'s code.

We have categorized them into 3 parts.

- Active

  - Consider those ones as the one that influences HTTP source logic.
  - Please note that the domain is automatically introduced into the official outputs but we keep a record of it `output/HTTP_Analytic/ACTIVE`.

- Potentially Active

  - If the domain status returned by other methods are different from `INACTIVE` or `INVALID` and the HTTP status code is into that list, we save the domain into `output/HTTP_Analytic/POTENTIALLY_ACTIVE`

- Inactive or potentially inactive

  - If the domain status returned by other methods are different from `ACTIVE` and the HTTP status code is on that list, we save the domain into `output/HTTP_Analytic/POTENTIALLY_INACTIVE`

## List of categorized HTTP status code

### As active

- 100 - Continue
- 101 - Switching Protocols
- 200 - OK
- 201 - Created
- 202 - Accepted
- 203 - Non-Authoritative Information
- 204 - No Content
- 205 - Reset Content
- 206 - Partial Content

### As potentially active

- 000
- 300 - Multiple Choices
- 301 - Moved Permanently
- 302 - Found
- 303 - See Other
- 304 - Not Modified
- 305 - Use Proxy
- 307 - Temporary Redirect
- 403 - Forbidden
- 405 - Method Not Allowed
- 406 - Not Acceptable
- 407 - Proxy Authentication Required
- 408 - Request Timeout
- 411 - Length Required
- 413 - Request Entity Too Large
- 417 - Expectation Failed
- 500 - Internal Server Error
- 501 - Not Implemented
- 502 - Bad Gateway
- 503 - Service Unavailable
- 504 - Gateway Timeout
- 505 - HTTP Version Not Supported

### As inactive or potentially inactive

- 400 - Bad Request
- 401 - Unauthorized
- 402 - Payment Required (Not in use but may be seen in the future)
- 404 - Not Found
- 409 - Conflict
- 410 - Gone
- 412 - Precondition Failed
- 414 - Request-URI Too Long
- 415 - Unsupported Media Type
- 416 - Requested Range Not Satisfiable
