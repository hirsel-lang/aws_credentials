# aws_credentials

Hirsel package `hirsel.ai/aws_credentials@1` lives in `aws_credentials/`. A caller supplies a clock, transport, and exactly one role source. Importing the package requires `authority: [Secret]` to seal and share keys and derive signatures. The package has no network, environment, filesystem or clock grant.

## Choose a source

| Source | Exchange |
| --- | --- |
| `TaskRole(path)` | GET an ECS relative path of the form `/v2/credentials/<id>` on `169.254.170.2`. The ID uses letters, digits, hyphens or underscores. |
| `ImdsV2` | PUT a token request on `169.254.169.254`, then use that token for both the role listing and the credential GET. Require one role and a successful metadata code. |
| `WebIdentity(role, read)` | Read a fresh sealed token on each acquisition. The request uses a protected HTTP form segment. Its Secret must allow TLS delivery to the regional STS name. |
| `AssumeRole(role, base)` | Obtain base credentials on each acquisition. Sign the STS form body and headers with SigV4, including the parent's session token when present. The parent key needs KDF rights. |

STS uses the commercial AWS partition, the regional HTTPS endpoint and the 2011-06-15 Query API. Set `Role.region`, `Role.arn` and `Role.session` explicitly. The source never searches for credentials or switches providers.

## Use a generation

Create one `open(source, lead_ms)` owner per identity. Call `refresh(mut provider, mut state, transport, until)` through that owner. The exclusive mutable borrow serializes acquisition. A snapshot holds one immutable generation. Call `credentials(snapshot, now_ms)` immediately before signing and check the returned `expires_ns` at use. Times are Unix milliseconds unless marked otherwise.

Refresh starts at the configured lead. A failed early fetch may reuse a still-valid generation. Cancellation, clock rollback and an already expired reply return errors. Once the observed time reaches expiry the owner drops the old generation. An early refresh does not invalidate previously returned snapshots before their expiry.

The transport owns the trust boundary. Send `request.http` once to `request.origin`, using the origin authority for Host. Verify TLS for STS. Disable redirects and proxies, preserve the target and headers, honor the deadline and stop reading at `MAX_RESPONSE` (65,536 bytes). The library checks that bound again before parsing. Map transport failures to the closed error type.

Keep request and response buffers private. Reply parsing handles plaintext key material before sealing it for KDF use. TLS-7 represents the session token as text in `std.cred.Credentials`. Treat it, headers and request bodies as sensitive. Never log them.

## Share one refresh

For concurrent callers, convert the provider once with `pool(take provider, capacity)`. Use a positive capacity sized for both the inbox and the maximum number of waiting readers. The result contains a client, an owner and a loader. The host supplies their tasks.

1. Drive `dispatch(mut owner, mut clock_state, now_ms, until)` in a loop. The owner samples Unix milliseconds after each event arrives. It rejects clock rollback, starts at most one acquisition, and publishes a complete generation only if it is still valid.
2. On another task loop over `load(loader, mut state, transport, deadline)`. Its deadline callback runs after the trigger, once per acquisition. Use the same time source as the owner. Apply that deadline to token reads and transport calls.
3. Give each reader a handle with `client(c)`. Call `subscribe(c)`, then `receive(take ticket, until)`. A full inbox or waiting list returns `Exhausted`. Dropping a ticket, cancelling a reader or hitting its deadline leaves acquisition alone. A withdrawn waiting slot is reclaimed on completion. Always call `credentials(snapshot, now_ms)` at use, since delivery may take time.
4. To shut down call `stop(c)`. Drop the owner when dispatch returns false on stop, closure or deadline. Drop the loader when load returns false. Supervise the pair together, ending both if either task fails. Stop does not interrupt an ongoing transport call.

The first read inside the lead window triggers refresh. That read and others get the old generation while valid. Cold and expired readers wait for the same result. Failure leaves valid credentials usable, fails waiting readers at expiry and allows the next read to retry. Use a separate pool for each identity, including a change to an explicitly configured role. IMDSv2 discovers the current role on every acquisition. The web identity callback must reread the token on each invocation.

## Offline checks

Run `hirsel test aws_credentials --all --grant Tasks -j 4` and `hirsel run bench`. All keys and replies are synthetic. The source laws check the AWS [container](https://docs.aws.amazon.com/sdkref/latest/guide/feature-container-credentials.html), [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html), [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) and [web identity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) exchanges against scripted transports. Independent SHA-256 and HMAC calculations supply the expected authorization and key-use answers.

The `aws.refresh` reuse workload performs 256 reads in four groups. Each group advances the clock one minute. Credentials last two minutes with a one-minute refresh lead. Each read consumes the generation, ID, token, expiration and a MAC from the sealed key. The output is the SHA-256 of those synthetic records, expected to be `f2c1ed4e9717be6366b45004ea10ff54778c024798498e02da87cba24ae99711`.

The second output line covers four bursts of 64 concurrent readers with a scripted metadata endpoint. At minute zero they share the first fetch. At minute one they get the old generation during refresh, then one extra read checks the replacement. At minute three they share a 503 at expiry and retry in the final burst. The fourth fetch installs generation three. Expected SHA-256 is `2811dd410f1e28bf3c23528f2b160f345c0ca84a8b0aa552bb5ee5792508d946`. The [case inventory](aws_credentials/tests/PORTS.md) records upstream coverage and exclusions.
