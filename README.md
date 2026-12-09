<p align="center">
  <img src="assets/logo.png" alt="SAP Procurement Process Knowledge Base" width="128" />
</p>

<h1 align="center">SAP Procurement Process Knowledge Base</h1>

<p align="center">Internal Markdown reference for SAP purchasing and related enterprise processes. Confirm every step in the current system before use.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="Docs" src="https://img.shields.io/badge/Docs-SAP-083FA1?style=flat-square" />
  <img alt="version" src="https://img.shields.io/badge/version-n%2Fa-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-reference-334155?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

This repository is an internal operations reference. It collects SAP process notes for purchasing, sales, master data, MRP, contracts, engineering change, release, reporting, and output management. It is not an executable application, and it does not replace the live system, role authorizations, or formal work instructions.

Field names, organization values, authorizations, and status flows depend on the target SAP configuration. Where a note and the system disagree, stop and follow the system.

### What it does

- Stores one process per Markdown file under `docs/`.
- A process file is expected to cover purpose and scope, prerequisites, steps, important fields, a Mermaid flow where the source material supports one, a result check, and cautions.
- File names follow the existing pattern `sequence-topic-transaction.md`, or the name already used in that folder.
- `CHANGELOG.md` records documentation rounds. `UPDATE_PROMPT.md` is the maintainer checklist for adding or revising processes. It is not an operator manual.
- `docs/reporting/03-transaction-code-reference.md` is the in-tree transaction reference. Custom codes such as `/JA41/...` and `ZMMKONDITIONEN` are company-specific and must be confirmed in the target system.
- Company names, personal names, brands, mail addresses, telephone numbers, local paths, sites, historical vendor numbers, and identifiable configuration values are not supposed to be written into the procedures.

### Repository layout

| Area | Path | Examples of transactions named in the files |
|---|---|---|
| Sales and returns | `docs/sales/` | `VD01`, `VA21`, `VA01` |
| Purchasing | `docs/purchasing/` | `ME41`, `ME49`, `ME51N`, `ME21N`, `ME57`, `ME11` |
| Expediting | `docs/purchasing-communications/` | `ME91F`, `ME92F`, `ME91A`, `ME92K` |
| MRP | `docs/material-planning/` | `MD04`, `MD06`, `MD51`, `ME01` |
| Material master | `docs/material-master/` | plant view extension |
| Supplier master | `docs/supplier-master/` | `XK01`, `MK01`, `MK02` |
| Supplier quality and returns | `docs/supplier-quality/`, `docs/supplier-returns/` | quality work item, return order |
| Contracts | `docs/contracts/` | `ME31K`, `/JA41/M_REPKONTRAKT` |
| Variant configuration | `docs/vc/` | hose variant configuration |
| PDM and engineering change | `docs/pdm/` | `CC01`, `MM01`, `CS01`, `CS02`, `CV02N` |
| Release | `docs/release-strategy/` | `CL20N`, `ME54N`, `ME55`, `ME28`, `ME29N` |
| Inventory analysis | `docs/analysis/` | `/JA41/XYZ_01`, `MC40`, `MC41` |
| Reporting | `docs/reporting/` | ALV layout, document search |
| Output management | `docs/output-management/` | DOM monitors, `NACE` |
| Standard texts | `docs/text-management/` | `SO10` |
| Shipping | `docs/shipping/` | `VL01NO` |
| User settings | `docs/user-settings/` | `SU3`, workflow substitute |

Root files besides this README: `CHANGELOG.md`, `UPDATE_PROMPT.md`, `VALIDATION.md`. There is no application source tree.

### Requirements

- A Markdown reader is enough to use the notes.
- Executing a process requires access to the relevant SAP system and the authorizations of the role. Those are outside this repository.
- A transaction code in the index does not mean the current user is allowed to run it.

### Quick start

1. Open the folder for the business area in the table above.
2. Read the prerequisites, organizational scope, fields, and cautions in that file before entering the transaction.
3. After the transaction, check the document status, release status, output, or follow-on document named in the note.
4. If the screen differs from the note, do not force the old steps. Record the difference and have the process owner confirm it.
5. Maintainers update the process file, the links, and `CHANGELOG.md`. `UPDATE_PROMPT.md` states the expected file contents and the anonymization rules.

### Notes

- `VALIDATION.md` reports an earlier check of 35 process files and 35 Mermaid diagrams. The `docs/` tree now contains more procedure files. Treat `VALIDATION.md` as a point-in-time note, not as the current inventory.
- Steps that delete data, overwrite prices, release documents, post stock, create invoices, or change authorizations need the approval control required by internal policy. The notes are not that policy.
- This repository has no `LICENSE` file. Do not assume the text may be redistributed.

<a id="readme-de"></a>

## Deutsch

### Überblick

Dieses Repository ist eine interne Arbeitsreferenz. Es sammelt SAP-Prozessnotizen zu Einkauf, Vertrieb, Stammdaten, Disposition, Kontrakten, Engineering Change, Freigabe, Berichtswesen und Ausgabesteuerung. Es ist keine ausführbare Anwendung und ersetzt weder das laufende System noch Rollenberechtigungen oder formale Arbeitsanweisungen.

Feldnamen, Organisationswerte, Berechtigungen und Statusfolgen hängen von der jeweiligen SAP-Konfiguration ab. Weicht eine Notiz vom System ab, ist das System maßgeblich.

### Funktionsumfang

- Je Prozess liegt eine Markdown-Datei unter `docs/`.
- Eine Prozessdatei soll Zweck und Geltungsbereich, Voraussetzungen, Schritte, wichtige Felder, soweit die Quelle es hergibt ein Mermaid-Diagramm, eine Ergebnisprüfung und Hinweise enthalten.
- Dateinamen folgen dem vorhandenen Muster `laufendeNummer-thema-transaktion.md` oder dem bereits im Ordner verwendeten Namen.
- `CHANGELOG.md` protokolliert Dokumentationsrunden. `UPDATE_PROMPT.md` ist die Checkliste für Pflegekräfte beim Ergänzen oder Überarbeiten. Es ist keine Bedienungsanleitung für Anwender.
- `docs/reporting/03-transaction-code-reference.md` ist die Transaktionsreferenz im Baum. Kundeneigene Codes wie `/JA41/...` und `ZMMKONDITIONEN` sind unternehmensspezifisch und im Zielsystem zu bestätigen.
- Firmennamen, Personennamen, Marken, E-Mail-Adressen, Telefonnummern, lokale Pfade, Standorte, historische Lieferantennummern und erkennbare Konfigurationswerte sollen nicht in die Abläufe geschrieben werden.

### Repository-Struktur

| Bereich | Pfad | In den Dateien genannte Transaktionsbeispiele |
|---|---|---|
| Vertrieb und Retouren | `docs/sales/` | `VD01`, `VA21`, `VA01` |
| Einkauf | `docs/purchasing/` | `ME41`, `ME49`, `ME51N`, `ME21N`, `ME57`, `ME11` |
| Mahnung und Rückfrage | `docs/purchasing-communications/` | `ME91F`, `ME92F`, `ME91A`, `ME92K` |
| Disposition | `docs/material-planning/` | `MD04`, `MD06`, `MD51`, `ME01` |
| Materialstamm | `docs/material-master/` | Erweiterung der Werkssicht |
| Lieferantenstamm | `docs/supplier-master/` | `XK01`, `MK01`, `MK02` |
| Lieferantenqualität und Retouren | `docs/supplier-quality/`, `docs/supplier-returns/` | Qualitätsworkitem, Retourenauftrag |
| Kontrakte | `docs/contracts/` | `ME31K`, `/JA41/M_REPKONTRAKT` |
| Variantenkonfiguration | `docs/vc/` | Schlauch-Variantenkonfiguration |
| PDM und Engineering Change | `docs/pdm/` | `CC01`, `MM01`, `CS01`, `CS02`, `CV02N` |
| Freigabe | `docs/release-strategy/` | `CL20N`, `ME54N`, `ME55`, `ME28`, `ME29N` |
| Bestandsanalyse | `docs/analysis/` | `/JA41/XYZ_01`, `MC40`, `MC41` |
| Berichtswesen | `docs/reporting/` | ALV-Layout, Belegsuche |
| Ausgabesteuerung | `docs/output-management/` | DOM-Monitor, `NACE` |
| Standardtexte | `docs/text-management/` | `SO10` |
| Versand | `docs/shipping/` | `VL01NO` |
| Benutzereinstellungen | `docs/user-settings/` | `SU3`, Workflow-Vertretung |

Neben dieser README liegen im Stammverzeichnis `CHANGELOG.md`, `UPDATE_PROMPT.md` und `VALIDATION.md`. Einen Anwendungsquellbaum gibt es nicht.

### Voraussetzungen

- Zum Lesen genügt ein Markdown-Betrachter.
- Das Ausführen eines Prozesses erfordert Zugang zum betreffenden SAP-System und die Berechtigungen der Rolle. Beides liegt außerhalb dieses Repositorys.
- Ein Transaktionscode im Index bedeutet nicht, dass der aktuelle Benutzer ihn ausführen darf.

### Schnellstart

1. Den Ordner des Geschäftsbereichs in der Tabelle öffnen.
2. Vor dem Aufruf der Transaktion Voraussetzungen, Organisationsbereich, Felder und Hinweise in der Datei lesen.
3. Danach Belegstatus, Freigabestatus, Ausgabe oder den in der Notiz genannten Folgebeleg prüfen.
4. Weicht das Bild von der Notiz ab, die alten Schritte nicht erzwingen. Die Abweichung festhalten und vom Prozessverantwortlichen bestätigen lassen.
5. Pflegekräfte aktualisieren die Prozessdatei, die Verweise und `CHANGELOG.md`. `UPDATE_PROMPT.md` nennt den erwarteten Dateiinhalt und die Anonymisierungsregeln.

### Hinweise

- `VALIDATION.md` dokumentiert eine frühere Prüfung von 35 Prozessdateien und 35 Mermaid-Diagrammen. Unter `docs/` liegen inzwischen mehr Ablaufdateien. `VALIDATION.md` ist eine Momentaufnahme, keine aktuelle Bestandszählung.
- Schritte, die Daten löschen, Preise überschreiben, Belege freigeben, Bestand buchen, Rechnungen erzeugen oder Berechtigungen ändern, unterliegen der intern vorgeschriebenen Freigabekontrolle. Die Notizen sind nicht diese Richtlinie.
- Dieses Repository enthält keine `LICENSE`-Datei. Eine Weitergabe des Textes ist nicht vorauszusetzen.

<a id="readme-zh"></a>

## 中文

### 概述

本仓库是内部操作参考，汇集采购、销售、主数据、MRP、合同、工程变更、审批、报表和输出管理方面的 SAP 流程说明。它不是可执行程序，也不能代替现行系统、角色权限或正式作业指导书。

字段、组织值、权限和状态流取决于目标 SAP 配置。说明与系统不一致时，以系统为准并停止按旧说明操作。

### 功能

- `docs/` 下每个流程一份 Markdown 文件。
- 流程文件应包含目的与适用范围、前提、步骤、关键字段；来源材料支持时附 Mermaid 流程图、结果检查和注意事项。
- 文件名沿用现有形式 `序号-主题-事务码.md`，或该目录中已经使用的名称。
- `CHANGELOG.md` 记录文档整理轮次。`UPDATE_PROMPT.md` 是维护人员增补或修订流程时的检查清单，不是操作手册。
- `docs/reporting/03-transaction-code-reference.md` 是目录内的事务码参考。`/JA41/...` 和 `ZMMKONDITIONEN` 等自定义代码须在目标系统中确认。
- 流程中不应写入公司名称、人员姓名、品牌、电子邮箱、电话、本地路径、地点、历史供应商编号以及可识别的配置值。

### 仓库结构

| 领域 | 路径 | 文件中出现的事务码示例 |
|---|---|---|
| 销售与退货 | `docs/sales/` | `VD01`, `VA21`, `VA01` |
| 采购 | `docs/purchasing/` | `ME41`, `ME49`, `ME51N`, `ME21N`, `ME57`, `ME11` |
| 催交与沟通 | `docs/purchasing-communications/` | `ME91F`, `ME92F`, `ME91A`, `ME92K` |
| 物料计划 | `docs/material-planning/` | `MD04`, `MD06`, `MD51`, `ME01` |
| 物料主数据 | `docs/material-master/` | 扩展到工厂视图 |
| 供应商主数据 | `docs/supplier-master/` | `XK01`, `MK01`, `MK02` |
| 供应商质量与退货 | `docs/supplier-quality/`, `docs/supplier-returns/` | 质量工作项、退货订单 |
| 合同 | `docs/contracts/` | `ME31K`, `/JA41/M_REPKONTRAKT` |
| 变式配置 | `docs/vc/` | 软管变式配置 |
| PDM 与工程变更 | `docs/pdm/` | `CC01`, `MM01`, `CS01`, `CS02`, `CV02N` |
| 审批策略 | `docs/release-strategy/` | `CL20N`, `ME54N`, `ME55`, `ME28`, `ME29N` |
| 库存与消耗分析 | `docs/analysis/` | `/JA41/XYZ_01`, `MC40`, `MC41` |
| 报表 | `docs/reporting/` | ALV 布局、凭证搜索 |
| 输出管理 | `docs/output-management/` | DOM 监控、`NACE` |
| 标准文本 | `docs/text-management/` | `SO10` |
| 发运 | `docs/shipping/` | `VL01NO` |
| 个人设置 | `docs/user-settings/` | `SU3`、工作流代理人 |

根目录除本 README 外还有 `CHANGELOG.md`、`UPDATE_PROMPT.md` 和 `VALIDATION.md`。没有应用程序源代码树。

### 环境要求

- 阅读说明只需要 Markdown 阅读器。
- 执行流程需要相应 SAP 系统的访问权限和角色授权，这些都不在本仓库内。
- 索引中有某个事务码，并不表示当前用户有权执行它。

### 快速开始

1. 按上表打开对应业务目录。
2. 进入事务前阅读该文件中的前提、组织范围、字段和风险提示。
3. 操作后按说明检查凭证状态、审批状态、输出或后续单据。
4. 界面与说明不一致时，不要强行按旧步骤操作。记录差异并由流程负责人确认。
5. 维护人员应更新流程文件、链接和 `CHANGELOG.md`。`UPDATE_PROMPT.md` 规定了预期的文件内容和匿名化规则。

### 说明

- `VALIDATION.md` 记录的是较早一次检查：35 个流程文件和 35 个 Mermaid 图。当前 `docs/` 中的流程文件已经更多。该文件是当时的检查记录，不是现行清单。
- 涉及删除、覆盖价格、放行、库存过账、开票或变更权限的步骤，须遵守内部制度要求的审批控制。这些说明本身不是该制度。
- 本仓库没有 `LICENSE` 文件。不要假定文本可以再分发。
