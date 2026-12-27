# GemmaDive E2B-Dive step250 model

Fine-tuned Gemma 4 E2B for the GemmaDive Android on-device voice agent.
Android weight-STE QAT LoRA, patched in place into the official LiteRT-LM bundle.
Best checkpoint: step 250 of 1875. The final checkpoint collapsed from overtraining
(frozen700 exact 0.43%), so step250 is the shipped candidate.

## Measured scores (frozen700, greedy, patched .litertlm file)

- Overall exact: base 48.0% -> tuned 66.0%
- Hinglish/ASR: 35.0% -> 85.0%
- Guardrail/recovery: 32.5% -> 100%
- Hard accessibility tree: 43.2% -> 48.8%
- Risky terminal: 17.1% -> 41.4%, confirm recall 11.1% (weak)
- Canary general chat: 92.0% -> 46.0% (damaged)

## Limitations, read before use

- Action-lane only. General chat is damaged (canary 46%).
- Risky-step confirmation is weak. A deterministic in-app risk gate is required
  before send/pay/delete actions. Do not rely on the model to confirm.
- Phone A/B test pending. Scores are from the frozen700 harness, not a device.
- Screenshot rows were a text proxy, not real screenshot grounding.

## File

- gemma-4-E2B-dive-step250.litertlm
- Size: 2,481,831,936 bytes
- SHA256: 1ec81da04eae39eb4807b5883e8ba8ee8c23cca264fe3f05b412cce6741b02e4

GitHub release assets are limited to 2 GiB per file, so the model is split
into parts in the release. Reassemble and verify:

    cat gemma-4-E2B-dive-step250.litertlm.part* > gemma-4-E2B-dive-step250.litertlm
    sha256sum gemma-4-E2B-dive-step250.litertlm
    # expect 1ec81da04eae39eb4807b5883e8ba8ee8c23cca264fe3f05b412cce6741b02e4

Per-part hashes are in manifest.json in the release.
