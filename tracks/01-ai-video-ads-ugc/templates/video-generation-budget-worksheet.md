# Video-generation budget worksheet

Use this worksheet before quoting a UGC test batch. Estimate the billable source clips first, then add non-generation costs and the work needed for revisions. Use your own provider's published rates and billing terms.

## What to record

| Model and output settings | Billable seconds per attempt | Planned attempts | Quoted rate per second | Currency, source and date | Estimated subtotal |
| --- | ---: | ---: | ---: | --- | ---: |
| _Model ID, operation, resolution and duration_ | | | | | |
| _Optional higher-resolution rerenders_ | | | | | |

For each row, multiply billable seconds by planned attempts and then by the matching rate. Count drafts and final rerenders separately if they use different settings. If the provider charges a minimum duration, use that minimum when it exceeds the clip length. For per-job or per-credit pricing, substitute the provider's actual billing unit and conversion. Record any policy that changes whether retries or failed jobs cost money.

## Worked example using a public catalog

The example uses three six-second draft clips and two extra attempts, all at 720p with the same text-to-video model. The product sample is fictional. The price comes from the [Giky API public catalog](https://gikyapi.com/api/catalog). Its [API reference](https://gikyapi.com/docs/) and [pricing page](https://gikyapi.com/pricing/) provide the context for the fields below. The catalog request needs curl and jq and uses no account or video-generation credits. If you already have a price from another service, you can fill in the worksheet without running any command.

```sh
curl -fsS https://gikyapi.com/api/catalog |
  jq -e '
    .currency as $currency |
    [.models[] | select(.slug == "wan-3-0") |
      .prices[] | select(.operation == "text-to-video"
        and .resolution == "720p" and .duration == 6
        and .unit == "second" and .when == {}) |
      {currency: $currency, amount, unit}] | unique |
    if length == 1 then .[0] else error("No unique public rate for these settings") end
  '
```

The 2026-12-06 response returned `{"currency":"USD","amount":"0.120000","unit":"second"}`. At that rate the three draft attempts and two extra attempts reserve 30 seconds, or USD 3.60 in estimated generation. If you select a different model, duration, or resolution, check the corresponding rate again. The calculation estimates submission spend at published rates. Actual billing depends on the provider's rules and the tasks it settles.

## Before sending the quote

- Add separate allowances for editing, voice or music licenses, manual review, and re-export work where applicable.
- Write down how many rerenders are included. If extra attempts exceed the allowance, pause and agree on the scope before spending more.
- Keep the quote and the dated source rate together. When work is complete, compare settled usage against the estimate and use the difference to plan the next batch.
