<div align="center">

# 💸 ETF Service — "적립식 투자자"를 위한 전략적 ETF 투자 서비스
### AI Agent for Dollar-Cost Averaging ETF Investors

![image](https://github.com/user-attachments/assets/40b0d03a-3a07-4742-84ac-c497f6dcff97)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI%20API-Function%20Calling-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![Selenium](https://img.shields.io/badge/Selenium-Web%20Scraping-43B02A?logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![yfinance](https://img.shields.io/badge/yfinance-Market%20Data-9cf)](https://pypi.org/project/yfinance/)
[![Sentence Transformers](https://img.shields.io/badge/🤗%20Sentence--Transformers-Embeddings-yellow)](https://www.sbert.net/)

**Language / 언어 선택**

**[🇰🇷 한국어](#한국어)** ・ **[🇺🇸 English](#english)**

</div>

---

<a id="한국어"></a>
## 🇰🇷 한국어

### 목차
1. [프로젝트 소개](#1-프로젝트-소개)
2. [제안 배경 및 필요성](#2-제안-배경-및-필요성)
3. [주요 기능](#3-주요-기능)
4. [기술 스택](#4-기술-스택)
5. [동작 방식](#5-동작-방식)
6. [디렉터리 구조](#6-디렉터리-구조)
7. [시작하기](#7-시작하기)
8. [팀 구성](#8-팀-구성)

<br/>

### 1. 프로젝트 소개

**ETF Service**는 지수 추종 ETF에 **적립식(정기·정액) 투자**를 하는 사용자를 위해, 실시간 뉴스와 한국은행 발간 자료, 시장 데이터를 종합 분석하여 투자 비중 조절을 조언하는 **금융 AI Agent**입니다. Streamlit 기반 챗봇 UI와 OpenAI Function Calling을 활용해 사용자의 질문에 답하고, 백그라운드에서는 주기적으로 시장 상황을 분석해 알림을 제공합니다.

<br/>

### 2. 제안 배경 및 필요성

#### ▶ 지수 추종 ETF의 적립식 투자
나스닥100, S&P500, 코스피200 등 지수 추종 ETF에 투자하는 안정 지향적 투자자가 증가하고 있습니다. 적립식 투자는 일정 금액을 정기적으로 투자하여 고점 일시 매수 리스크를 줄이는 방식으로, 지수가 장기적으로 우상향한다는 전제하에 장기 보유가 핵심이 되는 전략입니다.

#### ▶ 적립식 투자의 문제점
- ❗ **지수 고평가 시점의 투자** — 지수가 고평가된 상태에서 계속 적립하면 비싼 가격에 매수하게 되어, 향후 조정·하락 시 수익률이 악화될 수 있습니다.
- ❗ **하락장에서의 투자** — 경기 침체기에는 지수가 지속적으로 하락하며, 하락 원인이 구조적일 경우(버블 붕괴, 팬데믹 등) 회복까지 오랜 시간이 걸릴 수 있습니다.

#### ▶ 솔루션
| 상황 | 대응 전략 |
|---|---|
| 지수 고평가 시점 | 한국은행 자료 기반 분석, 동향 기반 투자 비중 조정 가이드, 글로벌 경제 뉴스 분석, 섹터/국가 리밸런싱 추천 |
| 하락장 | 한국은행 자료 기반 분석, 하락 원인별 전략 제시, 글로벌 경제 뉴스 분석, 현금 비중 전략 & 리스크 경고 |

<br/>

### 3. 주요 기능

- 💬 **금융 Q&A 챗봇** — 사용자 성향(투자 성향 0~10), 관심 ETF, 투자 정보를 반영한 페르소나로 실시간 스트리밍 응답 제공
- 🔧 **Function Calling 기반 데이터 조회**
  - `get_finance_info` — 종목별 종가/최고가/최저가/시가/거래량 (yfinance)
  - `get_finance_analized` — 애널리스트 투자 의견(Strong Buy ~ Strong Sell)
  - `get_financial` — 기업 재무제표
  - `bring_recent_news_naver_global` / `bring_recent_news_naver_korea` — 네이버 글로벌·국내 경제 뉴스 크롤링
  - `Korea_Bank_News_Text` — 한국은행 현지정보·동향분석 PDF 텍스트 추출
- ⏰ **실시간 알림(알람) 서비스** — 사용자가 설정한 투자 주기(매일/매주/매월)에 맞춰 1분 간격으로 시장을 분석하고, 직전 분석과의 **코사인 유사도**(Sentence-Transformers)가 임계값(0.45) 미만일 때만 새로운 알림을 전송해 중복 알림을 방지
- 🔀 **복수 모델 지원** — `gpt-4o`, `gpt-4o-mini`, 네이버 `Clova X(HCX-005)` 중 선택 가능

<br/>

### 4. 기술 스택

| 분류 | 기술 |
|---|---|
| Frontend / UI | Streamlit |
| LLM / Agent | OpenAI API (Function Calling), Naver Clova X |
| 데이터 수집 | yfinance, Selenium, BeautifulSoup4, curl_cffi, PyMuPDF(fitz) |
| 자연어 처리 | Sentence-Transformers, scikit-learn (Cosine Similarity) |
| 언어 | Python 3.12 |

<br/>

### 5. 동작 방식

```mermaid
flowchart TD
    U["사용자 입력<br/>(투자 성향 · 관심 ETF · 투자 정보)"] --> P["페르소나 생성<br/>tunning/instructions.py"]
    P --> C["create_response()<br/>model/model.py"]
    C -->|필요 시| T["Function Calling<br/>function_calling/tools.py"]
    T --> F["데이터 수집 함수<br/>function_calling/function.py"]
    F -->|"yfinance / 네이버 뉴스 / 한국은행 PDF"| C
    C --> S["스트리밍 응답<br/>Streamlit Chat UI"]

    A["알림 루프 (1분 주기)"] --> AN["analyze_sentiment()"]
    AN --> COS["cosine_sim()<br/>직전 응답과 유사도 비교"]
    COS -->|"유사도 < 0.45"| NOTI["새 알림 전송"]
    COS -->|"유사도 ≥ 0.45"| SKIP["알림 생략(중복 방지)"]
```

<br/>

### 6. 디렉터리 구조

```
ETF-Service/
├── .streamlit/
│   └── config.toml         # Streamlit 테마/설정
├── function_calling/
│   ├── function.py         # 데이터 크롤링 함수 모음 (yfinance, 네이버 뉴스, 한국은행 PDF)
│   └── tools.py             # 모델이 참고할 tool 스키마 (JSON) 모음
├── model/
│   └── model.py              # 클라이언트 생성 · 응답 생성 · 실시간 분석 · 코사인 유사도
├── tunning/
│   └── instructions.py       # 챗봇/알림 페르소나(프롬프트) 생성
├── app.py                     # Streamlit 앱 실행 진입점 (main)
├── data.py                    # 선택 가능한 ETF 목록
└── README.md
```

<br/>

### 7. 시작하기

#### ▶ 필수 패키지 설치
```bash
pip install streamlit openai yfinance selenium webdriver-manager beautifulsoup4 curl_cffi pymupdf sentence-transformers scikit-learn
```

#### ▶ Chrome Browser 다운로드 (한국은행 PDF 크롤링용 Selenium 구동 환경)
```bash
wget https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.92/linux64/chrome-linux64.zip
wget https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.92/linux64/chromedriver-linux64.zip
unzip chrome-linux64.zip
unzip chromedriver-linux64.zip
```

#### ▶ Chrome Browser 경로 설정
`function_calling/function.py`의 `Korea_Bank_News_Links()`에 정의된 아래 변수를 실제 설치 경로에 맞게 수정합니다.
```python
chromedriver_path = "/usr/local/bin/chromedriver"  # ChromeDriver 경로
chrome_path = "/usr/bin/google-chrome"              # Chrome 브라우저 경로
```

#### ▶ 앱 실행
```bash
streamlit run app.py
```
실행 후 사이드바에서 **OpenAI(또는 Clova X) API Key**, 사용할 모델, 사용자 정보(이름·투자 성향·관심 ETF·투자 주기/금액)를 입력하면 챗봇과 알림 서비스를 이용할 수 있습니다.

<br/>

### 8. 팀 구성

| 이름 | 역할 | GitHub |<br>
|조치연|인공지능 학습 및 파이프라인 설계|---|<br>
|이현규|웹 서버 관리 및 UI 설계|---|

<br/>

---

<a id="english"></a>
## 🇺🇸 English

### Table of Contents
1. [Overview](#1-overview)
2. [Background & Motivation](#2-background--motivation)
3. [Key Features](#3-key-features)
4. [Tech Stack](#4-tech-stack)
5. [How It Works](#5-how-it-works)
6. [Directory Structure](#6-directory-structure)
7. [Getting Started](#7-getting-started)
8. [Team](#8-team)

<br/>

### 1. Overview

**ETF Service** is a financial AI agent built for investors who **dollar-cost average (DCA)** into index-tracking ETFs. It combines real-time news, Bank of Korea research reports, and market data to advise users on when to increase or decrease their ETF contribution ratio. It ships as a Streamlit chatbot powered by OpenAI Function Calling, with a background loop that periodically re-analyzes the market and pushes notifications.

<br/>

### 2. Background & Motivation

#### ▶ DCA Investing in Index ETFs
More risk-averse investors are putting money into index-tracking ETFs such as the Nasdaq 100, S&P 500, or KOSPI 200. Dollar-cost averaging invests a fixed amount at regular intervals, reducing the risk of a large lump-sum buy at a market peak — a sound strategy given that indices tend to trend upward over the long run.

#### ▶ Problems With Plain DCA
- ❗ **Investing at overvalued levels** — Continuing to buy while the index is overvalued means paying a premium, hurting returns if a correction or downturn follows.
- ❗ **Investing during downturns** — During recessions, indices can keep falling, and if the cause is structural (bubble bursts, pandemics), recovery can take a long time.

#### ▶ Solution
| Situation | Strategy |
|---|---|
| Overvalued market | Analysis based on Bank of Korea data, contribution-ratio guidance based on market trends, global economic news analysis, sector/country rebalancing recommendations |
| Downturn | Analysis based on Bank of Korea data, strategy tailored to the cause of the decline, global economic news analysis, cash-ratio strategy & risk warnings |

<br/>

### 3. Key Features

- 💬 **Financial Q&A Chatbot** — Streams responses shaped by a persona built from the user's risk tolerance (0–10), ETFs of interest, and contribution details
- 🔧 **Function-Calling-Powered Data Retrieval**
  - `get_finance_info` — close/high/low/open prices and volume per symbol (yfinance)
  - `get_finance_analized` — analyst recommendations (Strong Buy → Strong Sell)
  - `get_financial` — company financial statements
  - `bring_recent_news_naver_global` / `bring_recent_news_naver_korea` — scrapes recent Naver global/domestic economic news
  - `Korea_Bank_News_Text` — extracts text from Bank of Korea local-info/trend-analysis PDF reports
- ⏰ **Real-Time Alert Loop** — Checks the market every minute on the user's chosen contribution schedule (daily/weekly/monthly), sending a new notification only when the **cosine similarity** (Sentence-Transformers) to the previous analysis drops below 0.45, preventing duplicate alerts
- 🔀 **Multi-Model Support** — Choose between `gpt-4o`, `gpt-4o-mini`, or Naver `Clova X (HCX-005)`

<br/>

### 4. Tech Stack

| Category | Technology |
|---|---|
| Frontend / UI | Streamlit |
| LLM / Agent | OpenAI API (Function Calling), Naver Clova X |
| Data Collection | yfinance, Selenium, BeautifulSoup4, curl_cffi, PyMuPDF (fitz) |
| NLP | Sentence-Transformers, scikit-learn (Cosine Similarity) |
| Language | Python 3.12 |

<br/>

### 5. How It Works

```mermaid
flowchart TD
    U["User Input<br/>(risk tolerance · ETFs of interest · contribution info)"] --> P["Persona Build<br/>tunning/instructions.py"]
    P --> C["create_response()<br/>model/model.py"]
    C -->|"if needed"| T["Function Calling<br/>function_calling/tools.py"]
    T --> F["Data Collection Functions<br/>function_calling/function.py"]
    F -->|"yfinance / Naver News / BOK PDF"| C
    C --> S["Streamed Response<br/>Streamlit Chat UI"]

    A["Alert Loop (every 1 min)"] --> AN["analyze_sentiment()"]
    AN --> COS["cosine_sim()<br/>compare with previous response"]
    COS -->|"similarity < 0.45"| NOTI["Send new alert"]
    COS -->|"similarity ≥ 0.45"| SKIP["Skip (dedup)"]
```

<br/>

### 6. Directory Structure

```
ETF-Service/
├── .streamlit/
│   └── config.toml         # Streamlit theme/settings
├── function_calling/
│   ├── function.py         # Data-scraping functions (yfinance, Naver news, BOK PDFs)
│   └── tools.py             # JSON tool schemas referenced by the model
├── model/
│   └── model.py              # Client creation, response generation, real-time analysis, cosine similarity
├── tunning/
│   └── instructions.py       # Persona/prompt generation for the chatbot and alert loop
├── app.py                     # Streamlit entry point (main)
├── data.py                    # List of selectable ETFs
└── README.md
```

<br/>

### 7. Getting Started

#### ▶ Install Dependencies
```bash
pip install streamlit openai yfinance selenium webdriver-manager beautifulsoup4 curl_cffi pymupdf sentence-transformers scikit-learn
```

#### ▶ Download Chrome Browser (Selenium runtime for Bank of Korea PDF scraping)
```bash
wget https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.92/linux64/chrome-linux64.zip
wget https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.92/linux64/chromedriver-linux64.zip
unzip chrome-linux64.zip
unzip chromedriver-linux64.zip
```

#### ▶ Set Chrome Browser Paths
Update the following variables in `Korea_Bank_News_Links()` inside `function_calling/function.py` to match your local install paths:
```python
chromedriver_path = "/usr/local/bin/chromedriver"  # ChromeDriver path
chrome_path = "/usr/bin/google-chrome"              # Chrome browser path
```

#### ▶ Run the App
```bash
streamlit run app.py
```
Once running, enter your **OpenAI (or Clova X) API key**, choose a model, and fill in your user info (name, risk tolerance, ETFs of interest, contribution schedule/amount) in the sidebar to start using the chatbot and alert service.

<br/>

### 8. Team

| Name | Role | GitHub |<br>
|조치연|인공지능 학습 및 파이프라인 설계|---|<br>
|이현규|웹 서버 관리 및 UI 설계|---|

</content>
