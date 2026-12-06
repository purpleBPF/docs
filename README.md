<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="PurpleBPF docs — architecture and data model"/>
</p>

<p align="center">
  <a href="https://github.com/purpleBPF/purplebpf"><code>cd ~/purplebpf</code></a>&nbsp;&nbsp;
  <a href="./architecture/README.md"><code>cat architecture.md</code></a>&nbsp;&nbsp;
  <a href="./data-model/README.md"><code>cat data-model.md</code></a>&nbsp;&nbsp;
  <a href="https://github.com/purpleBPF"><code>cd ~/purpleBPF</code></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/diagram-draw.io-E0603A?style=flat-square&labelColor=22090A" alt="draw.io"/>
  <img src="https://img.shields.io/badge/ERD-dbdiagram.io-3D8FE0?style=flat-square&labelColor=06162E" alt="dbdiagram.io"/>
  <img src="https://img.shields.io/badge/lakehouse-Iceberg%20%C2%B7%20dbt-8C83F0?style=flat-square&labelColor=1B1436" alt="Iceberg and dbt"/>
</p>

```console
$ man purplebpf-docs
> eBPF 기반 컨테이너 런타임 위협 탐지 · 커버리지 루프 프로젝트 PurpleBPF의 설계 문서.
> 코드는 purpleBPF/purplebpf, 여기는 "왜 이렇게 만들었나"를 남기는 곳.
```

## [ 0x00 ] 목차

| 문서 | 내용 |
|---|---|
| 🟥 [**아키텍처**](./architecture/README.md) | 전체 구성도(draw.io) · Host / Linux VM 구성 요소 · 공격 → 탐지 → 측정 루프 |
| 🟦 [**데이터 모델**](./data-model/README.md) | PostgreSQL ERD · Iceberg(Parquet) 파일 구조 · dbt `coverage` 마트와 table로 저장하는 이유 |

## [ 0x01 ] 한 장 요약

<p align="center">
  <a href="./architecture/README.md"><img src="./architecture/architecture.png" width="100%" alt="PurpleBPF architecture"/></a>
</p>

<sub>빨강=공격층 · 초록=방어층 · 파랑=측정/데이터 · 노랑=사람 검수 · 회색 점선=미구현. 클릭하면 아키텍처 문서로 이동한다.</sub>

## [ 0x02 ] 구조

```console
$ tree docs/
docs/
|-- README.md
|-- assets/
|   `-- banner.svg                       # 이 페이지 배너
|-- architecture/
|   |-- README.md
|   |-- architecture.png                 # 전체 구성도
|   `-- purplebpf-architecture.drawio    # draw.io 원본
`-- data-model/
    |-- README.md                        # ERD + Iceberg + dbt 설명
    |-- erd.dbml                         # dbdiagram.io 원본
    `-- erd.png
```

---

<p align="center">
  <sub><code>root@purplebpf:~/docs$ cat * | less</code></sub>
</p>
