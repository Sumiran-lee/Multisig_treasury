# Multisig Treasury

산업보안 관점에서 **자금 지출**과 **시스템 변경 권한**을 둘 다 다중 승인으로 통제하는 이더리움 스마트 컨트랙트입니다.
성균관대학교 정보통신대학원 빅데이터학과 「블록체인기술과 응용」 수업 3조(5인) 팀 프로젝트로, 정책 설계부터 컨트랙트 구현, Sepolia 테스트넷 배포와 시연까지 진행했습니다.

**[시연 영상 보기 (YouTube)](https://www.youtube.com/watch?v=yBHKJw2ZKHU)**

## 구성

| 컨트랙트 | 역할 |
|---|---|
| `MultiSigTreasury.sol` | 공용 금고. ETH와 등록된 ERC-20 토큰을 보관하고, 지출은 제안 → 승인 → 실행 단계를 거칩니다. |
| `ChangeTicket.sol` | 시스템 변경 권한을 ERC-721 NFT 티켓으로 발행합니다. 승인을 받은 티켓만 실행할 수 있고, 실행·만료·취소되면 소각됩니다. |

### MultiSigTreasury

- **다중 승인**: Owner 3명 중 2명 이상이 승인해야 실행
- **금액별 등급과 타임락**: 승인 후에도 바로 실행되지 않고 일정 시간 기다리게 해서, 승인 키가 탈취돼도 대응할 시간을 확보

| 등급 | 금액 (시연용 기본값) | 타임락 |
|---|---|---|
| L1 일반 | 0.0005 ETH 이하 | 없음 |
| L2 고액 | 0.001 ETH 이하 | 90초 |
| L3 거버넌스 | 0.001 ETH 초과 | 120초 |

- **역할 구분**: Owner / Operator / Auditor
- **한도**: 1회 0.002 ETH, 하루 0.01 ETH (시연용), 제안 후 7일이 지나면 만료
- **비상 정지**: Owner가 pause하면 모든 제안 · 승인 · 실행 중단
- 등급 기준, 필요 승인 수, 타임락은 Owner가 변경 가능

### ChangeTicket

- `MINTER_ROLE`을 가진 관리자만 변경 요청 티켓(NFT) 발행
- 중요도(LOW · MEDIUM · HIGH · CRITICAL)별로 필요한 승인 수와 타임락을 다르게 설정
- 실행되면 즉시 소각되어 권한은 한 번만 쓸 수 있고, 30일이 지나면 만료 후 소각
- 발행 · 승인 · 실행 · 소각 기록은 모두 이벤트로 남아 감사 추적 가능

## 설계와 구현 범위

중간 과제에서 계약 정책(발행 · 소각 · 권한 · 수수료 · 서명 구조)을 먼저 정의하고, 기말 과제에서 그중 핵심을 구현했습니다.
시연 시간에 맞추기 위해 일부 값은 줄이거나 단순화했습니다.

| 항목 | 설계 | 구현 (시연) |
|---|---|---|
| 승인 정족수 | 일반 2-of-3, 고액 · 중요 변경 3-of-4 | 전 등급 2-of-3 |
| 타임락 | L1 0 / L2 24시간 / L3 48시간 | L1 0 / L2 90초 / L3 120초 |
| 지출 흐름 | 제안 → 승인 → 타임락 → 실행, 실행 전 철회, 기한 경과 시 만료 | 구현 |
| 변경권 티켓 | 중요도별 정족수 · 타임락 자동 매핑, 실행 · 만료 시 자동 소각, 관리자 소각은 사유 기록 필수 | 구현 |
| 비상 정지 · 감사 로그 | Pause 시 전면 차단, 모든 단계 이벤트 기록 | 구현 |
| 거버넌스 변경 | 오너 · 정족수 변경은 최고 등급(3-of-4, 48시간) 요구 | Owner 권한으로 단순화 |
| 수수료 | 실행자 가스 선부담, 선택적 고정 스티펜드 | 미구현 (실행자 부담) |

## Sepolia 배포 주소

| 컨트랙트 | 주소 |
|---|---|
| MultiSigTreasury | [0x35eca82063C3E431474d0CD6408912ffE1eaFFB7](https://sepolia.etherscan.io/address/0x35eca82063C3E431474d0CD6408912ffE1eaFFB7) |
| ChangeTicket | [0xE1C10F39eA85C3F2A0bd880d7478159d3BfE3961](https://sepolia.etherscan.io/address/0xE1C10F39eA85C3F2A0bd880d7478159d3BfE3961) |

## 기술 스택

- Solidity 0.8.28, OpenZeppelin Contracts 5 (ERC721, AccessControl)
- Hardhat 3, ethers.js 6, Node.js
- Sepolia 테스트넷

## 실행하기

```bash
npm install
cp .env.example .env    # 개인키와 RPC 주소 입력
npx hardhat compile
```

`.env`에는 실제 자산이 없는 테스트용 지갑의 개인키만 넣으세요.

| 스크립트 | 하는 일 |
|---|---|
| `scripts/deploy_full.js` | 금고와 티켓 컨트랙트 배포 후 연결 |
| `scripts/status.js` | Owner, 잔액, 등급별 설정 조회 |
| `scripts/deposit.js <ETH>` | 금고에 입금 |
| `scripts/propose.js <받는 주소> <ETH> <설명>` | 지출 제안 |
| `scripts/approve.js <txId>` | 승인 (Owner 키로 실행) |
| `scripts/execute.js <txId>` | 쿼럼과 타임락 충족 시 실행 |
| `scripts/pause.js on/off` | 비상 정지 / 해제 |
| `scripts/mint_ticket.js`, `approve_ticket.js`, `execute_ticket.js` | 변경 티켓 발행 · 승인 · 실행 |

```bash
node scripts/deposit.js 0.003
node scripts/propose.js 0x0000000000000000000000000000000000000001 0.0003 "사무용품 구매"
node scripts/approve.js 0
node scripts/execute.js 0
```
