# Secondary Targets

Three open-source Indian applications, each scanned at one pinned commit. The Findings come from an automated scan of public code. They are not a legal opinion about these projects, and they say nothing about later versions.

- [TrackMyRupee](trackmyrupee.md): Consent Assessment. In one local Live Probe run, seven assertions were Not Confirmed and one browser assertion was Inconclusive. The Replay Mode Report shows these outcomes beside the static criteria; the committed deliverable Report is static.
- [ai-kyc-platform](ai-kyc-platform.md): Government Identifiers, masked in every Report format.
- [singharya E-KYC](singharya-e-kyc.md): the Report has no Findings. This is the honest outcome of the existing Rules on this pin, not a claim that the code is compliant.

## Reports

Each folder also holds the json, html and pdf versions.

- [TrackMyRupee](../../reports/trackmyrupee/report.md)
- [ai-kyc-platform](../../reports/ai-kyc-platform/report.md)
- [singharya E-KYC](../../reports/singharya-e-kyc/report.md)

## Clone and pin

| Target Application | Clone | Pinned revision |
|---|---|---|
| TrackMyRupee | `https://github.com/OmkarPathak/TrackMyRupee` → `targets/trackmyrupee` | `47990e4f19d7debea70c5d56bab77e3c3f051546` |
| ai-kyc-platform | `https://github.com/JhashankKumar/ai-kyc-platform` → `targets/ai-kyc-platform` | `70a821487c193be445810d836dd9b9b9ae22eb18` |
| singharya E-KYC | `https://github.com/singharya-btech/ML-Based-E-KYC-Fraud-Detection-System` → `targets/singharya-e-kyc` | `e6e78d53edd30fd5be88dcd82d5afc1a2010d025` |

```sh
git clone https://github.com/OmkarPathak/TrackMyRupee.git targets/trackmyrupee
git -C targets/trackmyrupee checkout 47990e4f19d7debea70c5d56bab77e3c3f051546
git clone https://github.com/JhashankKumar/ai-kyc-platform targets/ai-kyc-platform
git -C targets/ai-kyc-platform checkout 70a821487c193be445810d836dd9b9b9ae22eb18
git clone https://github.com/singharya-btech/ML-Based-E-KYC-Fraud-Detection-System.git targets/singharya-e-kyc
git -C targets/singharya-e-kyc checkout e6e78d53edd30fd5be88dcd82d5afc1a2010d025
```
