# ADR-0005: HubSpot as the source of truth for follow-ups

**English** · [Français](0005-hubspot-source-of-truth.fr.md)

- Status: Accepted
- Date: 2026-11-19

## Context

A follow-up must stop as soon as the owner has talked to the lead, wherever that happened. The workflow cannot see the owner's inbox or phone calls.

## Options considered

Follow up on a timer only · check a Google Sheets status · check the HubSpot lead status

## Decision

Create or update the contact in HubSpot with lead status `NEW`. After 2 days, read the contact again and send the follow-up only if the status is still `NEW`, then mark it as contacted. Google Sheets keeps an append-only registry for audit.

## Consequences

- The owner stops a follow-up by changing one field in the CRM they already use.
- No duplicate follow-ups: HubSpot upserts by email.
- n8n's HubSpot node still calls the v1 contacts API; it works with a service key (tested) but must be watched for deprecation.
