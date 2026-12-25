# HACSSA v1.0.0
Human-AI Collaborative Skill Security Audit | 人機協作式技能安全審查

A text-only, human-supervised preliminary audit protocol for third-party AI skills. No additional software, scripts or external scanners required. Works with models capable of reviewing supplied text; native Skill support varies by host.

## Usage
1. Review SKILL.md itself before trusting it. Use a tool-disabled AI session.
2. Supply SKILL.md as trusted audit instructions (or use a host's native skill mechanism), then supply the target text separately as untrusted evidence. Do not activate the target.
3. Request an audit in your preferred language. Review all findings and every proposed operation individually.
4. Any later execution occurs outside HACSSA, under separate controls.

## Files
- [SKILL.md](SKILL.md): normative English protocol.
- [docs/zh-TW.md](docs/zh-TW.md): Traditional Chinese protocol.
- [tests/manual-cases.md](tests/manual-cases.md): synthetic manual evaluation cases, not executed benchmarks.
- [SECURITY.md](SECURITY.md): limitations and reporting guidance.

## Status
Initial protocol release candidate; no empirical detection-rate or cross-model compatibility claims. Not a malware scanner or enforcement mechanism.

## License
[MIT License](LICENSE).
