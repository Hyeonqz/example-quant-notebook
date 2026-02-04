# CLAUDE
나는 퀀트 프로그램을 만들꺼야, 오픈소스 퀀트 프로그램을 참고해도 좋아.
하지만 기본적인 요구사항은 아래와 같아.

## 1. 입력부 (Input)관심 종목 리스트: 
- 여러개 종목 (PLTR, GOOGL, NVDA, TSLA, AVGO, HOOD, IREN, TEM) 등등 내가 입력한 종목들을 아래 조건에 맞춰서 검색을 해줘야해, 실시간 데이터일 수록 좋아 적어도 하루 전일자 데이터를 기준으로 분석을 해야해
- 분석 주기: 일봉(Daily) 데이터 기준 (장기 투자용)

## 2. 지표 산출부 (Indicators)프로그램이 매일 계산해야 할 4가지 핵심 데이터입니다.
- 이동평균선
  - 20일(단기)
  - 60일(중기)
  - 120일(장기)
- SMA(단순이동평균)
  - RSI: 14일 기준 상대강도지수.거래량: 당일 거래량과 5일 평균 거래량 비교.캔들 패턴: 당일 종가가 시가보다 높은지(양봉), 아래 꼬리가 달렸는지 확인.


## 3. 판단 로직 (Trading Logic)프로그램이 "지금 사세요!"라고 알림을 보낼 기준입니다.
- 단계매수 등급세부 로직 (조건문)
  - 1차 매수관심/정찰주가가 20일선 부근 (±1%) AND RSI < 45
  - 2차 매수비중 확대주가가 60일선 부근 AND RSI < 35
  - 3차 매수강력 매수주가가 120일선 부근 AND RSI < 30 AND 양봉 캔들매도 
- RSI가 70 이상으로 과열되거나, 주가가 20일선을 하향 돌파하며 거래량이 터질 때 "수익 실현" 알림.


예시 코드
```python
import yfinance as yf
import pandas_ta as ta

def analyze_stock(ticker):
    # 1. 데이터 가져오기 (최근 1년)
    df = yf.download(ticker, period="1y")
    
    # 2. 지표 계산
    df['MA20'] = ta.sma(df['Close'], length=20)
    df['MA120'] = ta.sma(df['Close'], length=120)
    df['RSI'] = ta.rsi(df['Close'], length=14)
    
    curr_price = df['Close'].iloc[-1]
    curr_rsi = df['RSI'].iloc[-1]
    ma20 = df['MA20'].iloc[-1]
    ma120 = df['MA120'].iloc[-1]
    
    # 3. 매수 신호 로직
    print(f"--- {ticker} 분석 결과 ---")
    if curr_price <= ma120 and curr_rsi <= 30:
        return "🔥 3차 매수(강력 추천): 장기 이평선 지지 및 과매도 구간"
    elif curr_price <= ma20 and curr_rsi <= 40:
        return "✅ 1차 매수 추천: 단기 조정 및 지지 구간"
    else:
        return "⏳ 관망: 아직 지지선까지 거리가 남았음"

# 팔란티어(PLTR) 분석 실행
print(analyze_stock("PLTR"))
```


파이썬을 활용하고 yfinance로 데이터를 받고 pandas로 로직을 짜야해
그리고 나는 주식 차트처럼 직접 시각적으로 데이터를 확인하고 매수 시점을 알아야해

그리고 모든 변경사항을 .claude/docs 에 정리를 해줘, 코드 변경사항이 있으면 as~is, to~be 구조로 해주고, 그리고 /context 를 만들어서 project-context 위 내용을 기반으로 만들어줄래?