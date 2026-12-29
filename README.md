# Openprovider for [`libdns`](https://github.com/libdns/libdns)

This package implements the [libdns interfaces](https://github.com/libdns/libdns)
for [Openprovider](https://www.openprovider.com/), allowing you to manage DNS zones and records through Openprovider's
API.

## Supported

Through libdns, the provider supports:

- Listing available zones with `ListZones`
- Reading records with `GetRecords`
- Adding records with `AppendRecords`
- Replacing record sets with `SetRecords`
- Deleting records with `DeleteRecords`

Records are exchanged using libdns's concrete record types, including common types such as **A**, **AAAA**, **CNAME**,
**MX**, **NS**, **PTR**, **SRV**, and **TXT**.

Use zone-relative record names such as `www` for `www.example.com.` and `@` for the zone apex.
MX and SRV priorities are also converted between libdns record data and Openprovider's separate priority field.

## Configuration

[Enable API access](https://support.openprovider.eu/hc/en-us/articles/360015453220-How-to-enable-API-access)
in your Openprovider account. Supply your username and password through the provider fields or environment variables.
The provider logs in on demand and refreshes its token automatically.

| Field | Default | Purpose |
|---|---|---|
| `Username` | Required | Openprovider account username |
| `Password` | Required | Openprovider account password |
| `IP` | `0.0.0.0` | IP address sent during login |
| `APIURL` | `https://api.openprovider.eu/v1` | HTTPS API endpoint |
| `UserAgent` | `libdns_openprovider` | HTTP user agent |
| `MaxAttempts` | `3` | Total attempts for reads and login (1–10). Set to 1 to disable transient retries. |
| `TimeoutSeconds` | `30` | HTTP timeout per attempt in seconds |

Zero selects the default for `MaxAttempts` and `TimeoutSeconds`. For direct API access, see the [client package](./client).

### Environment variables

When the provider first initializes its client, it reads these process environment variables **only for empty fields**.

| Variable | Provider field |
|---|---|
| `OPENPROVIDER_USERNAME` | `Username` |
| `OPENPROVIDER_PASSWORD` | `Password` |
| `OPENPROVIDER_IP` | `IP` |

Create a new provider to pick up configuration changes. If you use a `.env` file, load it before using the provider.

The [live integration test](#live-integration-test) also reads `OPENPROVIDER_TEST_ZONE` and `OPENPROVIDER_API_URL`.
In application code, pass the zone to each method and set `Provider.APIURL` directly to override the endpoint.

## Example usage

Set `OPENPROVIDER_USERNAME` and `OPENPROVIDER_PASSWORD` in the environment. Replace `example.com.` with a zone
you control. This example adds an A record.

```go
package main

import (
	"context"
	"log"
	"net/netip"
	"time"

	"github.com/libdns/libdns"
	"github.com/libdns/openprovider"
)

func main() {
	provider := &openprovider.Provider{}
	zone := "example.com."

	added, err := provider.AppendRecords(context.Background(), zone, []libdns.Record{
		libdns.Address{
			Name: "www",
			IP:   netip.MustParseAddr("192.0.2.1"),
			TTL:  time.Hour,
		},
	})
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("added %d record(s)", len(added))
}
```

See the [`_examples`](./_examples) directory for more examples, including listing and modifying records.

## Caveats

- **TTL** must be at least 600 seconds (10 minutes) when creating or updating records.
- **Deletion** requires a name. An empty type, zero TTL or empty value acts as a wildcard.
  For example, `libdns.TXT{Name: "www"}` deletes all TXT records at `www`.
- **Concurrent changes** are serialized within one provider instance. Other clients can modify the zone
  between the read and write steps of `SetRecords` and `DeleteRecords`.
- **Failed writes** may have taken effect. Batch updates have no guaranteed rollback. Read the zone before
  retrying. The provider only retries a write automatically after an HTTP 401 and successful reauthentication.
- **DNSSEC** records may appear in `GetRecords`, but the provider does not manage DNSSEC.
  Exclude provider-managed records from `SetRecords`.

## Testing

### Offline tests

Run `go test -skip TestProviderLive ./...` without credentials. The tests use local TLS servers.
Add `-race` on systems with Go race detector support.

### Live integration test

Set `OPENPROVIDER_USERNAME`, `OPENPROVIDER_PASSWORD` and `OPENPROVIDER_TEST_ZONE` in the environment.
Use an existing zone that is safe to modify. The test skips if any required variable is missing.

```sh
go test -count=1 -run '^TestProviderLive$' .
```

The offline and live lifecycle tests exercise A, AAAA, MX and TXT records at both `host.<label>` and `*.<label>`.
Each name has two TXT values. The tests list zones, append all ten records, then update and delete each group separately. After each change,
they read the zone to verify that updating one TXT value preserves the other and that the other group is unaffected.

The live test uses a unique label under `OPENPROVIDER_TEST_ZONE` and attempts cleanup on failure.
It never writes a wildcard at the zone apex.

### GitHub Actions

**libdns - Openprovider CI** runs module checks, formatting, vet, offline tests and the race detector on Linux on every push and pull request.
It uses the Go version in `go.mod` and requires no Openprovider secrets.

For live testing, open **Settings → Secrets and variables → Actions**.
Store the username and password as secrets and the other settings as repository variables.
Use credentials scoped to a disposable DNS zone whenever possible.

| Repository setting | Required | Purpose |
|---|---|---|
| `OPENPROVIDER_USERNAME` | Yes | API account username |
| `OPENPROVIDER_PASSWORD` | Yes | API account password |
| `OPENPROVIDER_TEST_ZONE` | Yes | Existing zone safe to modify |
| `OPENPROVIDER_IP` | No | Login IP field, defaults to `0.0.0.0` |
| `OPENPROVIDER_API_URL` | No | Trusted HTTPS API endpoint override. Leave unset for the standard endpoint. |

Choose **Actions → libdns - Openprovider live integration test → Run workflow** and select the default branch.
The manual job checks required settings and runs the live lifecycle test. Runs are serialized.
If a runner is forcibly stopped, check for leftover records under labels beginning with `libdns-openprovider-test-`.
