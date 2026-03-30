# IT 채용시장 데이터 분석

사람인 오픈 API를 활용하여 IT/테크 채용시장 데이터를 수집하고, Neon 서버리스 PostgreSQL에 저장한 뒤, 기술 스택 수요·급여·채용 트렌드를 종합 분석하는 프로젝트입니다.

> **현재 상태**: 프로젝트 설계 완료, MVP 구현 준비 중

## 프로젝트 개요

| 항목        | 내용                                                      |
| ----------- | --------------------------------------------------------- |
| 목적        | IT 채용시장의 기술 스택 수요, 급여 수준, 채용 트렌드 분석 |
| 데이터 소스 | 사람인 오픈 API                                           |
| 데이터 저장 | Neon 서버리스 PostgreSQL                                  |
| 분석 도구   | Python (pandas, matplotlib, seaborn, scipy, statsmodels)  |

## 환경 설정

```bash
# conda 환경 생성
conda create -n job_market_analysis python=3.12 -y
conda activate job_market_analysis
```

## 기술 스택

- **언어**: Python 3.12
- **데이터 수집**: requests
- **데이터 처리**: pandas
- **DB**: psycopg2, SQLAlchemy, Neon PostgreSQL
- **시각화**: matplotlib, seaborn
- **통계 분석**: scipy, statsmodels
- **설정 관리**: PyYAML, python-dotenv
