---
name: liteparse-pdf
description: Use when a PDF (or a folder of PDFs) must be converted to Markdown or JSON with the liteparse CLI (`lit`) and the ocria-nano OCR model — including scanned PDFs that need OCR, batch directory conversion, or reading PDF text from Python via LiteParse. PDF를 Markdown/JSON으로 변환, 스캔 PDF OCR, 디렉터리 일괄 변환, liteparse, lit parse, ocria-nano 요청에 사용한다. Not for DRM-protected or password-protected documents, nor for Office files.
allowed-tools: Bash, Read
---

# liteparse 로 PDF 변환

`liteparse`(CLI 명령 `lit`)는 PDF를 Markdown·JSON으로 바꾸는 도구다. OCR 백엔드는
`ocria-nano`(ONNX Runtime 기반, 모델+런타임 약 60~75MB)를 쓴다. Windows·WSL·Ubuntu 모두 동일하다.

## 사용 경계

- 일반(비-DRM) PDF 변환에 쓴다.
- DRM·암호가 걸린 PDF 는 변환되지 않을 수 있다. 이 경우 사용자에게 알리고 다른 방법을 안내한다.
- 변환 결과는 원본을 수정하지 않는다. 출력은 항상 별도 파일로 쓴다.

## 0. 라이선스 확인 (모델을 받기 전에)

`ocria-nano` 모델은 오픈소스가 아니라 OCRia-nano-1 Model License(수정된 OpenRAIL-M, LlamaIndex)를 따른다.
**본인·소속 기관의 전년도 매출 또는 누적 투자·차입이 200만 달러를 넘으면 개인 사용·연구 목적 외에는 사용할 수 없고,
규모와 무관하게 문서 파싱/OCR 경쟁 서비스에는 쓸 수 없다**(원문: 이 플러그인의 `licenses/OCRia-nano-1-LICENSE.txt`, Attachment A).

- `lit models pull ocria-nano`를 처음 실행하기 전에 사용자에게 이 조건을 알리고, 업무·회사 용도라면 허용 여부를 확인받는다. 확인 없이 모델을 받지 않는다.
- 허용되지 않거나 불확실하면 모델을 받지 않는다. 텍스트 레이어 PDF 는 `--no-ocr`, 스캔본은 `--ocr-backend tesseract`를 쓴다.
- `liteparse`(Apache-2.0), ONNX Runtime(MIT)은 별도 라이선스이며 위 제한과 무관하다.

## 1. 설치 확인 (처음 한 번)

```bash
command -v lit >/dev/null 2>&1 || pip install liteparse
lit models pull ocria-nano      # 모델 + ONNX Runtime, 약 60~75MB
```

- `lit`이 PATH 에 없으면 `python3 -m pip install --user liteparse` 후 `~/.local/bin`을 확인한다.
- 프록시 환경에서 `pip`/모델 다운로드가 인증서 오류로 실패하면 실제 오류를 그대로 보고한다. 인증서 검증을 끄는 식으로 우회하지 않는다.
- 모델 다운로드(huggingface)는 `error sending request`로 매번 다른 파일에서 끊길 수 있고 이어받기가 없다. 같은 명령을 몇 번 재시도하고, `lit models list`로 설치 여부를 확인한다. 계속 실패하면 아래 `--no-ocr`로 텍스트 PDF 만 먼저 처리한다.
- 모델이 이미 받아져 있으면 `lit models pull`은 다시 받지 않아도 된다. 필요하면 `lit models --help`로 목록 명령을 확인한다.

## 2. 변환

```bash
# PDF → Markdown
lit parse document.pdf --format markdown -o output.md

# PDF → JSON
lit parse document.pdf --format json -o output.json

# 디렉터리 일괄 변환 (입력 디렉터리 → 출력 디렉터리)
lit batch-parse ./input ./output --format markdown
```

텍스트 레이어가 있는 PDF 는 OCR 이 필요 없다. `--no-ocr`을 붙이면 모델 없이도 빠르게 변환된다(실측 ms 단위).
`--ocr-backend`를 주지 않으면 모델을 받은 뒤엔 `ocria-nano`, 아니면 `tesseract`로 동작한다.
스캔본(텍스트 레이어 없음)은 `--no-ocr`을 쓰지 않는다(쓰면 빈 결과가 나온다).
`ocria-nano`는 `--ocr-language` 없이도 영어·한글이 섞인 스캔본을 인식한다(실측 약 0.25초/페이지).
실제 문서 페이지를 흐리게·기울여 스캔처럼 만든 PDF 로 측정하니 원본 텍스트 레이어 대비 영어 논문 99.5%, 한글 중심 문서 95.4% 일치했다(공백 제외, 페이지당 약 0.6초).
단 한글 띄어쓰기가 사라질 수 있다("한글 인식 테스트" → "한글인식테스트"). 한글 결과는 원본과 대조한다.

절차:

1. 입력 경로가 실제 PDF 인지 확인한다(`ls -l`). 경로에 공백이 있으면 따옴표로 감싼다.
2. 출력은 입력 옆이 아니라 사용자가 지정한 위치, 없으면 작업 디렉터리의 `output/`에 둔다. 기존 파일을 덮어쓰기 전에 존재 여부를 확인한다.
3. 변환 후 결과 파일이 비어 있지 않은지 `wc -c`로 확인하고, 앞부분만 읽어 품질(표·제목·한글 깨짐)을 점검한다. 큰 결과는 통째로 읽지 않는다.
4. 사용자에게는 출력 경로와 점검 결과를 알린다. 페이지가 많으면 요약이나 일부만 인용한다.

## 3. Python 에서 직접 사용

```python
from liteparse import LiteParse, models

models.pull("ocria-nano")          # 최초 1회

parser = LiteParse(
    ocr_backend="ocria-nano",
    output_format="markdown",      # 또는 "json"
)
result = parser.parse("document.pdf")
print(result.text)
```

## 알려진 한계 (논문 PDF 7편 실측)

- 제목·절 번호·페이지 구분(`-----`)·`<sup>` 저자 각주는 잘 나온다. 변환은 논문 1편(30~70쪽)에 2~7초.
- **그래프가 가짜 표로 변환된다.** 축 눈금(`| 0.4 | 0.4 |`)이 Markdown 표로 나온다. 실험 결과 표와 섞이므로 표 값은 반드시 원문 PDF 와 대조한다.
- **그림 파일은 저장되지 않는다.** `![](img_p1_1.png)` 참조만 남고 이미지 파일은 생기지 않는다.
- 수식은 대부분 평문으로 나오고 일부만 LaTeX(`$\mathcal{B}$`)로 나온다. 수식 정확성이 필요하면 쓰지 않는다.
- 악센트 글자가 분리될 수 있다("Gödel" → "Godel ¨"). 인명·고유명사는 검색 전에 확인한다.

## 문제 해결

| 증상 | 확인 |
| --- | --- |
| `lit: command not found` | 설치 후 PATH(`~/.local/bin`) 확인, 가상환경이면 활성화 |
| 모델 관련 오류 | `lit models pull ocria-nano` 재실행 |
| 결과가 비었거나 깨짐 | 스캔본/DRM 여부 확인. 스캔본이면 `--no-ocr`을 빼고 재실행 |
| 일괄 변환 중 일부 실패 | 실패한 파일만 `lit parse`로 단건 재실행해 오류 메시지 확인 |

옵션이 위와 다르게 동작하면 추측하지 말고 `lit --help`, `lit parse --help`로 실제 지원 옵션을 확인한 뒤 따른다.
