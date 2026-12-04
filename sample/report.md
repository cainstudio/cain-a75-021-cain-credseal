# Agent Credential Review

**SKU:** CAIN-A75-021  
**Development:** #21 Task-scoped, short-lived agent credentials  
**Product status:** DELIVERABLE  
**Engine:** `jit_credentials` (`cain_a75_engines/credentialreview/engine.py`)  
**Profile:** `single_use_credential`  
**Generated:** 2026-12-04T11:14:17Z UTC

## Result

VERIFIED: ephemeral broker-issued credentials, task/action/resource/parameter binding, lifetimes and every use replayed in time order with the right accept or refusal reason; 25/25 failure cases as expected

- **single_use_credential**: VERIFIED
- **honest_broker_log**: SOUND
- **unused_credential_is_fine**: SOUND
- **replay_was_accepted**: UNSOUND
- **expired_credential_accepted**: UNSOUND
- **revoked_credential_accepted**: UNSOUND
- **changed_parameters_accepted**: UNSOUND
- **another_agent_used_it**: UNSOUND
- **used_for_another_resource**: UNSOUND
- **used_after_task_closed**: UNSOUND
- **wrong_refusal_reason_logged**: UNSOUND
- **valid_use_wrongly_refused**: UNSOUND
- **use_of_unknown_credential_accepted**: UNSOUND
- **lifetime_over_policy**: UNSOUND
- **standing_api_key**: UNSOUND
- **multi_use_credential**: UNSOUND
- **agent_minted_its_own_credential**: UNSOUND
- **issued_for_a_closed_task**: UNSOUND
- **issued_to_an_agent_not_on_the_task**: UNSOUND
- **task_without_a_human_owner**: UNSOUND
- **no_parameter_digest**: UNSOUND
- **nonce_reused_across_credentials**: UNSOUND
- **log_out_of_time_order**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the broker's issuance and use log. It does not contact the broker, cannot see a use that was never logged, and does not prove no standing secret exists outside the log. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
