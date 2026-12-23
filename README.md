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

## Offline checks

Run `hirsel test aws_credentials --all -j 4` and `hirsel run bench`. All keys and replies are synthetic. The source laws check the AWS [container](https://docs.aws.amazon.com/sdkref/latest/guide/feature-container-credentials.html), [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html), [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) and [web identity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) exchanges against scripted transports. Independent SHA-256 and HMAC calculations supply the expected authorization and key-use answers.

The `aws.refresh` reuse workload performs 256 reads in four groups. Each group advances the clock one minute. Credentials last two minutes with a one-minute refresh lead. Each read consumes the generation, ID, token, expiration and a MAC from the sealed key. The output is the SHA-256 of those synthetic records, expected to be `f2c1ed4e9717be6366b45004ea10ff54778c024798498e02da87cba24ae99711`.
