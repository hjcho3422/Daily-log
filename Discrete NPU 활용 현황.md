HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
Hybrid AI와 Discrete NPU 사업 전략
Cloud AI가 존재하는 상황에서 로컬 AI가 필요한 이유와 기업·개인 시장의 차별화 방향
Cloud · On-premise · On-device AI 01 / 08
핵심 결론: On-device AI의 필요성과 Discrete NPU의 필요성은 동일하지 않다. 중앙 AI와
Integrated NPU로 해결할 수 없는 서비스가 사업의 출발점이다.
Executive Summary
Cloud AI는 대형 모델과 복잡한 추론에 강하고, On-premise AI는 기업 기밀정보와 전사 지식을 중앙에서 관리하
는 데 유리하다. On-device AI는 실시간 데이터 처리, 오프라인 동작, 지속적인 개인 Context 활용에 강점이 있다.
기업이 On-premise AI를 도입하면 보안만을 근거로 한 로컬 AI의 가치는 감소한다. 반면 개인용 시장은 중앙 전용
서버가 일반적이지 않아 로컬 AI가 반복적인 업무와 개인화 서비스를 담당할 가능성이 있다.
사업 추진의 세 가지 전환
기존 접근 권고 방향
Cloud 대체 Cloud·On-premise와 연계하는 Hybrid AI
대형 LLM 로컬 구동 Always-on Agent 및 Multimodal 서비스
TOPS 중심 차별화 사용자 체감 성능, Host 자원 절감, TCO 검증
본 보고서는 대화에서 논의한 내용을 통합한 전략 검토 자료이다. 시장 전망과 경제성 수치는 실측이나 외부 시장 조
사 결과가 아닌 가정 및 정성적 평가이다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
세 가지 AI 배치 방식의 비교
AI의 실행 위치는 보안뿐 아니라 비용, 응답성, 관리 및 데이터 접근 요구에 따라 결정된다.
Cloud · On-premise · On-device AI 02 / 08
항목 Cloud AI On-premise AI On-device AI
모델 규모 대형 모델 유리 서버 규모에 의존 기기 자원 제약
기밀정보 계약·정책 의존 중앙 보안 관리 로컬 처리 가능
응답 지연 외부망 의존 사내망·부하 의존 로컬 처리 유리
Always-on 반복 호출 비용 서버 자원 부담 저전력 처리 유리
전사 지식 연동 필요 통합 관리 유리 접근 범위 제한
오프라인 일반적으로 불가 사내망 필요 가능
경제성 사용량 기반 공유 및 증설 기기별 추가 투자
운영 관리 서비스 제공자 중심 중앙 관리 유리 분산 관리 부담
On-premise가 존재할 때의 변화
문서 요약, 사내 RAG, 기밀정보 분석, Code 생성은 중앙 서버가 충분한 성능을 제공한다면 별도의 고성능 로컬 가
속기를 요구하지 않을 수 있다. 로컬 저장 자체도 암호화, 접근통제 및 업데이트 정책 없이는 보안을 보장하지 않는다.
로컬 AI의 잔존 가치는 실시간성, 오프라인 연속성, 데이터 최소 전송 및 반복 추론의 분산 처리에서
발생한다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
기업용 Always-on AI의 기회
보안 중심의 도입 명분에서 실시간 업무 지원 및 중앙 서버 부하 절감으로 전환
Cloud · On-premise · On-device AI 03 / 08
응용 중앙 AI 대체 가능성 Discrete NPU 잠재력
사내 챗봇 / RAG / 문서 요약 높음 낮음
개인 업무 이력 검색 높음 낮음~중간
실시간 화면 이해 / 회의 지원 중간~높음 중간
Autonomous PC Agent 중간 중간~높음
Always-on Multi-Agent 중간 높음(조건부)
오프라인 전문 업무 낮음 높음(조건부)
서버 부하 예시
직원 1만 명, 인당 일일 추론 50회에서 1,000회로 증가하면 일일 요청은 50만 회에서 1,000만 회로 증가한다. 요청
당 1,200 Token을 가정하면 6억에서 120억 Token으로 증가한다. 80% 요청을 로컬로 전환하면 중앙 요청은
200만 회가 된다.
Multimodal 데이터 예시
PC 1만 대에서 초당 1장, 장당 100KB의 화면 이미지를 전송하면 총 8Gbps, 8시간 동안 28.8TB가 발생한다. 로컬
변화 감지와 의미 추출은 전송량과 서버 분석량을 줄일 수 있다.
수치는 모든 직원이 동시에 동작하는 가상 시나리오이다. 실제 절감량은 이벤트 기반 샘플링, Batching, 모델 연산
량 및 동시 사용률에 따라 달라진다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
개인용 Always-on AI: 핵심 응용
사용자가 직접 질문하지 않아도 필요한 순간에 지원하는 개인 AI
Cloud · On-premise · On-device AI 04 / 08
응용 Always-on 서비스 예시 Discrete NPU 잠재력
Personal Memory 문서·화면·대화에서 필요한 정보를 기억하고 검색 중간
Autonomous PC Agent 작업 상태 인식, 반복 업무 자동화, 결과 검증 중간~높음
AI Tutor 학습 화면과 음성을 이해하고 오류 발생 시 지도 중간
Gaming Assistant 게임 화면 분석 및 실시간 전략 코칭 중간~높음
Content Creator 편집 화면 분석, 실시간 자막·객체 추적·생성 보조 높음(조건부)
Personal Security 피싱·사기 메시지 및 위험 상황 감지 낮음
AI Companion / Smart
Home
음성 및 상황 이해, 개인화된 알림·기기 제어 낮음~중간
개인용 시장에서 중요한 조건
개인은 기업용 전용 서버가 일반적이지 않으므로 반복적인 Cloud 호출을 줄이고 오프라인에서도 일관된 경험을 제
공하는 가치가 있다. 다만 구독형 Cloud 서비스의 가격, 실제 사용 빈도, 배터리 영향 및 추가 HW 구매 의향이 사업
성을 결정한다.
Always-on은 대형 LLM을 24시간 실행하는 것이 아니다. 저전력 감지 → 이벤트 발생 → 필요한 모
델 실행의 계층 구조가 적합하다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
권고 아키텍처: 3-Tier Hybrid AI
복잡한 추론은 중앙에서, 반복적이고 실시간성이 중요한 연산은 기기에서 처리
Cloud · On-premise · On-device AI 05 / 08
Tier 3 / Public Cloud AI 외부 공개 정보, Frontier Model, 고난도 추론
Tier 2 / Enterprise On-premise AI 기업 전문 지식, Enterprise RAG, 중앙 대형 LLM
Tier 1 / On-device AI Integrated NPU: 저전력 감지 및 SLM / Discrete NPU: 고부하
LLM·VLM 및 동시 모델
실행 흐름
화면·음성·문서 이벤트 감지 → Local Context 추출 → Task Router → 로컬 추론 또는 중앙 AI 요청 → 권한을 확
인한 작업 실행 → 결과 검증. 개인용 환경에서는 Tier 2를 생략하거나 개인 AI Box로 구성할 수 있다.
핵심 SW 및 보안
Agent Runtime, 모델 선택 및 Routing, Local RAG, Multi-model Scheduling, 모델 업데이트, 데이터 최소화,
사용자 동의 및 권한 기반 Tool 실행이 중요하다. 민감한 화면과 음성의 상시 수집은 선택적으로 활성화하고 저장·
삭제 정책을 적용해야 한다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
경제성: 기업 AI 인프라 TCO
Discrete NPU가 중앙 서버의 실제 증설 및 운영비를 줄일 수 있는지 검증
Cloud · On-premise · On-device AI 06 / 08
가정 항목 3년 기준
대상 직원 10,000명
PC당 추가 HW 비용 20만 원
PC당 연간 추가 운영비 1만 원
On-premise 단독 TCO 50억 원
중앙 서버 TCO 절감률 60% 가정
Hybrid TCO 43억 원
순절감액 / 절감률 7억 원 / 14%
손익분기 서버 TCO 절감률 46%
계산
Hybrid TCO = 50억 × (1 - 0.60) + 20억 + 3억 = 43억 원. 손익분기 절감률 = (20억 + 3억) / 50억 = 46%.
개인용 비용 예시
추론당 1원, 하루 500회, 로컬 전환 70%, 연간 추가 전력비 1만 원, HW 20만 원 가정 시 연간 순절감 117,750원,
회수기간 약 20.4개월이다. 정액제 사용자에게는 직접적인 비용 절감이 발생하지 않을 수 있다.
기존 서버 매몰비용, Integrated NPU 활용, 추가 SW 개발 및 관리비, 전력, 실제 과금 주체를 반영해야 한다. 요청
감소율을 서버 TCO 절감률로 직접 환산해서는 안 된다.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
Discrete NPU 제품 전략
Integrated NPU 및 GPU 대비 추가 구매 이유를 서비스 성능으로 검증
Cloud · On-premise · On-device AI 07 / 08
항목 독립형 로컬 AI Hybrid AI 연계형
목표 모델 20~30B급 등 3~8B 중심 + 필요시 상위 모델
주요 목표 독립 실행 / 정확도 실시간성 / 연산 분산
메모리 모델·KV Cache 수용 작은 모델 및 동시 구동 최적화
핵심 지표 TPS, TTFT, 정확도 p95 지연, 동시성, Host 점유율, 전력
SW LLM Runtime Agent Runtime, Router, Scheduling
메모리 가격 부담 대응
8GB 이하 DRAM 또는 System Memory 활용 구조, SRAM Weight Cache, 양자화, Speculative Decoding 등
을 검토한다. 실제 용량과 BW는 모델의 Active Parameter, KV Cache, Context Length, PCIe 전송 및 동시 모
델 수로 검증한다.
제품 채택의 필수 조건
Integrated NPU와 기존 GPU를 활용한 기준 시스템 대비, 동일 정확도에서 응답 지연과 Host 자원 경합을 줄이고
추가 전력 및 비용을 정당화해야 한다. 20~30B 모델을 구동한다는 사실만으로는 충분하지 않다.
제품 포지셔닝: Endpoint AI Accelerator. 중앙 AI의 대체재가 아니라 사용자 가까이에서 고부하
AI 서비스를 수행하는 가속기.
HYBRID AI / STRATEGY BRIEF 2026.12.04 | 검토용
검증 로드맵 및 의사결정
HW Spec. 확정에 앞서 실제 사용자 서비스와 경제성을 검증
Cloud · On-premise · On-device AI 08 / 08
단계 검증 내용 판단 기준
1. 응용 발굴 개인 PC Agent, Creator, 기업 Multi-Agent 반복 사용과 지불 의향
2. Baseline Cloud / On-premise / Integrated NPU / GPU 동일 정확도와 기능 비교
3. Prototype 이벤트 기반 Agent 및 동시 모델 실행 p95 응답, 성공률, 전력, Host 점유
4. 경제성 서버 증설 회피 또는 생산성 개선 추가 HW·SW 비용 대비 효과
5. 고객 검증 OEM 및 서비스 업체 PoC 실사용 데이터 기반 채택 판단
향후 3년 시나리오
2026년 Assistant 중심 → 2027년 Hybrid AI 확대 → 2028년 Proactive Agent → 2029년 Multi-Agent 확대
를 하나의 검토 시나리오로 설정한다. 이는 확정된 시장 예측이 아니며 실제 수요와 기술 발전에 따라 달라질 수 있다.
최종 판단
기업용 시장에서는 On-premise AI가 보안 기반 로컬 AI 수요를 대체할 수 있다. 개인용 시장에서는 개인화, 실시간
지원 및 반복 연산 절감이 차별화 요인이다. 두 시장 모두 Integrated NPU로 충분한 기능은 제외하고 고부하 서비
스에 집중하는 것이 합리적이다.
자료 범위: 앞선 대화의 기술·사업 분석을 재구성했다. 외부 시장 데이터, 업체별 최신 제품 현황 및 실제 고객 수요는
별도로 검증하지 않았다. 모든 비용 예시는 설명용 가정이다.


AI PC의 GPU와 Discrete NPU
경쟁력 및 사업 전략
네. 이미지·영상 생성 및 편집 자체가 목적이라면 Discrete NPU보다 GPU가 더 경쟁력 있다고 판단합니다.
특히 AI PC에 이미 고성능 GPU가 탑재되어 있다면 이미지·영상 처리 성능을 높이기 위해 별도의 Discrete NPU를 추
가 구매할 가능성은 높지 않습니다.
앞서 말씀드린 개인용 Always-on AI 응용 중에서도 이미지·영상 처리 분야는 GPU와의 경쟁 관계를 고려하여 사업성
을 다시 평가할 필요가 있습니다.
1. 이미지·영상 처리에서 GPU가 유리한 이유
비교 항목 Discrete GPU Discrete NPU
대규모 병렬 연산 매우 유리 Architecture에 따라 다름
FP16/BF16 연산 매우 유리 제품에 따라 제한
INT4/INT8 연산 효율 우수 매우 유리할 수 있음
Memory Capacity 대용량 확보 가능 제품 설계에 따라 제한
Memory BW 매우 높음 제품 설계에 따라 다름
다양한 모델 지원 매우 유리 Compiler 및 연산자 지원에 의존
Dynamic Shape 대응 유리 상대적으로 불리
이미지·영상 처리 SW 생태계 매우 우수 상대적으로 부족
영상 Encoding/Decoding 전용 HW 지원 별도 HW 필요
저전력 AI 추론 상대적으로 불리 유리할 수 있음
Always-on AI 추론 전력 부담 가능 유리할 수 있음
특히 이미지·영상 생성 모델은 LLM의 Decode 연산과 달리 대규모 병렬 연산을 반복적으로 수행하는 특성이 있습니
다.
LLM Decode에서는 Memory BW가 주요 병목이 되는 경우가 많지만, Diffusion 기반 이미지·영상 생성에서는
Compute 성능, Memory Capacity, Memory BW가 모두 중요합니다.
따라서 GPU가 이미 탑재된 PC에서 Discrete NPU가 이미지·영상 생성 성능만으로 경쟁하기는 어렵습니다.
실제로 Microsoft도 Windows ML에서 GPU와 NPU의 역할을 다음과 같이 구분하고 있습니다.
GPU: 이미지·영상·Generative AI 등 높은 Throughput이 필요한 응용
NPU: 전력 효율이 중요하고 지속적인 On-device 추론이 필요한 응용
NVIDIA 역시 RTX GPU를 중심으로 영상 편집, AI 이미지 생성, Upscaling, 3D Rendering, 영상 Encoding 등을 통
합 지원하고 있습니다.
•
•
AI PC | GPU vs. Discrete NPU 1
2. 이미지·영상 관련 세부 응용별 경쟁력
AI 응용 GPU Integrated NPU Discrete NPU 적합한 HW
고해상도 이미지 생성 ◎ △ ○ GPU
Text-to-Video 생성 ◎ △ ○ GPU
영상 Upscaling ◎ ○ ○ GPU
영상 Rendering ◎ × × GPU
영상 Encoding/Decoding ◎ △ △ GPU/Media Engine
실시간 영상 객체 추적 ◎ ○ ◎ 응용에 따라 다름
배경 제거 ◎ ◎ ◎ Integrated NPU
실시간 자동 자막 생성 ◎ ◎ ◎ Integrated NPU
영상 내용 이해(VLM) ◎ ○ ◎ GPU/Discrete NPU
장시간 영상 모니터링 ○ ◎ ◎ NPU
영상 기반 AI Agent ◎ ○ ◎ GPU/Discrete NPU
◎ 매우 적합 / ○ 적합 / △ 제한적 / × 일반적으로 부적합. 범용적인 HW 특성에 따른 정성적 비교이며 개별 제품의
실측 결과는 아닙니다.
여기서 주목해야 할 것은 영상 생성(Generation)과 영상 이해(Understanding)는 서로 다른 AI 응용이라는 점입니
다.
3. Discrete NPU는 콘텐츠 생성보다 콘텐츠 이해에 집중
GPU 중심 응용 NPU 차별화 후보 응용
Content Generation Content Understanding
이미지 생성, 영상 생성, Rendering, Upscaling, 영
상 편집
화면 이해, 영상 내용 분석, 사용자 상황 인식, 개인 Context 축적, AI
Agent 판단
높은 Compute 성능 및 Throughput 중심 지속적인 추론 및 전력 효율 중심
예를 들어 영상 제작자가 Adobe Premiere Pro를 사용한다고 가정하겠습니다.
GPU는 영상을 생성하고 편집하며 Rendering을 수행합니다. 반면 NPU는 제작자가 어떤 작업을 하고 있는지를 이해
하고, 필요한 영상 자료를 검색하고, 편집 방향을 제안하며 반복적인 작업을 자동화합니다.
이러한 역할 분담이라면 GPU와 Discrete NPU가 경쟁하기보다 상호 보완적으로 동작할 수 있습니다.
다만 이러한 AI Assistant 기능도 Integrated NPU로 충분히 구현할 수 있다면 Discrete NPU가 필요하지 않습니다.
AI PC | GPU vs. Discrete NPU 2
4. GPU가 탑재된 AI PC에서 Discrete NPU의 존재 가치
GPU Resource Offloading
GPU가 본래의 작업을 수행하는 동안 별도의 NPU에서 AI Agent를 구동하는 방식입니다.
기존 GPU 중심 AI PC
Gaming / Rendering
GPU Main Workload
AI Agent
자원 경합
↓
GPU + Discrete NPU AI PC
GPU
Gaming / Rendering
Image / Video Generation
Discrete NPU
LLM / VLM
Personal AI Agent
GPU와 NPU의 독립적인 연산 및 메모리 자원 활용 구조
이 구조의 주요 장점은 다음과 같습니다.
게임 FPS 저하 최소화
영상 Rendering 성능 유지
GPU VRAM 점유율 감소
AI Agent의 안정적인 응답 속도 확보
GPU가 유휴 상태일 때 저전력 AI 서비스 제공
그러나 Discrete NPU의 전력 소모와 가격을 추가로 부담해야 하므로 실제 시스템 수준에서 얻는 효과를 검증해야 합
니다.
5. 소비전력 관점의 경쟁력
Always-on AI에서는 Peak TOPS보다 동일한 AI 서비스를 제공하는 데 필요한 평균 소비전력이 더 중요합니다.
다음은 동일한 AI Agent 서비스를 구동한다고 가정한 비교 예시입니다.
Always-on AI 연간 전력 사용량 비교
동일한 AI 서비스 성능을 달성한다는 가정
항목 기본 설정값
GPU 추가 평균 소비전력 45 W
Discrete NPU 평균 소비전력 10 W
하루 AI 사용 시간 8시간
•
•
•
•
•
AI PC | GPU vs. Discrete NPU 3
131.4 kWh/년
29.2 kWh/년
높음
높음
항목 기본 설정값
전력 단가 200원/kWh
GPU
Discrete NPU
연간 전력 비용 절감액 AI 연산 전력 절감률
20,440원 77.8%
실측 데이터가 아닌 시뮬레이션입니다. GPU 전체 TDP가 아니라 AI 작업으로 인해 추가되는 소비전력을 기준으로 비
교해야 합니다.
기본 조건에서 GPU 대비 약 78%의 AI 연산 전력을 절감하더라도 연간 전기료 절감액은 약 2만 원에 불과합니다.
따라서 개인용 데스크톱 PC에서는 전기료 절감만으로 20만~30만 원의 Discrete NPU 구매를 정당화하기 어렵습니
다.
노트북에서는 배터리 사용 시간, 발열, Fan Noise, Thermal Budget 감소 효과까지 포함할 수 있으므로 상대적으로
차별화 가능성이 높습니다.
6. Discrete NPU의 경쟁 영역을 다시 정의할 필요
지금까지 논의한 Cloud AI, On-premise AI, GPU, Integrated NPU를 모두 고려하면 Discrete NPU가 경쟁해야 할
영역은 상당히 좁아집니다.
인프라 주요 역할
Cloud AI 고성능 모델 및 복잡한 Reasoning
On-premise AI 기업 기밀정보 및 전사 지식 활용
GPU 이미지·영상 생성 및 고성능 병렬 연산
Integrated NPU 저전력 AI, 소형 모델, 기본 Always-on 기능
Discrete NPU 고성능 Always-on LLM/VLM, 독립 메모리, Multi-Agent 동시 구동, Host 자원 경합 최소화
이러한 경쟁 구도를 고려하여 Discrete NPU의 유망 응용 순위를 다시 평가하겠습니다.
7. Discrete NPU Killer Application 재평가
상대적 사업 매력도 (경쟁 인프라를 모두 고려)
Always-on Multi-Agent
Autonomous PC Agent
AI PC | GPU vs. Discrete NPU 4
높음
중상
중상
중상
중간
낮음
낮음
낮음
낮음
Personal Memory + Multimodal AI
GPU 작업과 동시 구동하는 AI Agent
오프라인 고성능 LLM
실시간 Gaming AI Coach
기업용 기밀문서 분석
AI 이미지 생성
AI 영상 생성
일반 AI 챗봇
배경 제거 및 자동 자막
기존 인프라의 대체 가능성, HW 차별화, 전력 효율 등을 고려한 자체 정성 평가이며 시장 조사 결과는 아닙니다.
8. Discrete NPU 제품 Spec.에 대한 시사점
이미지·영상 생성을 주력 응용에서 제외한다면 Discrete NPU의 Architecture도 GPU와 차별화된 방향으로 설계할
수 있습니다.
HW 요소 기술 개발 우선순위 이유
INT4/INT8 연산 매우 높음 LLM/VLM 추론 효율
Memory BW 매우 높음 Decode TPS 확보
Memory Capacity 매우 높음 다수 모델 상주
SRAM Weight Cache 높음 외부 메모리 접근 절감
Speculative Decoding/MTP 매우 높음 제한된 Memory BW 극복
Multi-model Scheduling 매우 높음 Multi-Agent 동시 구동
저전력 Idle 및 빠른 Wake-up 매우 높음 Always-on AI
System Memory Offloading 높음 Local DRAM 비용 절감
FP16/BF16 대규모 연산 중간~높음 Prefill 및 Vision Encoder
Diffusion 전용 최적화 낮음~중간 GPU와 직접 경쟁 회피
Video Codec 낮음 기존 GPU/SoC 활용
LLM/VLM Compiler 매우 높음 모델 호환성 및 성능 확보
AI PC | GPU vs. Discrete NPU 5
기존에 검토하셨던 8GB DRAM 및 NAND Flash 기반 Discrete NPU나 SRAM과 System Memory를 활용하는 저비
용 구조도 이러한 방향에서 검토하는 것이 좋겠습니다.
특히 DRAM 가격이 높은 상황에서는 GPU와 유사한 범용 AI 가속기를 개발하기보다, LLM/VLM 및 Agentic AI에 특화
된 구조를 통해 가격과 전력 경쟁력을 확보하는 것이 중요합니다.
9. 최종 결론
지금까지의 논의를 종합하면 Discrete NPU의 사업 추진 명분을 다음과 같이 수정할 필요가 있습니다.
기존 사업 추진 명분 한계 새로운 추진 방향
Cloud AI 대체 Cloud 모델 성능 우위 Hybrid AI
기업 기밀정보 보호 On-premise AI로 해결 Endpoint AI Agent
이미지·영상 생성 GPU 경쟁력 우위 콘텐츠 및 사용자 상황 이해
저전력 AI 추론 Integrated NPU로 대응 고성능·저전력 복합 추론
대형 LLM 로컬 구동 DRAM 가격 부담 메모리 효율적인 Multi-Agent
Discrete NPU의 가장 유망한 포지셔닝은 이미지·영상 생성 가속기가 아니라 고성능 Personal AI Agent 전용 가속
기라고 생각합니다.
다만 Always-on Agentic AI 시장 자체가 아직 충분한 규모로 형성되지 않았을 가능성도 고려해야 합니다. 따라서 향
후 제품 개발에서는 TOPS나 LLM TPS를 먼저 결정하기보다 다음 네 가지를 검증하는 것이 중요합니다.
Integrated NPU로는 성능이 부족한가?
GPU를 사용하면 기존 응용의 성능이 저하되는가?
Cloud 또는 On-premise AI로 처리하기에는 비효율적인가?
사용자가 추가 HW 비용을 지불할 만큼 서비스 가치가 높은가?
이 네 가지 조건을 동시에 만족하는 응용이야말로 Discrete NPU의 진정한 Killer Application이라고 판단합니다.
1.
2.
3.
4.
AI PC | GPU vs. Discrete NPU 6

Personal AI Agent | Reference Application & PoC Strategy 1
TECHNOLOGY & BUSINESS STRATEGY | 2026.12
Personal AI Agent Reference Application
기업용·개인용 Discrete NPU 사업 검증 및 PoC 개발 제안
Reference Application의 목적은 단순한 AI 기능 시연이 아니라 Cloud AI, On-premise AI, GPU,
Integrated NPU 대비 Discrete NPU를 추가했을 때 발생하는 사용자 가치를 입증하는 것이다.
선정 조건 의미
Always-on 사용자 요청 없이도 지속적으로 동작
Multimodal 화면, 음성, 문서, 영상 등 복합 데이터 이해
Autonomous 여러 단계의 작업을 판단하고 실행
Multi-task 여러 AI 모델 및 Agent 동시 구동
Resource Isolation CPU, GPU, System Memory 자원 경합 최소화
1. 기업용 Reference Application
응용 주요 고객 핵심 기능 적합성
Engineering Copilot 개발 엔지니어 설계·검증 실시간 지원 매우 높음
Autonomous Office Agent 사무직 Application 간 업무 자동화 높음
Real-time Meeting Advisor 관리자·엔지니어 회의 중 정보 검증 및 대응 높음
Personal Knowledge Agent 연구원·전문직 개인 업무 지식 자동 축적 높음
Project Monitoring Agent 프로젝트 관리자 일정 및 Risk 상시 분석 중간
Intelligent Security Agent 기업 임직원 정보 유출 및 사기 감지 낮음~중간
이 보고서는 개발 후보 및 정성적 평가를 정리한 것으로, 상용 제품 목록이나 실측 성능 자료가 아니다.
Personal AI Agent | Reference Application & PoC Strategy 2
2. 기업용 Reference Application 상세
Reference 1. Always-on Engineering Copilot
반도체 설계 및 검증 엔지니어 전용 AI Agent.
Demo Scenario: EDA/Simulation Tool 사용 → 화면·Source Code·Log 분석 → 실패 및 성능 저하 감지
→ 유사 오류 및 과거 자료 검색 → 수정 방안 제안 및 승인 후 재검증 → 기술 보고서 작성.
구동 모델: LLM 7~14B(기술 분석), Code LLM(Log 분석), VLM(화면 이해), Embedding, Reranker,
SLM(Event 분류).
Discrete NPU 차별화: EDA 및 Simulation에 사용되는 CPU와 System Memory 자원 영향을 최소화하면서
지속적으로 AI 분석. 화면 분석보다 Log 및 Tool API를 우선 활용하고 필요한 경우 VLM을 사용한다.
예시: Decode 성능이 이전 검증 대비 15% 감소했습니다. PE Utilization은 유사하지만 Memory Stall Cycle이 증가했습니다.
Weight Loading 구간의 병목이 의심됩니다. 추가 검증 항목을 정리했습니다.
Reference 2. Autonomous Office Agent
여러 PC Application을 제어하는 자율 업무 수행 AI.
Demo Scenario: 최근 3개월 고객 기술 이슈 분석 요청 → Outlook 이메일·첨부파일 검색 → File
Explorer/Knowledge DB 자료 검색 → Excel 이슈 및 수치 정리 → PowerPoint 보고자료 작성 → Review
Agent 검증.
구동 모델: Main LLM(계획), VLM(화면 이해), Embedding(검색), Review LLM(검증), SLM(Tool
Calling).
Discrete NPU 차별화: 반복 추론의 응답시간 단축과 기존 PC 작업 동시 실행. On-premise AI 및 API 기반 자
동화와 비교 검증 필요.
Microsoft UFO² Desktop AgentOS의 Windows GUI 및 Native API 활용 구조를 초기 개발에 참고할 수 있다.
Personal AI Agent | Reference Application & PoC Strategy 3
2. 기업용 Reference Application 상세 (계속)
Reference 3. Real-time Meeting Advisor
회의록 작성을 넘어 실시간 의사결정을 지원하는 AI.
Demo Scenario: 회의 전 과거 협의 및 예상 질문 정리 → 회의 중 음성 인식, 번역, 자료 검색 및 검증 → 회의 후
회의록, Action Item, 대응자료 작성.
구동 모델: ASR, Translation Model, LLM, Embedding/Reranker, VLM(공유 화면 분석).
Discrete NPU 차별화: 음성 인식, 번역, 검색, LLM 추론 동시 구동. 참석자 동의와 기업 보안 정책 준수 필요.
예시: 고객이 128K Context에서 TTFT 30초라고 언급하면 기존 Benchmark를 검색하고 모델 크기, 양자화, Input Sequence
Length, Memory BW 및 측정 조건 확인을 제안한다.
Reference 4. Personal Knowledge Agent
직원 개인의 업무 경험과 지식을 지속적으로 축적하는 AI.
Demo Scenario: 이메일·기술 문서·회의·개발 업무 → Continuous Context Understanding → Personal
Knowledge Database → 개인 업무 지원. 6개월 업무 이력을 바탕으로 의사결정 이유, 기술 이슈 변경 이력, 검
증 결과를 검색하고 관련 지식을 선제적으로 제안.
구동 모델: VLM, LLM, Embedding, Reranker, SLM.
Discrete NPU 차별화: NAND Flash 기반 Personal Knowledge Storage와 연계 가능. 기본 문서 색인 및 검
색만으로는 Integrated NPU 대비 차별화가 어렵다.
3. 개인용 Reference Application
응용 주요 고객 핵심 기능 적합성
Personal PC Agent 일반 PC 사용자 복합 업무 자동화 높음
Digital Memory Agent 학생·전문직 디지털 기억 관리 높음
Real-time AI Tutor 학생·학습자 실시간 교육 높음
Gaming AI Coach Gamer 게임 상황 이해 및 코칭 매우 높음
Creator Management Agent Creator 제작 및 운영 관리 높음
Personal Secretary 일반 소비자 일정·이메일·예약 낮음~중간
Shopping & Finance Agent 일반 소비자 구매 및 소비활동 낮음
Personal AI Agent | Reference Application & PoC Strategy 4
3. 개인용 Reference Application 상세
Reference 5. Gaming AI Coach
GPU는 게임을 실행하고 Discrete NPU는 AI Coach를 구동한다.
Demo Scenario: 게임 화면 분석 → 상황에 맞는 전략 및 도움말 제공 → 음성 질의응답 → 게임 종료 후 플레이
분석.
구동 모델: VLM, LLM, ASR/TTS.
Discrete NPU 차별화: GPU Rendering 및 VRAM 자원 경합 감소. NVIDIA Project G-Assist를 비교 대상으
로 활용할 수 있다.
비교 Benchmark 목표 예시
AI 구동 시 평균 FPS 감소 3% 이하
1% Low FPS 감소 5% 이하
게임 화면 분석 초당 1~3장
AI 음성 응답 시작 2초 이내
AI 가속기 평균 전력 10W 이하
제안 목표이며 실측 데이터가 아니다. 게임사 정책을 준수하는 코칭 기능으로 한정한다.
Reference 6. Real-time Personal AI Tutor
PC 화면과 학습 과정을 이해하는 개인 전담 AI 교사.
Demo Scenario: Python 작성 → Code 작성 과정 및 화면 이해 → 반복 오류와 어려운 개념 감지 → 정답 대신
단계별 Hint 음성 제공 → 수정 결과 확인 → 학습 이력 기반 맞춤형 문제 생성.
구동 모델: VLM(화면), LLM/Code LLM(풀이 분석), ASR, TTS, Embedding(교재 및 이력 검색).
Discrete NPU 차별화: VLM, LLM, 음성 인식 및 생성 모델 동시 구동과 낮은 응답 지연.
Personal AI Agent | Reference Application & PoC Strategy 5
3. 개인용 Reference Application 상세 (계속)
Reference 7. Digital Memory Agent
사용자의 디지털 활동을 기억하고 필요한 순간에 활용하는 AI.
Demo Scenario: 지난달 시청한 SRAM Weight Cache 관련 NPU 영상 검색 요청 → 웹페이지·자막·화면 기
록·문서 검색 → 관련 영상과 장면 제공. 현재 읽는 기술 자료와 과거 관심사를 연결하여 추천.
구동 모델: VLM, OCR, Speech, Embedding, LLM.
Discrete NPU 차별화: 256GB NAND Flash를 활용한 Personal AI Memory Module로 발전 가능.
메모리 활용 목적
SRAM 실시간 AI 연산 및 Weight Cache
DRAM LLM, VLM, KV Cache
NAND Flash 개인 장기 기억 및 추가 AI 모델
System Memory 대용량 데이터 및 Host Application 연계
개인정보 기록은 사용자 동의, 암호화, 민감정보 제외, 기록 중지 및 삭제 기능을 기본으로 제공해야 한다.
Reference 8. Creator Management Agent
1인 콘텐츠 제작자의 기획부터 운영까지 지원하는 AI.
Demo Scenario: GPU에서 영상 Rendering을 진행하는 동안 NPU는 영상 내용 분석, 제목·설명·자막 수정안,
Thumbnail 제작 지시 및 게시 계획을 준비.
구동 모델: LLM, VLM, Speech, Embedding.
Discrete NPU 차별화: 이미지·영상 생성 자체가 아니라 제작자의 업무 자동화에 집중하고 GPU 자원 경합을 줄
인다.
GPU 담당 Discrete NPU 담당
이미지 및 영상 생성 콘텐츠 기획, 시나리오 분석
영상 편집 및 Rendering 영상 내용 이해, 과거 콘텐츠 검색
Upscaling 제작 과정 관리
Personal AI Agent | Reference Application & PoC Strategy 6
4. 공개 Reference Framework
새로운 Agent SW를 처음부터 개발하기보다 공개 프로젝트를 활용해 NPU Backend를 적용하는 것이 초기
PoC에 효과적이다.
기술 및 제품 주요 기능 활용 방향
Microsoft UFO² Windows GUI 및 Application 제어 Office / Engineering Agent
OpenAI Computer-Using Agent 화면 기반 PC 및 Browser 제어 Agent 실행 구조 참고
NVIDIA Project G-Assist Local AI 기반 PC 최적화 및 제어 Gaming Agent 비교 대상
OSWorld Computer Use 성능 평가 Task Success Rate 평가
WebArena Browser 기반 복합 업무 평가 업무 수행 능력 평가
참고 링크: github.com/microsoft/UFO | openai.com/index/computer-using-agent/ |
nvidia.com/en-us/software/nvidia-app/g-assist/
모든 프로젝트가 Discrete NPU에서 바로 구동되는 것은 아니다. 모델 호환성, 라이선스, Runtime 이식 및 Tool 지원 여부를 확인
해야 한다. 링크는 직전 답변의 참고 자료이며 이번 PDF 작성 과정에서 재검증하지 않았다.
5. Reference Application별 HW 요구사항
Application Main LLM VLM 모델 수 TPS DRAM
Engineering Copilot 7~14B 필요시 3~5 30~50 8~16GB
Autonomous Office 7~14B 필요시 2~4 40~60 8~16GB
Meeting Advisor 3~8B 선택 4~6 20~40 8GB
Personal Knowledge 3~8B 필요 3~4 20~40 8GB
Gaming AI Coach 3~8B 필요 3~4 30~50 8GB
Personal AI Tutor 7~14B 필요 4~5 30~50 8~16GB
Digital Memory 3~8B 필요 3~5 20~40 8GB
Creator Management 7~14B 필요 3~5 30~50 8~16GB
초기 설계 목표 예시. TPS는 Main LLM Decode 기준이며, 정확도·양자화·Context Length·동시 구동에 따라 달라진다. 동시 모
델 수가 모든 모델의 DRAM 상주를 의미하지 않는다.
Personal AI Agent | Reference Application & PoC Strategy 7
5. 8GB DRAM + 256GB NAND Architecture
계층 구성 및 역할
Host PC OS · Application · Agent Orchestrator
PCIe Host와 Discrete NPU 간 연결
Multi-model Compute Engine LLM · Vision · Speech · Embedding
SRAM / Weight Cache 연산 데이터 및 Weight Cache
8GB Local DRAM Main LLM · VLM/SLM · KV Cache
256GB NAND Flash
Additional AI Models · Personal Memory · Vector DB · Model
Repository
NAND Flash의 역할은 LLM Weight를 매 Token마다 읽는 것이 아니라, 추가 모델과 장기 기억을 저장하고 필
요한 모델을 DRAM으로 Loading하는 것이다. 핵심 요소 기술은 Multi-model Scheduling, Speculative
Decoding, Model Switching, Weight Compression, SRAM Cache 및 저전력 관리이다.
6. Reference Application별 사업 매력도
기업용
Engineering Copilot 90
Autonomous Office Agent 85
Real-time Meeting Advisor 80
Personal Knowledge Agent 75
Project Monitoring Agent 50
개인용
Gaming AI Coach 90
Real-time AI Tutor 85
Personal PC Agent 85
Digital Memory Agent 80
Creator Management Agent 75
Personal Secretary 45
100점 만점의 자체 정성 평가. 차별화 가능성, 고객 가치, 실시간성 및 Demo 효과 기준이며 실제 시장 규모와 구매 의향은 반영하
지 않았다.
Personal AI Agent | Reference Application & PoC Strategy 8
7. 우선 개발할 3가지 Reference Application
Reference 입증할 가치 주요 고객
A. Gaming AI Coach
게임 FPS 유지, 실시간 VLM+LLM, GPU VRAM 경합 최
소화
Gaming PC OEM
B. Engineering Copilot
실시간 기술 업무 지원, CPU/System Memory 경합 최소
화, Hybrid 동작
Enterprise PC /
Workstation OEM
C. Personal Memory & PC
Agent
Always-on Multimodal AI, 다수 모델 동시 구동,
DRAM/NAND 개인 지식 축적, 복합 업무 수행
일반 AI PC OEM
8. 고객 설득을 위한 PoC Benchmark
Test Configuration 구성
Config A Cloud 또는 On-premise AI + CPU
Config B Integrated NPU + CPU
Config C Discrete GPU + CPU
Config D Discrete NPU + 기존 PC HW
평가 항목 Engineering Gaming Personal Agent
Task Completion Time 핵심 일반 핵심
Task Success Rate 핵심 일반 핵심
GPU FPS 유지 부차 핵심 일반
Host CPU 점유율 핵심 일반 핵심
System Memory 사용량 핵심 일반 핵심
Multi-model 성능 핵심 핵심 핵심
P95 Response Latency 일반 핵심 핵심
평균 소비전력 일반 핵심 핵심
서버 Offload 효과 핵심 부차 일반
Personal AI Agent | Reference Application & PoC Strategy 9
8. Gaming AI Coach PoC 목표 예시
구성 Gaming FPS AI Decode TPS
AI 미구동 120 -
GPU AI 100 35
Integrated NPU AI 118 12
Discrete NPU AI 117 40
가상 데이터이며 실측 성능이 아니다. 동일 모델, 정확도, Context Length, 화면 분석 빈도 및 시스템 전력 조건에서 검증해야 한다.
Discrete NPU의 FPS 감소는 예시 기준 2.5%이다. GPU보다 기존 Application 성능에 미치는 영향이 적고 Integrated NPU보
다 높은 AI 서비스 성능을 제공하며 Cloud 없이 개인화된 서비스를 지속할 수 있는지 확인한다.
9. Reference Application 개발 로드맵
단계 기간 주요 개발 내용
Phase 1. SW Reference 확보 0~3개월
공개 Framework 활용, LLM/VLM 선정, GPU Baseline 확보,
대표 시나리오 구현
Phase 2. NPU PoC 3~6개월
Runtime 이식, Multi-model 구동, GPU 및 Integrated NPU
대비 성능·전력 비교
Phase 3. OEM Demo 6~9개월 Gaming/Enterprise PC 최적화, OEM 공동 평가, 요구사항 확인
Phase 4. Productization 9~12개월
Agent SDK, Application 연동, 메모리 최적화, 보안 및 안정성 검
증
개발 인력과 기존 Runtime 완성도에 따라 달라지는 제안 일정이다.
10. 최종 제안
Reference 고객에게 입증할 가치 경쟁 대상
Gaming AI Coach 기존 PC 성능을 저하시키지 않는 AI GPU
Engineering Copilot 전문 업무 생산성 및 Host 자원 독립성 On-premise AI
Personal Memory & PC Agent 고성능 Always-on 개인화 AI
Integrated NPU / Cloud
AI
Gaming AI Coach는 HW 차별성, Engineering Copilot은 기업 고객의 구매 명분, Personal Memory &
PC Agent는 장기적인 메모리 사업 확대 가능성을 검증한다. 공통 LLM, VLM, Speech, Embedding,
Multi-model Runtime을 Personal AI Agent SDK로 통합하면 개별 응용 개발 비용을 줄일 수 있다.
궁극적으로 TOPS와 TPS만 제시하는 대신, Discrete NPU를 탑재했을 때 기존 PC에서 원활하게 제공하지 못했
던 AI 서비스가 가능해진다는 것을 실제 Demo로 입증해야 한다.
