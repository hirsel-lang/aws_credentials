# Credential refresh cases

Adapted from [Botocore test_credentials.py](https://github.com/boto/botocore/blob/92040151e79dd187dcf28365b543a38deae3e910/tests/unit/test_credentials.py) at 92040151e79dd187dcf28365b543a38deae3e910. Copyright (c) 2012-2013 Mitch Garnaat and Copyright 2012-2016 Amazon.com, Inc. or its affiliates. All Rights Reserved. See [Apache-2.0](LICENSE-BOTOCORE) and [notice](NOTICE-BOTOCORE). The notice retains the Botocore attribution. Vendored HTTP dependencies are absent.

The four classes below supply 24 scenarios, counting the two mandatory concurrency parameters separately. We port 19 and exclude five. We use synthetic wire replies, explicit lead times and channel barriers in place of SDK mocks, threads and sleep. A sealed key is checked by computing a MAC. The reader can always use an unexpired snapshot during background acquisition. The serialized call waits for completion. There is no separate mandatory interval before expiry.

| Class | Upstream case (omit the common test_ prefix) | Hirsel law or exclusion |
| --- | --- | --- |
| TestRefreshableCredentials | refresh_needed | malformed_refresh, rotate_instance_role |
| | no_expiration | Excluded. Temporary role credentials require expiry. |
| | no_refresh_needed, get_credentials_set | advisory_window |
| | concurrent_reader_gets_refreshed_frozen_credentials | shared_refresh |
| | refresh_returns_empty_dict, refresh_returns_none, refresh_returns_partial_credentials | malformed_refresh |
| | create_from_metadata_uses_default_advisory_window | lead_boundaries (explicit 15 minutes) |
| | create_from_metadata_mandatory_refresh_failure_raises | Excluded. Still valid. |
| TestDeferredRefreshableCredentials | refresh_using_called_on_first_access, refresh_only_called_once | advisory_window |
| | uses_default_advisory_window_after_first_fetch | lead_boundaries |
| | mandatory_refresh_failure_after_first_fetch_raises | Excluded. Still valid. |
| TestRefreshLogic | mandatory_refresh_needed, advisory_refresh_needed | lead_boundaries (2 and 4 seconds left) |
| | refresh_fails_is_not_an_error_during_advisory_period | advisory_window |
| | exception_propogated_on_error_during_mandatory_period | Excluded. Still valid. |
| | exception_propogated_on_expired_credentials, refresh_giving_expired_credentials_raises_exception | failed_refresh |
| TestCredentialRefreshConcurrency | concurrent_reader_gets_refreshed_frozen_credentials, advisory_refresh_concurrent_callers_reuse_cached_credentials | shared_refresh |
| | mandatory_refresh_concurrent_callers_wait_for_single_refresh [expired] | shared_refresh |
| | mandatory_refresh_concurrent_callers_wait_for_single_refresh [mandatory] | Excluded. Still valid. |

Provider discovery, SDK profiles, backoff and expiration extensions are outside this selection. The pinned [signing package](https://github.com/hirsel-lang/aws_sigv4/blob/427c7582460506d63bef034f1f01390d16ca527b/NOTICES.md) owns the AWS4 signing vectors. Run its laws separately.
