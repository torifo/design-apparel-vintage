[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# FRAY — design-apparel-vintage

> **"Worn with intention"**

A design study exploring a fictional youth apparel brand tailored to the **vintage persona** — eco-conscious, thrift-culture, slow-fashion aesthetic, targeting Japanese creatives aged 22–27.

FRAY is a fictional brand created for this design study. It is not a real brand, store, or product.

## Overview

| | |
|---|---|
| **Brand** | FRAY |
| **Persona** | vintage |
| **Live Site** | [design.apparel-vintage.riumu.net](https://design.apparel-vintage.riumu.net/) |
| **Custom Domain** | `design.apparel-vintage.riumu.net` |

## Design Concept

- **Color**: Oatmeal `#F2EBE0` × terracotta `#8B5C3E` × deep walnut `#3D3028`
- **Typography**: Playfair Display (display) × DM Serif Text (body)
- **Aesthetic**: Letterpress poster × vintage shop shelf
- **UX**: Paper texture overlay, intentionally irregular grid, sepia image filter, text-heavy philosophy section, a thread divider that quivers when plucked

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-apparel-vintage
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-apparel-vintage
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-apparel-vintage`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **apparel persona series**:

| Persona | Brand | Repo |
|---------|-------|------|
| trend | LUEUR | [design-apparel-trend](https://github.com/torifo/design-apparel-trend) |
| street | ARCH | [design-apparel-street](https://github.com/torifo/design-apparel-street) |
| vintage | FRAY | [design-apparel-vintage](https://github.com/torifo/design-apparel-vintage) |
| minimal | FORM | [design-apparel-minimal](https://github.com/torifo/design-apparel-minimal) |

---

<a id="japanese"></a>

# FRAY — design-apparel-vintage（日本語）

> **「意志をまとう」**

若者向けアパレルショップのデザイン研究。**vintageペルソナ**（エコ意識・古着文化・スローファッション・22〜27歳クリエイター）に特化した架空ブランドのサイトです。

FRAYは、このデザイン研究のために作成した架空ブランドです。実在のブランド、店舗、商品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | FRAY（フレイ） |
| **ペルソナ** | vintage |
| **公開URL** | [design.apparel-vintage.riumu.net](https://design.apparel-vintage.riumu.net/) |
| **独自ドメイン** | `design.apparel-vintage.riumu.net` |

## デザインコンセプト

- **カラー**: オートミール × テラコッタ × 深ウォルナット
- **フォント**: Playfair Display（見出し）× DM Serif Text（本文）
- **世界観**: 活版印刷ポスター × 古着屋の棚
- **UX**: 紙テクスチャ、不規則グリッド、セピアフィルター、テキスト重視の哲学セクション、引くとふるえる区切りの糸

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要でGitHub Pages対応

## シリーズ

このリポジトリはアパレル・ペルソナシリーズ4作のうちの1つです。  
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
