# Dataset

**Name:** NLBSE'24 issue report classification dataset

**Taken from:** https://github.com/nlbse2024/issue-report-classification (folder `data`)

**Downloaded on:** 27 December 2026. The files have not been changed.

| File | Issues | Original file |
|---|---|---|
| `issues_train.csv` | 1,500 | [issues_train.csv](https://github.com/nlbse2024/issue-report-classification/blob/main/data/issues_train.csv) |
| `issues_test.csv` | 1,500 | [issues_test.csv](https://github.com/nlbse2024/issue-report-classification/blob/main/data/issues_test.csv) |

## Columns

| Column | Meaning |
|---|---|
| `repo` | The GitHub project the issue comes from |
| `created_at` | The date and time the issue was opened |
| `label` | The class: `bug`, `feature` or `question` |
| `title` | The title of the issue |
| `body` | The main text of the issue |

The issues come from React, TensorFlow, VS Code, Bitcoin and OpenCV. Each file has 500 issues per class.

## Credit

The dataset belongs to its authors. It is copied here only for coursework, and the original repository does not state a licence.

Kallis, R., Colavito, G., Al-Kaswan, A., Pascarella, L., Chaparro, O. and Rani, P. (2024) 'The NLBSE'24 tool competition', *Proceedings of the 3rd International Workshop on Natural Language-based Software Engineering (NLBSE'24)*. Available at: https://ojcchar.github.io/files/30-nlbse24-tools.pdf
