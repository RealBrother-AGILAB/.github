# AGI Lab

[Website](https://realbrother-agilab.github.io/en/) · [홈페이지](https://realbrother-agilab.github.io/) · [繁體中文](https://realbrother-agilab.github.io/zh-tw/) · [简体中文](https://realbrother-agilab.github.io/zh-cn/)

AGI Lab is the AI research lab of Real Brother Inc. We look to how the brain works for the path to AGI, and research AI that keeps learning after deployment, from software down to chips.

- **CoA**: A learning structure that protects the neurons in frequent use and learns with the rest
- **Model transplant**: Moving large open models into the CoA structure
- **Slot composition engine**: Handles work that must not be wrong, such as accounting, by fixed rules
- **AIBOM-N**: An open tool that checks, neuron by neuron, whether an AI model is still the original
- **Learning on AI chips**: Letting chips that only produced answers learn by themselves
- **Neuromorphic silicon**: A chip modelled on the brain that learns on little power
- **Physical AI**: Models that let robots keep learning where they work

## Open source

**AIBOM-N** checks, neuron by neuron, whether an AI model is still the signed original, even after it has been converted to a lower precision. [How it works](https://realbrother-agilab.github.io/en/aibom-n/)

![Thirty layers of 1,536 neurons each. Twenty neurons in layer 10 and five in layer 20 are marked in orange](https://raw.githubusercontent.com/RealBrother-AGILAB/.github/main/profile/slots.svg)

*A test with 25 neurons swapped in from another model. Orange marks where they are. All 25 were found.*

| Repository | What it holds |
| --- | --- |
| [aibom-n](https://github.com/RealBrother-AGILAB/aibom-n) | The tool: issue, sign and check ledgers, and export them to CycloneDX and SPDX (Apache-2.0, pre-release) |
| [aibom-n-ledgers](https://github.com/RealBrother-AGILAB/aibom-n-ledgers) | Signed ledgers for 6 public models and 5 official converted releases, with a transparency log (CC-BY-4.0) |

A match means the model is the one that was signed. It does not mean the model is safe.

## AGI Lab 소개

AGI Lab은 주식회사 리얼브라더의 AI 연구실입니다. 뇌의 작동 원리에서 AGI로 가는 길을 찾고, 배포한 뒤에도 계속 배우는 AI를 소프트웨어부터 칩까지 연구합니다.

- **CoA**: 자주 쓰는 뉴런은 지키고 나머지로 배우는 학습 구조
- **모델 이식**: 공개된 대형 모델을 CoA 구조로 옮기는 기술
- **슬롯 조합 엔진**: 회계 계산처럼 틀리면 안 되는 일을 정해진 규칙으로 처리하는 엔진
- **AIBOM-N**: AI 모델이 원본 그대로인지 뉴런 단위로 확인하는 공개 도구
- **AI 칩에서 학습**: 답을 내는 데만 쓰던 칩이 스스로 배우게 하는 기술
- **뉴로모픽 반도체**: 뇌의 방식을 본떠 적은 전기로 배우는 칩
- **피지컬 AI**: 로봇이 현장에서 계속 배우게 하는 모델

Contact: agilab2025@gmail.com · Security reports: realbrother24@naver.com (subject "aibom-n security")
