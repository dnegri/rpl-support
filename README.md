# RPL codes — support

Trouble reports, issues and requests for the RPL reactor-physics codes:

| Code | What it is | Manual |
|---|---|---|
| **CROMA** | 2-D/3-D MOC lattice and core transport (CPU / GPU) | <https://dnegri.github.io/croma/> |
| **HYBRID** | lattice output → pin-wise / nodal tablesets (`.hbd`) for SPHINCS; `hybrid.make` | — |
| **SPHINCS** | pin-by-pin 3-D core simulator | <https://dnegri.github.io/sphincs/> |

The code repositories are private; this repository is the public place to report and follow problems.
Course material: <https://dnegri.github.io/rpl/education/261216/>

## How to report

**[New issue](../../issues/new/choose)** and pick a form:

- **Bug / trouble** — a crash, a wrong or suspicious result, an error message you cannot resolve.
- **Request** — a feature, an input option, an output, a document you need.
- **Question** — how to do something: ask in **[Discussions → Q&A](../../discussions/categories/q-a)**, not as an issue.

Search the [open and closed issues](../../issues?q=is%3Aissue) first: a closed issue tells which release fixed it.

A good bug report has

1. the code and its **version** (`croma --version`, the `VERSION` line of the `.out`, `hybrid --help` first lines,
   the SPHINCS output header),
2. the **command** you ran and the machine (OS, CPU / GPU),
3. the **error or output**: the last lines of the screen, the `.out` or `.hybrid-make/*.log`,
4. the smallest **input** that shows it, if you may share it.

## Confidential data

Issues and discussions are **public**. Do not attach proprietary design data (real core loading, plant data,
vendor libraries). Reduce the case to something you may share (another enrichment, a single assembly, a
benchmark), or describe it in words and say that a deck is available on request; the developers will
arrange a private channel.

## 한국어 안내

CROMA·HYBRID·SPHINCS 사용 중의 문제, 오류, 요청은 이 저장소의 **Issues**에 양식으로 남겨 주세요
(질문은 **Discussions → Q&A**). 이 저장소는 **공개**되므로 실제 노심 설계 자료 등 독점 자료는 올리지 말고,
공유 가능한 작은 예제로 줄이거나 "덱은 따로 전달 가능"이라고 적어 주세요. 닫힌 이슈에는 수정된 릴리스가
적혀 있습니다.

## Labels

| Label | Meaning |
|---|---|
| `croma` `hybrid` `sphincs` | the code concerned |
| `bug` `request` `docs` | the kind |
| `needs-info` | waiting for the reporter (version, input, output) |
| `confirmed` | reproduced by the developers |
| `fixed` | fixed; the closing comment names the release |
| `wontfix` `duplicate` | closed without a change |
