# Review of *Modeling and forecasting realized volatility (2001)*

notes

초록
기존의 ARCH/GARCH 및 stochastic volatility와 같은 parametric volatility models은 고빈도 intraday data를 직접 활용하여 volatility를 측정·모델링하는 데 여러 한계가 있음.
-> 근데 왜 어려움이 있다는 건지 아직 잘 모르겠음; 논문 읽으면서 이해해야 할 듯..

저자들은 high-frequency intraday returns를 이용하여 realized volatility를 구성하고, 이를 이용해 daily volatility의 dynamics를 모델링하고 forecast함.
-> realized volatility가 무엇인가? 논문을 읽어보셈, 저자들이 정의하는 measure임. 기존의 variance와 어떻게 다른지도 보셈.

Realized volatility와 continuous-time price process의 quadratic variation 사이의 이론적 관계를 제시함.
실제 환율 데이터를 이용한 실증분석에서 realized-volatility 기반 forecast가 기존 volatility models에 비해 좋은 성과를 보임.
나아가 volatility forecast를 이용하여 **return density와 quantile forecast (VaR)**까지 연결할 수 있음을 보임.
따라서 asset pricing, asset allocation, financial risk management 등에 활용 가능함.







