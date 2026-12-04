# 업무 위키 구조도 (페이지 이름 가림)

> 페이지 이름과 내용은 가리고, 위키의 **모양**만 그렸어요. (2026-12-04 17시 기준 · 페이지 14장 · 링크 34쌍)
> 페이지는 기호로만 표시해요: **S** = 스트리머, **P** = 협업사, **J** = 업무 절차, **N** = 숫자

## 그림

![업무 위키 구조도](wiki-structure.png)

확대해서 보려면 [wiki-structure.svg](wiki-structure.svg)를 여세요.

## 1. 문서 종류 → 페이지

```mermaid
flowchart TD
    W(["위키"])

    W --> TS["스트리머 (8)"]
    W --> TP["협업사 (1)"]
    W --> TJ["업무 절차 (3)"]
    W --> TN["숫자 (2)"]

    TS --> S1((S1)) & S2((S2)) & S3((S3)) & S4((S4))
    TS --> S5((S5)) & S6((S6)) & S7((S7)) & S8((S8))
    TP --> P1((P1))
    TJ --> J1((J1)) & J2((J2)) & J3((J3))
    TN --> N1((N1)) & N2((N2))

    classDef root fill:#2b2d42,color:#fff,stroke:#2b2d42
    classDef s fill:#7aa6f0,color:#fff,stroke:#7aa6f0
    classDef p fill:#b48cf0,color:#fff,stroke:#b48cf0
    classDef j fill:#f2a65a,color:#fff,stroke:#f2a65a
    classDef n fill:#4fbfa8,color:#fff,stroke:#4fbfa8
    class W root
    class TS,S1,S2,S3,S4,S5,S6,S7,S8 s
    class TP,P1 p
    class TJ,J1,J2,J3 j
    class TN,N1,N2 n
```

## 2. 페이지끼리 링크

- `<-->` 양쪽 화살표: 두 페이지가 서로 링크
- `-->` 한쪽 화살표: 화살표가 시작하는 페이지에서만 링크

```mermaid
flowchart LR
    subgraph GS["스트리머"]
        S1((S1))
        S2((S2))
        S3((S3))
        S4((S4))
        S5((S5))
        S6((S6))
        S7((S7))
        S8((S8))
    end
    subgraph GP["협업사"]
        P1((P1))
    end
    subgraph GJ["업무 절차"]
        J1((J1))
        J2((J2))
        J3((J3))
    end
    subgraph GN["숫자"]
        N1((N1))
        N2((N2))
    end

    %% P1 ↔ 스트리머 8장
    P1 <--> S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8
    %% N1 ↔ 스트리머 8장
    N1 <--> S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8
    %% 스트리머 → J1 (S1만 서로 링크)
    J1 <--> S1
    S2 & S3 & S4 & S5 & S6 & S7 & S8 --> J1
    %% P1 ↔ 업무 절차 · 숫자
    P1 <--> J1 & J2 & J3 & N1 & N2
    %% 업무 절차 ↔ 숫자
    J2 <--> N1
    J3 <--> N2
    %% J2 → 스트리머 3장 (한쪽만)
    J2 --> S4 & S5 & S8
```

## 3. 링크 개수

| 페이지 | 종류 | 나가는 링크 | 들어오는 링크 |
|---|---|---|---|
| P1 | 협업사 | 13 | 13 |
| N1 | 숫자 | 10 | 10 |
| J1 | 업무 절차 | 2 | 9 |
| J2 | 업무 절차 | 5 | 2 |
| J3 | 업무 절차 | 2 | 2 |
| N2 | 숫자 | 2 | 2 |
| S1 · S4 · S5 · S8 | 스트리머 | 각 3 | 각 3 |
| S2 · S3 · S6 · S7 | 스트리머 | 각 3 | 각 2 |

- 중심 페이지는 **P1**과 **N1**이에요. 거의 모든 페이지와 이어져 있어요.
- **J1**은 스트리머 8장이 모두 가리키지만, J1에서는 S1만 가리켜요.
- **J2**는 S4 · S5 · S8을 한쪽으로만 가리켜요.
- 전체 링크 34쌍: 서로 링크 24쌍 + 한쪽만 10쌍
