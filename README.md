# 모두의 창업 · 수산물 가격 서비스

> 위판 데이터와 노량진 시장 자료를 바탕으로 수산물 가격을 살펴보는 Streamlit 앱입니다.

[Streamlit 데모](https://gqwlbuga5xptdwaqugigbm.streamlit.app/)

## 주요 내용

- 어종별 가격과 적정 매입가를 비교할 수 있습니다.
- [`noryangjin_loader.py`](noryangjin_loader.py)에서 시장 자료를 처리하고 [`streamlit_app.py`](streamlit_app.py)로 데모를 실행합니다.

## 로컬 실행

```bash
pip install -r requirements.txt
streamlit run app.py
```
