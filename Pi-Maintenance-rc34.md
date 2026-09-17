# Pi maintenance candidate: 1.5.0-rc34

[Download rc34](https://github.com/DragonKeeperAlex/GP-SDR/releases/tag/v1.5.0-rc34)

This candidate fixes continuous analog DSP, old queued browser audio, stopped
RTL tuner audio leaking into P25, OP25 talkgroup metadata, inactive mixer rows,
and Band Monitor receiver/control ownership. Banks that cannot fit a receiver
are rejected with an actionable bandwidth message.

## Package requirements

The ARM64 tarball includes the server, license notices and site-specific Pi
configuration examples. It does **not** bundle OP25, SoapySDR, the Soapy helper,
Java/SDRTrunk or optional decoders. These remain separately installed on the
development Pi. This is not yet a clean-machine plug-and-play installer.

## Upgrade safely

Stop the service, preserve the existing executable for rollback, replace only
the server executable and restart. Keep service settings, authentication token,
mounted data directory, profiles, recordings, results and calibration unchanged.
Do not apply the example storage guard unless its mount path matches your setup.
Compare archive SHA-256 with the checksum asset before extracting.

## Verification and limits

Unit/vet/race and JavaScript regression checks passed. Physical Pi tests delivered
Pluto/RTL WFM audio from 98.1 MHz and Pluto OP25 control lock/voice PCM; a fresh
RTL→Pluto P25 transition contained no stopped tuner audio. This is not subjective
all-mode audio-quality acceptance. Per-talkgroup OP25 audio routing, headless
SDRTrunk live audio, HackRF P25 acceptance, second Pluto channels, decoder and
Mapper physical acceptance remain open. Mobile development is paused.

[Exact Pi evidence](https://github.com/DragonKeeperAlex/GP-SDR/blob/main/Docs/PI_REMEDIATION_STATUS.md)
· [Full backlog](https://github.com/DragonKeeperAlex/GP-SDR/blob/main/Docs/MASTER_REMEDIATION_BACKLOG.md)
