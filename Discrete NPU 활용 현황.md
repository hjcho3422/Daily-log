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
