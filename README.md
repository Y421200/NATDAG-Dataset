# NATDAG Ground Truth Dataset

## Dataset Overview

This dataset is designed for automated NatSpec comment generation in Solidity smart contracts. It contains **5,610 comment records** from **51 Solidity projects**, covering **4,732 distinct code entities**.

The dataset includes four NatSpec tags: `@notice`, `@dev`, `@param`, and `@return`, and covers four types of code entities: functions, contracts, state variables, and events.

Each record consists of a Solidity code entity, a NatSpec tag, and its corresponding reference comment. An entity may have multiple records associated with different tags or multiple comment spans.

## Dataset Structure

```text
NATDAG-Dataset/
├── README.md
├── notice.jsonl
├── dev.jsonl
├── param.jsonl
└── return.jsonl
```

Each JSONL file contains reference comments associated with the corresponding NatSpec tag. Each line represents one JSON record.

## Dataset Statistics

| NatSpec Tag | Records |
|---|---:|
| `@notice` | 2,566 |
| `@dev` | 1,353 |
| `@param` | 872 |
| `@return` | 819 |
| **Total** | **5,610** |

| Code Entity Type | Records |
|---|---:|
| Function | 4,025 |
| Contract | 669 |
| State Variable | 648 |
| Event | 268 |

## Data Format

Each record contains the following fields:

| Field | Description |
|---|---|
| `sample_id` | Unique identifier assigned to each record. |
| `project_name` | Name of the source project. |
| `entity_type` | Type of the Solidity code entity. |
| `entity_name` | Fully qualified name of the code entity, including its signature where applicable. |
| `natspec_tag` | NatSpec tag associated with the record. |
| `source_code` | Solidity source code corresponding to the target entity (for contracts, the full contract). |
| `ground_truth` | Reference comment text for the target entity and tag. |
| `tag_name` | Parameter or return variable name, where applicable (`@return` with no named variable uses the return position index). |
| `file_path` | Relative path of the source file. |
| `source_start_line` | Starting line of the target declaration in the source file. |

## Usage

The dataset is provided in JSONL format. Each line represents one record and can be loaded using standard JSON processing libraries.

```python
import json

with open("notice.jsonl", "r", encoding="utf-8") as f:
    records = [json.loads(line) for line in f]

print(len(records))
```

The other JSONL files can be loaded in the same way.
