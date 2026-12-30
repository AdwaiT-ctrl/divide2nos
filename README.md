# Division calculator · Streamlit

A short Python exercise in interactive input and edge-case handling. The [app](app.py) reads two numbers and displays their quotient. A zero denominator produces an explicit undefined result.

| A | B | Display |
| ---: | ---: | --- |
| 9 | 2 | A/B = 4.5 |
| 0 | 3 | A/B = 0.0 |
| 5 | 0 | A/B = Undefined |

## Run locally

```sh
python -m pip install streamlit
python -m streamlit run app.py
```
