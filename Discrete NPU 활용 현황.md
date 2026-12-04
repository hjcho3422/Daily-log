D-NPU STRATEGY BRIEF · 2026.12.04 · 검토용

# Hybrid AI와 Discrete NPU 사업 전략 통합 보고서

Hybrid AI · GPU 경쟁력 · Personal AI Agent & PoC

그룹장님 제공 자료 세 편을 하나의 문서로 재구성했다. 수치, 사업 매력도, 제품 사양, PoC 및 로드맵은 원문의 검토 가설이며 실측·시장 검증 결과가 아니다.

## PART 01 — Hybrid AI와 Discrete NPU 사업 전략

Cloud AI가 존재하는 상황에서 로컬 AI가 필요한 이유와 기업·개인 시장의 차별화 방향

### 01.1 Executive Summary

On-device AI의 필요성과 Discrete NPU의 필요성은 동일하지 않다.

Cloud AI는 대형 모델과 복잡한 추론에 강하고, On-premise AI는 기업 기밀정보와 전사 지식의 중앙 관리에 유리하다. On-device AI는 실시간 데이터 처리, 오프라인 동작, 지속적인 개인 Context 활용에 강점이 있다. 기업의 On-premise 도입은 보안만을 근거로 한 로컬 AI의 가치를 감소시킬 수 있다. 개인은 전용 중앙 서버가 일반적이지 않아 반복 업무와 개인화 서비스에 로컬 AI를 활용할 가능성이 있다.

| 기존 접근 | 권고 방향 |
| --- | --- |
| Cloud 대체 | Cloud·On-premise와 연계하는 Hybrid AI |
| 대형 LLM 로컬 구동 | Always-on Agent 및 Multimodal 서비스 |
| TOPS 중심 차별화 | 사용자 체감 성능, Host 자원 절감, TCO 검증 |

원문의 시장 전망 및 경제성은 실측이나 외부 시장 조사 결과가 아닌 가정 및 정성 평가다.

### 01.2 세 가지 AI 배치 방식의 비교

보안뿐 아니라 비용, 응답성, 관리 및 데이터 접근 요구를 고려한다.

| 항목 | Cloud AI | On-premise AI | On-device AI |
| --- | --- | --- | --- |
| 모델 규모 | 대형 모델 유리 | 서버 규모에 의존 | 기기 자원 제약 |
| 기밀정보 | 계약·정책 의존 | 중앙 보안 관리 | 로컬 처리 가능 |
| 응답 지연 | 외부망 의존 | 사내망·부하 의존 | 로컬 처리 유리 |
| Always-on | 반복 호출 비용 | 서버 자원 부담 | 저전력 처리 유리 |
| 전사 지식 | 연동 필요 | 통합 관리 유리 | 접근 범위 제한 |
| 오프라인 | 일반적으로 불가 | 사내망 필요 | 가능 |
| 경제성 | 사용량 기반 | 공유 및 증설 | 기기별 추가 투자 |
| 운영 관리 | 서비스 제공자 중심 | 중앙 관리 유리 | 분산 관리 부담 |

중앙 서버가 충분한 성능을 제공하면 문서 요약, 사내 RAG, 기밀정보 분석, Code 생성은 별도의 고성능 로컬 가속기를 요구하지 않을 수 있다. 로컬 저장 자체도 암호화·접근통제·업데이트 정책 없이는 보안을 보장하지 않는다.

**로컬 AI의 잔존 가치:** 실시간성, 오프라인 연속성, 데이터 최소 전송, 반복 추론의 분산 처리.

### 01.3 기업용 Always-on AI의 기회

보안 중심에서 실시간 업무 지원 및 중앙 서버 부하 절감으로 전환.

| 응용 | 중앙 AI 대체 가능성 | Discrete NPU 잠재력 |
| --- | --- | --- |
| 사내 챗봇 / RAG / 문서 요약 | 높음 | 낮음 |
| 개인 업무 이력 검색 | 높음 | 낮음~중간 |
| 실시간 화면 이해 / 회의 지원 | 중간~높음 | 중간 |
| Autonomous PC Agent | 중간 | 중간~높음 |
| Always-on Multi-Agent | 중간 | 높음(조건부) |
| 오프라인 전문 업무 | 낮음 | 높음(조건부) |

#### 서버 부하 및 Multimodal 데이터 예시

| 가정 | 계산 결과 |
| --- | --- |
| 직원 1만 명, 인당 50→1,000회/일 | 50만→1,000만 요청/일 |
| 요청당 1,200 Token | 6억→120억 Token/일 |
| 80% 요청 로컬 전환 | 중앙 요청 200만 회/일 |
| PC 1만 대, 1장/s, 100KB/장 | 총 8Gbps; 8시간 28.8TB |

로컬 변화 감지와 의미 추출은 전송량과 서버 분석량을 줄일 수 있다.

모든 직원이 동시에 동작하는 가상 예시. 실제 효과는 이벤트 기반 샘플링, Batching, 모델 연산량 및 동시 사용률에 따라 달라진다.

### 01.4 개인용 Always-on AI

사용자가 직접 질문하지 않아도 필요한 순간에 지원하는 개인 AI.

| 응용 | 서비스 예시 | D-NPU 잠재력 |
| --- | --- | --- |
| Personal Memory | 문서·화면·대화 기억 및 검색 | 중간 |
| Autonomous PC Agent | 작업 상태 인식, 반복 업무 자동화, 결과 검증 | 중간~높음 |
| AI Tutor | 학습 화면·음성 이해, 오류 발생 시 지도 | 중간 |
| Gaming Assistant | 게임 화면 분석, 실시간 전략 코칭 | 중간~높음 |
| Content Creator | 편집 화면 분석, 자막·객체 추적·생성 보조 | 높음(조건부) |
| Personal Security | 피싱·사기 메시지, 위험 상황 감지 | 낮음 |
| AI Companion / Smart Home | 음성·상황 이해, 개인화 알림·기기 제어 | 낮음~중간 |

개인용 시장은 반복 Cloud 호출 절감 및 오프라인 경험의 가치가 있지만, Cloud 구독 가격·사용 빈도·배터리 영향·HW 구매 의향이 사업성을 결정한다.

**Always-on은 대형 LLM을 24시간 실행하는 것이 아니다.** 저전력 감지 → 이벤트 발생 → 필요한 모델 실행의 계층 구조가 적합하다는 제안이다.

### 01.5 권고 아키텍처: 3-Tier Hybrid AI

복잡한 추론은 중앙에서, 반복적이고 실시간성이 중요한 연산은 기기에서 처리.

![3-Tier Hybrid AI](assets/d-npu/hybrid-tier-svg.svg)  
원문 제안 구조. 개인용 환경은 Tier 2를 생략하거나 개인 AI Box로 구성할 수 있다.

#### 실행 흐름

화면·음성·문서 이벤트 감지 → Local Context 추출 → Task Router → 로컬 추론 또는 중앙 AI 요청 → 권한을 확인한 작업 실행 → 결과 검증.

#### 핵심 SW 및 보안

Agent Runtime, 모델 선택 및 Routing, Local RAG, Multi-model Scheduling, 모델 업데이트, 데이터 최소화, 사용자 동의 및 권한 기반 Tool 실행. 민감 화면과 음성의 수집은 선택적으로 활성화하며 저장·삭제 정책을 적용한다.

### 01.6 경제성: 기업 AI 인프라 TCO

중앙 서버의 실제 증설 및 운영비를 줄일 수 있는지 검증.

| 가정 항목 | 3년 기준 |
| --- | --- |
| 대상 직원 | 10,000명 |
| PC당 추가 HW 비용 | 20만 원 |
| PC당 연간 추가 운영비 | 1만 원 |
| On-premise 단독 TCO | 50억 원 |
| 중앙 서버 TCO 절감률 | 60% 가정 |
| Hybrid TCO | 43억 원 |
| 순절감액 / 절감률 | 7억 원 / 14% |
| 손익분기 서버 TCO 절감률 | 46% |

![3년 TCO 비교 · 원문 가정 (억 원)](assets/d-npu/hybrid-tco-svg.svg)  
Hybrid TCO = 50억 × (1−0.60) + 20억 + 3억 = 43억 원. 3억은 추가 운영비. 실제 견적이 아닌 계산 예시.

#### 개인용 비용 예시

추론당 1원, 하루 500회, 로컬 전환 70%, 연간 추가 전력비 1만 원, HW 20만 원 가정 시 연간 순절감 117,750원, 회수기간 약 20.4개월. 정액제 사용자는 직접 비용 절감이 없을 수 있다.

기존 서버 매몰비용, I-NPU 활용, SW 개발·관리비, 전력, 실제 과금 주체를 반영해야 한다. 요청 감소율을 서버 TCO 절감률로 직접 환산하지 않는다.

### 01.7 Discrete NPU 제품 전략

Integrated NPU 및 GPU 대비 추가 구매 이유를 서비스 성능으로 검증.

| 항목 | 독립형 로컬 AI | Hybrid AI 연계형 |
| --- | --- | --- |
| 목표 모델 | 20~30B급 등 | 3~8B 중심 + 필요시 상위 모델 |
| 주요 목표 | 독립 실행 / 정확도 | 실시간성 / 연산 분산 |
| 메모리 | 모델·KV Cache 수용 | 작은 모델 및 동시 구동 최적화 |
| 핵심 지표 | TPS, TTFT, 정확도 | p95 지연, 동시성, Host 점유율, 전력 |
| SW | LLM Runtime | Agent Runtime, Router, Scheduling |

메모리 가격 부담 대응: 8GB 이하 DRAM 또는 System Memory 활용 구조, SRAM Weight Cache, 양자화, Speculative Decoding 등을 검토. 실제 용량·BW는 Active Parameter, KV Cache, Context Length, PCIe 전송, 동시 모델 수로 검증한다.

동일 정확도에서 I-NPU 및 기존 GPU 활용 Baseline 대비 응답 지연·Host 경합을 줄이고 추가 전력·비용을 정당화해야 한다. 20~30B 구동 자체만으로는 충분하지 않다.

Endpoint AI Accelerator — 중앙 AI의 대체재가 아니라 사용자 가까이에서 고부하 AI 서비스를 수행하는 가속기.

### 01.8 검증 로드맵 및 의사결정

| 단계 | 검증 내용 | 판단 기준 |
| --- | --- | --- |
| 1. 응용 발굴 | 개인 PC Agent, Creator, 기업 Multi-Agent | 반복 사용과 지불 의향 |
| 2. Baseline | Cloud / On-premise / I-NPU / GPU | 동일 정확도와 기능 비교 |
| 3. Prototype | 이벤트 기반 Agent 및 동시 모델 실행 | p95 응답, 성공률, 전력, Host 점유 |
| 4. 경제성 | 서버 증설 회피 또는 생산성 개선 | 추가 HW·SW 비용 대비 효과 |
| 5. 고객 검증 | OEM 및 서비스 업체 PoC | 실사용 데이터 기반 채택 판단 |

향후 3년 검토 시나리오: 2026년 Assistant 중심 → 2027년 Hybrid AI 확대 → 2028년 Proactive Agent → 2029년 Multi-Agent 확대. 확정 전망은 아니다.

기업은 On-premise가 보안 기반 로컬 AI 수요를 대체할 수 있고, 개인은 개인화·실시간 지원·반복 연산 절감이 차별화 요인이다. 두 시장 모두 I-NPU로 충분한 기능은 제외하고 고부하 서비스에 집중하는 것이 원문의 권고다.

## PART 02 — AI PC의 GPU와 Discrete NPU 경쟁력 및 사업 전략

Generation과 Understanding의 구분 및 GPU Resource Offloading

### 02.1 이미지·영상 처리에서 GPU가 유리한 이유

이미 고성능 GPU가 있는 PC에서 생성 성능만으로 D-NPU 구매를 유도하기는 어렵다는 원문의 판단.

| 비교 항목 | Discrete GPU | Discrete NPU |
| --- | --- | --- |
| 대규모 병렬 연산 | 매우 유리 | Architecture에 따라 다름 |
| FP16/BF16 연산 | 매우 유리 | 제품에 따라 제한 |
| INT4/INT8 연산 효율 | 우수 | 매우 유리할 수 있음 |
| Memory Capacity | 대용량 확보 가능 | 제품 설계에 따라 제한 |
| Memory BW | 매우 높음 | 제품 설계에 따라 다름 |
| 다양한 모델 지원 | 매우 유리 | Compiler 및 연산자 지원에 의존 |
| Dynamic Shape 대응 | 유리 | 상대적으로 불리 |
| 이미지·영상 처리 SW 생태계 | 매우 우수 | 상대적으로 부족 |
| 영상 Encoding/Decoding | 전용 HW 지원 | 별도 HW 필요 |
| 저전력 AI 추론 | 상대적으로 불리 | 유리할 수 있음 |
| Always-on AI 추론 | 전력 부담 가능 | 유리할 수 있음 |

LLM Decode는 Memory BW가 주요 병목인 경우가 많고, Diffusion 기반 이미지·영상 생성은 Compute, Memory Capacity, Memory BW가 모두 중요하다. 원문은 Windows ML의 GPU/NPU 역할 분담과 NVIDIA RTX의 영상·생성·렌더링 생태계를 근거로 제시한다.

정성 비교 및 원문 주장이다. 개별 제품 성능 및 Microsoft/NVIDIA 관련 설명은 이번 편집에서 독립적으로 재검증하지 않았다.

### 02.2 이미지·영상 관련 세부 응용별 경쟁력

| AI 응용 | GPU | I-NPU | D-NPU | 적합한 HW |
| --- | --- | --- | --- | --- |
| 고해상도 이미지 생성 | ◎ | △ | ○ | GPU |
| Text-to-Video 생성 | ◎ | △ | ○ | GPU |
| 영상 Upscaling | ◎ | ○ | ○ | GPU |
| 영상 Rendering | ◎ | × | × | GPU |
| 영상 Encoding/Decoding | ◎ | △ | △ | GPU / Media Engine |
| 실시간 영상 객체 추적 | ◎ | ○ | ◎ | 응용에 따라 다름 |
| 배경 제거 | ◎ | ◎ | ◎ | I-NPU |
| 실시간 자동 자막 생성 | ◎ | ◎ | ◎ | I-NPU |
| 영상 내용 이해(VLM) | ◎ | ○ | ◎ | GPU / D-NPU |
| 장시간 영상 모니터링 | ○ | ◎ | ◎ | NPU |
| 영상 기반 AI Agent | ◎ | ○ | ◎ | GPU / D-NPU |

◎ 매우 적합 / ○ 적합 / △ 제한적 / × 일반적으로 부적합. 범용 HW 특성에 대한 원문의 정성 평가로 실측 결과가 아니다.

### 02.3 콘텐츠 생성보다 콘텐츠 이해에 집중

| GPU 중심: Content Generation | NPU 차별화 후보: Content Understanding |
| --- | --- |
| 이미지·영상 생성, Rendering, Upscaling, 영상 편집 | 화면 이해, 영상 내용 분석, 사용자 상황 인식, 개인 Context 축적, AI Agent 판단 |
| 높은 Compute 성능 및 Throughput | 지속적인 추론 및 전력 효율 |

영상 제작자가 Premiere Pro를 사용한다면 GPU는 영상 생성·편집·Rendering을 수행하고, NPU는 작업 이해·자료 검색·편집 방향 제안·반복 업무 자동화를 담당하는 가설이다. I-NPU로도 충분하다면 D-NPU는 불필요하다.

### 02.4 GPU Resource Offloading

GPU가 본래 작업을 수행하는 동안 별도의 NPU에서 AI Agent를 구동.

![GPU 중심 시스템 vs. GPU + Discrete NPU](assets/d-npu/gpu-offload-svg.svg)  
자원 분리의 개념도. 블록 크기는 성능 비율이 아니다. 추가 HW 비용과 시스템 전력을 검증해야 한다.

기대 효과: 게임 FPS 저하 최소화, Rendering 성능 유지, GPU VRAM 점유 감소, AI Agent 응답 안정화, GPU 유휴 시 저전력 AI 서비스.

### 02.5 소비전력 관점의 경쟁력

Peak TOPS보다 동일 서비스의 평균 추가 소비전력이 중요하다.

| 가정 항목 | GPU | D-NPU |
| --- | --- | --- |
| AI 추가 평균 전력 | 45 W | 10 W |
| 사용 시간 | 8시간/일 | 8시간/일 |
| 연간 사용량 | 131.4 kWh | 29.2 kWh |
| 전력 단가 | 200원/kWh | 200원/kWh |

![Always-on AI 연간 전력 사용량 · 가정](assets/d-npu/gpu-power-svg.svg)  
동일 AI 서비스 성능을 달성한다는 가정. GPU 전체 TDP가 아닌 AI 작업의 추가 전력 비교.

연간 전기료 약 2만 원 절감만으로 20만~30만 원 D-NPU 구매를 정당화하기는 어렵다. 노트북은 배터리, 발열, Fan Noise, Thermal Budget을 포함해 차별화 가능성을 검토한다.

### 02.6 Discrete NPU의 경쟁 영역 재정의

| 인프라 | 원문의 주요 역할 |
| --- | --- |
| Cloud AI | 고성능 모델 및 복잡한 Reasoning |
| On-premise AI | 기업 기밀정보 및 전사 지식 활용 |
| GPU | 이미지·영상 생성 및 고성능 병렬 연산 |
| Integrated NPU | 저전력 AI, 소형 모델, 기본 Always-on 기능 |
| Discrete NPU | 고성능 Always-on LLM/VLM, 독립 메모리, Multi-Agent 동시 구동, Host 자원 경합 최소화 |

### 02.7 Discrete NPU Killer Application 재평가

원문에서 제시된 상대적 사업 매력도 평가 대상.

| 원문에 나열된 응용 후보 |
| --- |
| Always-on Multi-Agent |
| Autonomous PC Agent |
| Personal Memory + Multimodal AI |
| GPU 작업과 동시 구동하는 AI Agent |
| 오프라인 고성능 LLM |
| 실시간 Gaming AI Coach |
| 기업용 기밀문서 분석 |
| AI 이미지 생성 |
| AI 영상 생성 |
| 일반 AI 챗봇 |
| 배경 제거 및 자동 자막 |

기존 인프라의 대체 가능성, HW 차별화, 전력 효율에 대한 자체 정성 평가. 붙여넣기 과정에서 그래프의 등급과 응용 이름의 대응이 분리되어 개별 등급은 재구성하지 않았다. 시장 조사 결과가 아니다.

### 02.8 Discrete NPU 제품 Spec.에 대한 시사점

이미지·영상 생성을 주력에서 제외한다는 가정하의 원문 기술 우선순위.

| HW 요소 기술 | 개발 우선순위 | 이유 |
| --- | --- | --- |
| INT4/INT8 연산 | 매우 높음 | LLM/VLM 추론 효율 |
| Memory BW | 매우 높음 | Decode TPS 확보 |
| Memory Capacity | 매우 높음 | 다수 모델 상주 |
| SRAM Weight Cache | 높음 | 외부 메모리 접근 절감 |
| Speculative Decoding/MTP | 매우 높음 | 제한된 Memory BW 극복 |
| Multi-model Scheduling | 매우 높음 | Multi-Agent 동시 구동 |
| 저전력 Idle 및 빠른 Wake-up | 매우 높음 | Always-on AI |
| System Memory Offloading | 높음 | Local DRAM 비용 절감 |
| FP16/BF16 대규모 연산 | 중간~높음 | Prefill 및 Vision Encoder |
| Diffusion 전용 최적화 | 낮음~중간 | GPU와 직접 경쟁 회피 |
| Video Codec | 낮음 | 기존 GPU/SoC 활용 |
| LLM/VLM Compiler | 매우 높음 | 모델 호환성 및 성능 확보 |

8GB DRAM 및 NAND Flash 기반 D-NPU, 또는 SRAM과 System Memory를 활용하는 저비용 구조도 후보로 검토한다. DRAM 가격 부담을 고려한 LLM/VLM 및 Agentic AI 특화 구조가 원문의 제안이다.

### 02.9 최종 결론

| 기존 사업 추진 명분 | 한계 | 새로운 추진 방향 |
| --- | --- | --- |
| Cloud AI 대체 | Cloud 모델 성능 우위 | Hybrid AI |
| 기업 기밀정보 보호 | On-premise AI로 해결 | Endpoint AI Agent |
| 이미지·영상 생성 | GPU 경쟁력 우위 | 콘텐츠 및 사용자 상황 이해 |
| 저전력 AI 추론 | I-NPU로 대응 | 고성능·저전력 복합 추론 |
| 대형 LLM 로컬 구동 | DRAM 가격 부담 | 메모리 효율적인 Multi-Agent |

원문은 고성능 Personal AI Agent 전용 가속기를 유망한 포지셔닝으로 제안한다. 다만 Always-on Agentic AI 시장이 아직 충분히 형성되지 않았을 가능성도 고려해야 한다.

| 검증 질문 |
| --- |
| Integrated NPU로는 성능이 부족한가? |
| GPU를 사용하면 기존 응용의 성능이 저하되는가? |
| Cloud 또는 On-premise AI로 처리하기에는 비효율적인가? |
| 사용자가 추가 HW 비용을 지불할 만큼 서비스 가치가 높은가? |

## PART 03 — Personal AI Agent Reference Application & PoC Strategy

기업용·개인용 Discrete NPU 사업 검증 및 PoC 개발 제안

### 03.01 Reference Application의 목적

기능 시연을 넘어, D-NPU가 기존 AI Computing Resource 대비 제공하는 추가 사용자 가치를 검증한다.

비교 대상: Cloud AI · On-premise AI · GPU · Integrated NPU. 기존 시스템에 D-NPU를 추가했을 때 성능, 자원 경합, 실시간성 및 서비스 가치가 개선되는지 확인한다.

| 선정 조건 | 의미 |
| --- | --- |
| Always-on | 사용자 요청 없이도 지속적으로 동작 |
| Multimodal | 화면, 음성, 문서, 영상 등 복합 데이터 이해 |
| Autonomous | 여러 단계의 작업을 판단하고 실행 |
| Multi-task | 여러 AI 모델 및 Agent 동시 구동 |
| Resource Isolation | CPU, GPU, System Memory 자원 경합 최소화 |

### 03.02 기업용 Reference Application

전문 업무 생산성, 반복 분석 및 Host 자원 독립성.

| 응용 | 주요 고객 | 핵심 기능 | 적합성 (정성 평가) |
| --- | --- | --- | --- |
| Engineering Copilot | 개발 엔지니어 | 설계·검증 실시간 지원 | 매우 높음 |
| Autonomous Office Agent | 사무직 | Application 간 업무 자동화 | 높음 |
| Real-time Meeting Advisor | 관리자·엔지니어 | 회의 중 정보 검증 및 대응 | 높음 |
| Personal Knowledge Agent | 연구원·전문직 | 개인 업무 지식 자동 축적 | 높음 |
| Project Monitoring Agent | 프로젝트 관리자 | 일정 및 Risk 상시 분석 | 중간 |
| Intelligent Security Agent | 기업 임직원 | 정보 유출 및 사기 감지 | 낮음~중간 |

REFERENCE 01

#### Always-on Engineering Copilot

반도체 설계 및 검증 엔지니어 전용 AI Agent.

**Demo Scenario**  
EDA / Simulation Tool 사용 → 화면·Source Code·Log 분석 → 실패 및 성능 저하 감지 → 유사 오류·과거 자료 검색 → 수정안 제안 및 승인 후 재검증 → 기술 보고서 작성

**구동 모델**  
LLM 7~14B (기술 분석) · Code LLM (Log 분석) · VLM (화면 이해) · Embedding · Reranker · SLM (Event 분류)

**D-NPU 차별화 가설**  

EDA 및 Simulation에 쓰이는 CPU와 System Memory 영향을 최소화하면서 지속적인 AI 분석. 화면 분석보다 Log 및 Tool API 우선 활용, 필요할 때 VLM 사용.

**예시 응답** · Decode 성능이 이전 검증 대비 15% 감소했습니다. PE Utilization은 유사하지만 Memory Stall Cycle이 증가했습니다. Weight Loading 구간의 병목이 의심됩니다. 추가 검증 항목을 정리했습니다.

REFERENCE 02

#### Autonomous Office Agent

여러 PC Application을 제어하는 자율 업무 수행 AI.

**Demo Scenario**  
최근 3개월 고객 기술 이슈 분석 요청 → Outlook 이메일·첨부파일 검색 → File Explorer / Knowledge DB 검색 → Excel 이슈·수치 정리 → PowerPoint 보고자료 작성 → Review Agent 검증

**구동 모델**  
Main LLM (계획) · VLM (화면 이해) · Embedding (검색) · Review LLM (검증) · SLM (Tool Calling)

**D-NPU 차별화 가설**  

반복 추론의 응답시간 단축 및 기존 PC 작업과 동시 실행. On-premise AI 및 API 기반 자동화와 비교 검증 필요.

Microsoft UFO² Desktop AgentOS의 Windows GUI 및 Native API 활용 구조를 초기 개발에 참고할 수 있다는 제안.

REFERENCE 03

#### Real-time Meeting Advisor

회의록 작성을 넘어 실시간 의사결정을 지원하는 AI.

**Demo Scenario**  
회의 전 과거 협의·예상 질문 정리 → 회의 중 음성 인식·번역 → 자료 검색 및 검증 → 회의 후 회의록·Action Item·대응자료 작성

**구동 모델**  
ASR · Translation Model · LLM · Embedding / Reranker · VLM (공유 화면 분석)

**D-NPU 차별화 가설**  

음성 인식, 번역, 검색, LLM 추론의 동시 구동. 참석자 동의 및 기업 보안 정책 준수 필요.

**예시** · 고객이 128K Context에서 TTFT 30초라고 언급하면 기존 Benchmark를 검색하고 모델 크기, 양자화, Input Sequence Length, Memory BW 및 측정 조건 확인을 제안.

REFERENCE 04

#### Personal Knowledge Agent

직원 개인의 업무 경험과 지식을 지속적으로 축적하는 AI.

**Demo Scenario**  
이메일·기술 문서·회의·개발 업무 → Continuous Context Understanding → Personal Knowledge Database → 개인 업무 지원 및 선제적 지식 제안

**구동 모델**  
VLM · LLM · Embedding · Reranker · SLM

**D-NPU 차별화 가설**  

NAND Flash 기반 Personal Knowledge Storage와 연계 가능. 기본 문서 색인 및 검색만으로는 Integrated NPU 대비 차별화가 어려움.

6개월 업무 이력을 바탕으로 의사결정 이유, 기술 이슈 변경 이력, 검증 결과를 검색하고 관련 지식을 선제적으로 제안.

### 03.03 개인용 Reference Application

개인화, 실시간 코칭 및 기존 GPU 작업과 AI의 동시 실행.

| 응용 | 주요 고객 | 핵심 기능 | 적합성 (정성 평가) |
| --- | --- | --- | --- |
| Personal PC Agent | 일반 PC 사용자 | 복합 업무 자동화 | 높음 |
| Digital Memory Agent | 학생·전문직 | 디지털 기억 관리 | 높음 |
| Real-time AI Tutor | 학생·학습자 | 실시간 교육 | 높음 |
| Gaming AI Coach | Gamer | 게임 상황 이해 및 코칭 | 매우 높음 |
| Creator Management Agent | Creator | 제작 및 운영 관리 | 높음 |
| Personal Secretary | 일반 소비자 | 일정·이메일·예약 | 낮음~중간 |
| Shopping & Finance Agent | 일반 소비자 | 구매 및 소비활동 | 낮음 |

REFERENCE 05

#### Gaming AI Coach

GPU는 게임을 실행하고 Discrete NPU는 AI Coach를 구동.

**Demo Scenario**  
게임 화면 분석 → 상황에 맞는 전략·도움말 제공 → 음성 질의응답 → 게임 종료 후 플레이 분석

**구동 모델**  
VLM · LLM · ASR / TTS

**D-NPU 차별화 가설**  

GPU Rendering 및 VRAM 자원 경합 감소. NVIDIA Project G-Assist를 비교 대상으로 활용할 수 있다는 제안.

게임사 정책을 준수하는 코칭 기능으로 한정. 비교 Benchmark 목표는 아래 표 참조.

REFERENCE 06

#### Real-time Personal AI Tutor

PC 화면과 학습 과정을 이해하는 개인 전담 AI 교사.

**Demo Scenario**  
Python 작성 → Code 작성 과정·화면 이해 → 반복 오류 및 어려운 개념 감지 → 정답 대신 단계별 Hint 음성 제공 → 수정 결과 확인 → 학습 이력 기반 맞춤형 문제 생성

**구동 모델**  
VLM (화면) · LLM / Code LLM (풀이 분석) · ASR · TTS · Embedding (교재·이력 검색)

**D-NPU 차별화 가설**  

VLM, LLM, 음성 인식 및 생성 모델의 동시 구동과 낮은 응답 지연.

REFERENCE 07

#### Digital Memory Agent

사용자의 디지털 활동을 기억하고 필요한 순간에 활용하는 AI.

**Demo Scenario**  
지난달 시청한 SRAM Weight Cache 관련 NPU 영상 검색 요청 → 웹페이지·자막·화면 기록·문서 검색 → 관련 영상·장면 제공 → 현재 기술 자료와 과거 관심사 연결

**구동 모델**  
VLM · OCR · Speech · Embedding · LLM

**D-NPU 차별화 가설**  

256GB NAND Flash를 활용한 Personal AI Memory Module로 발전 가능.

개인정보 기록은 사용자 동의, 암호화, 민감정보 제외, 기록 중지 및 삭제 기능을 기본으로 제공해야 함. 메모리별 역할은 06절 참조.

REFERENCE 08

#### Creator Management Agent

1인 콘텐츠 제작자의 기획부터 운영까지 지원하는 AI.

**Demo Scenario**  
GPU 영상 Rendering → NPU 영상 내용 분석 → 제목·설명·자막 수정안 → Thumbnail 제작 지시 및 게시 계획

**구동 모델**  
LLM · VLM · Speech · Embedding

**D-NPU 차별화 가설**  

이미지·영상 생성 자체가 아니라 제작자의 업무 자동화에 집중하고 GPU 자원 경합을 감소.

GPU와 D-NPU의 Workload 분담 예시는 아래 표 참조.

#### Gaming AI Coach — 비교 Benchmark 목표

| 평가 항목 | 제안 목표 |
| --- | --- |
| AI 구동 시 평균 FPS 감소 | 3% 이하 |
| 1% Low FPS 감소 | 5% 이하 |
| 게임 화면 분석 | 초당 1~3장 |
| AI 음성 응답 시작 | 2초 이내 |
| AI 가속기 평균 전력 | 10W 이하 |

원문 제안 목표이며 실측 데이터가 아니다.

#### Creator Management Agent — Workload 분담

| GPU 담당 | Discrete NPU 담당 |
| --- | --- |
| 이미지 및 영상 생성 | 콘텐츠 기획, 시나리오 분석 |
| 영상 편집 및 Rendering | 영상 내용 이해, 과거 콘텐츠 검색 |
| Upscaling | 제작 과정 관리 |

### 03.04 공개 Reference Framework

공개 프로젝트를 활용해 Agent SW를 확보하고 NPU Backend 이식 가능성을 검토한다.

| 기술 및 제품 | 주요 기능 | 활용 방향 |
| --- | --- | --- |
| Microsoft UFO² | Windows GUI 및 Application 제어 | Office / Engineering Agent |
| OpenAI Computer-Using Agent | 화면 기반 PC 및 Browser 제어 | Agent 실행 구조 참고 |
| NVIDIA Project G-Assist | Local AI 기반 PC 최적화 및 제어 | Gaming Agent 비교 대상 |
| OSWorld | Computer Use 성능 평가 | Task Success Rate 평가 |
| WebArena | Browser 기반 복합 업무 평가 | 업무 수행 능력 평가 |

원문 참고 링크: [Microsoft UFO](https://github.com/microsoft/UFO) · [OpenAI Computer-Using Agent](https://openai.com/index/computer-using-agent/) · [NVIDIA G-Assist](https://www.nvidia.com/en-us/software/nvidia-app/g-assist/)

모든 프로젝트가 D-NPU에서 바로 동작하는 것은 아니다. 모델 호환성, 라이선스, Runtime 이식 및 Tool 지원 여부 확인 필요. 링크 및 제품 현황은 원문을 옮긴 것으로 이번 가공 과정에서 외부 재검증하지 않았다.

### 03.05 Reference Application별 HW 요구사항

초기 설계 목표 예시 — 실제 설계 사양 또는 검증 완료 KPI가 아님.

| Application | Main LLM | VLM | 모델 수 | Decode TPS (tok/s) | DRAM |
| --- | --- | --- | --- | --- | --- |
| Engineering Copilot | 7~14B | 필요시 | 3~5 | 30~50 | 8~16GB |
| Autonomous Office | 7~14B | 필요시 | 2~4 | 40~60 | 8~16GB |
| Meeting Advisor | 3~8B | 선택 | 4~6 | 20~40 | 8GB |
| Personal Knowledge | 3~8B | 필요 | 3~4 | 20~40 | 8GB |
| Gaming AI Coach | 3~8B | 필요 | 3~4 | 30~50 | 8GB |
| Personal AI Tutor | 7~14B | 필요 | 4~5 | 30~50 | 8~16GB |
| Digital Memory | 3~8B | 필요 | 3~5 | 20~40 | 8GB |
| Creator Management | 7~14B | 필요 | 3~5 | 30~50 | 8~16GB |

TPS는 Main LLM Decode 기준. 정확도, 양자화, Context Length 및 동시 구동 조건에 따라 달라진다. 모델 수가 모든 모델의 동시 DRAM 상주를 의미하지 않는다. 원문의 초기 목표를 그대로 수록했으며 메모리 수용 가능성 및 BW는 별도 검증 대상이다.

### 03.06 8GB DRAM + 256GB NAND Architecture

원문에서 제안한 제품 구성 후보. NAND는 모델 저장 및 장기 기억용이며 매 Token의 Weight 읽기용이 아니다.

![REFERENCE ARCHITECTURE  /  제안 구성](assets/d-npu/architecture-svg.svg)  
원문 계층 구성을 시각화. 연결선은 개념적 관계이며 실제 Bus Topology 및 데이터 경로는 확정되지 않았다.

| 메모리 | 활용 목적 |
| --- | --- |
| SRAM | 실시간 AI 연산 및 Weight Cache |
| DRAM | LLM, VLM, KV Cache |
| NAND Flash | 개인 장기 기억 및 추가 AI 모델 |
| System Memory | 대용량 데이터 및 Host Application 연계 |

**핵심 요소 기술:** Multi-model Scheduling · Speculative Decoding · Model Switching · Weight Compression · SRAM Cache · 저전력 관리.

### 03.07 Reference Application 정성 평가 및 우선 후보

원문의 사업 매력도와 3가지 우선 개발 후보를 구분하여 표시.

![원문 자체 정성 평가 / 100점 만점](assets/d-npu/score-svg.svg)  
차별화 가능성, 고객 가치, 실시간성 및 Demo 효과 기준의 자체 평가. 실제 시장 규모와 구매 의향은 반영하지 않았으며 독립적인 시장 조사 결과가 아니다.

#### 원문 우선 개발 후보 3가지

REFERENCE A

#### Gaming AI Coach

게임 FPS 유지, 실시간 VLM+LLM, GPU VRAM 경합 최소화

**주요 고객** · Gaming PC OEM

REFERENCE B

#### Engineering Copilot

실시간 기술 업무 지원, CPU/System Memory 경합 최소화, Hybrid 동작

**주요 고객** · Enterprise PC / Workstation OEM

REFERENCE C

#### Personal Memory & PC Agent

Always-on Multimodal AI, 다수 모델 동시 구동, DRAM/NAND 개인 지식 축적, 복합 업무 수행

**주요 고객** · 일반 AI PC OEM

### 03.08 고객 설득을 위한 PoC Benchmark

기존 AI Resource와 D-NPU 추가 구성의 동일 서비스 품질 비교.

| Test Configuration (원문) | 구성 |
| --- | --- |
| Config A | Cloud 또는 On-premise AI + CPU |
| Config B | Integrated NPU + CPU |
| Config C | Discrete GPU + CPU |
| Config D | Discrete NPU + 기존 PC HW |

위 Config A~D는 그룹장님 자료의 PoC 비교 구성 명칭이며 별도로 논의 중인 Type A~E 시스템 분류와는 다른 체계다.

| 평가 항목 | Engineering | Gaming | Personal Agent |
| --- | --- | --- | --- |
| Task Completion Time | 핵심 | 일반 | 핵심 |
| Task Success Rate | 핵심 | 일반 | 핵심 |
| GPU FPS 유지 | 부차 | 핵심 | 일반 |
| Host CPU 점유율 | 핵심 | 일반 | 핵심 |
| System Memory 사용량 | 핵심 | 일반 | 핵심 |
| Multi-model 성능 | 핵심 | 핵심 | 핵심 |
| P95 Response Latency | 일반 | 핵심 | 핵심 |
| 평균 소비전력 | 일반 | 핵심 | 핵심 |
| 서버 Offload 효과 | 핵심 | 부차 | 일반 |

#### Gaming AI Coach — PoC 목표 예시

![가상 예시 · 실측값 아님](assets/d-npu/gaming-svg.svg)  
D-NPU의 FPS 감소는 가상 예시 기준 2.5% (120→117). GPU 대비 기존 Application 성능 유지, I-NPU 대비 AI 서비스 성능 향상, Cloud 없이 개인화된 서비스 지속 가능성을 확인하는 목적.

모든 값은 가상 데이터다. 동일 모델, 정확도, Context Length, 화면 분석 빈도 및 시스템 전력 조건에서 검증해야 한다.

### 03.09 Reference Application 개발 로드맵

제안 일정이며 개발 인력과 기존 Runtime 완성도에 따라 달라진다.

| 단계 | 기간 | 주요 개발 내용 |
| --- | --- | --- |
| Phase 1. SW Reference 확보 | 0~3개월 | 공개 Framework 활용, LLM/VLM 선정, GPU Baseline 확보, 대표 시나리오 구현 |
| Phase 2. NPU PoC | 3~6개월 | Runtime 이식, Multi-model 구동, GPU 및 I-NPU 대비 성능·전력 비교 |
| Phase 3. OEM Demo | 6~9개월 | Gaming/Enterprise PC 최적화, OEM 공동 평가, 요구사항 확인 |
| Phase 4. Productization | 9~12개월 | Agent SDK, Application 연동, 메모리 최적화, 보안 및 안정성 검증 |

### 03.10 최종 제안

원문이 제안한 세 가지 Reference Application의 검증 목적.

| Reference | 고객에게 입증할 가치 | 주요 경쟁 대상 |
| --- | --- | --- |
| Gaming AI Coach | 기존 PC 성능을 저하시키지 않는 AI | GPU |
| Engineering Copilot | 전문 업무 생산성 및 Host 자원 독립성 | On-premise AI |
| Personal Memory & PC Agent | 고성능 Always-on 개인화 AI | Integrated NPU / Cloud AI |

Gaming AI Coach는 HW 차별성, Engineering Copilot은 기업 고객의 구매 명분, Personal Memory & PC Agent는 장기적인 메모리 사업 확대 가능성을 검증한다. 공통 LLM, VLM, Speech, Embedding 및 Multi-model Runtime을 Personal AI Agent SDK로 통합하면 개별 응용 개발 비용을 줄일 수 있다는 제안이다.

TOPS와 TPS만이 아니라, D-NPU를 탑재했을 때 기존 PC에서 원활하게 제공하지 못했던 AI 서비스가 가능해지는지를 실제 Demo로 입증한다.

본 문서는 그룹장님 제공 자료의 추가 부분을 가독성 중심으로 재편집한 것이다. 원문에 제시된 후보 우선순위, HW 사양, Benchmark 및 일정은 검토 가설로 유지했으며 본 가공 과정에서 외부 조사나 신규 시장성 판단을 수행하지 않았다.

출처: 제공 텍스트(2026.12.04) — 「Hybrid AI와 Discrete NPU 사업 전략」 1–8쪽, 「AI PC의 GPU와 Discrete NPU 경쟁력 및 사업 전략」 1–6쪽, 「Personal AI Agent Reference Application & PoC Strategy」 1–9쪽. 원문 기반 재편집 · 외부 자료 검증 미실시.