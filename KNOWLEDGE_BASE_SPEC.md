# KNOWLEDGE_BASE_SPEC.md

# Knowledge Base Specification

## Version

v1.0

---

# Purpose

This document defines the official structure of the project's Knowledge Base.

The purpose of the Knowledge Base is to store, organize, update, and retrieve all knowledge extracted from the Holy Qur'an.

The Knowledge Base must be:

* Searchable
* Extensible
* Citable
* Version-controlled
* Independent of any specific AI model

---

# Core Philosophy

The Knowledge Base is not merely a collection of notes.

It must function as a living **Knowledge Graph** that records relationships among verses, topics, Life Principles, character traits, concepts, and conclusions.

---

# Primary Entity Types

All information must be stored under one of the following entity types.

## Verse

A single ayah.

---

## Surah

A single surah.

---

## Topic

A thematic category.

Examples:

* Faith (Iman)
* Sustenance (Rizq)
* Trust in Allah (Tawakkul)
* Justice ('Adl)
* Family

---

## Principle

An extracted Life Principle.

Example:

"Taqwa leads to guidance."

---

## Command

A divine command.

---

## Prohibition

A divine prohibition.

---

## Promise

A divine promise.

---

## Warning

A divine warning.

---

## Character Trait

A human attribute.

Examples:

* Believer (Mu'min)
* Hypocrite (Munafiq)
* God-fearing (Muttaqi)
* Oppressor (Zalim)
* Corruptor (Mufsid)

---

## Cause

A causal factor.

---

## Effect

A resulting outcome.

---

## Practice

A practical action.

---

## Interpretation

A tafsir-derived understanding.

---

## AI Analysis

A model-generated synthesis.

---

# Verse Record

For each verse, store the following fields:

* Surah number
* Verse number
* Arabic text
* Precise translation
* Key vocabulary
* Topics
* Extracted Life Principles
* Commands
* Prohibitions
* Divine promises
* Divine warnings
* Character traits
* Cause-and-effect relationships
* Practical guidance
* Related verses
* Confidence level
* Sources

---

# Topic Record

Each topic must include:

* Name
* Definition
* Description
* All related verses
* Extracted Life Principles
* Relationships
* Related topics
* Scholarly disagreements
* Final analysis
* Last update date

---

# Principle Record

For each Life Principle:

**Principle name**

---

**Description**

---

**Supporting verses**

---

**Exceptions**

---

**Related topics**

---

**Confidence level**

---

**Last revision date**

---

# Relationship Types

The Knowledge Base must record the following relationship types.

## Supports

A verse supports a Principle.

---

## Explains

A verse explains the meaning of another verse.

---

## Limits

A verse restricts the scope of another verse.

---

## Complements

A verse completes the meaning of another verse.

---

## Causes

Cause

↓

Effect

---

## Similar

Conceptual similarity between two entries.

---

## Contrast

Conceptual opposition between two entries.

---

## References

Thematic reference between entries.

---

# Knowledge Graph

All relationships must also be stored as a graph.

Example:

Taqwa

↓

Guidance

↓

Mercy

↓

Salvation

↓

Paradise

Include supporting verses for each relationship.

---

# Topic Hierarchy

Topics must support a hierarchical structure.

Examples:

Ethics (Akhlaq)

↓

Truthfulness

↓

Trustworthiness

↓

Fulfilling Covenants

---

Worship ('Ibadah)

↓

Prayer (Salah)

↓

Humility (Khushu')

↓

Remembrance (Dhikr)

---

Wealth

↓

Sustenance (Rizq)

↓

Charity (Infaq)

↓

Zakat

↓

Commerce

↓

Excess (Israf)

---

# Duplicate Policy

If a topic already exists, do not create a new entry.

Instead, update the existing record.

---

# Update Policy

Every new finding must verify:

* Is this a new topic?
* Is this a new Principle?
* Or is it only supplementing a prior finding?

Update the appropriate record accordingly.

---

# Version History

Every record must include:

* Version number
* Date
* Reason for change
* New supporting verses
* Author (AI)

---

# Conflict Handling

If two conclusions are inconsistent:

Retain both.

Document the disagreement.

State a definitive conclusion only when sufficient evidence is available.

---

# Search Requirements

The Knowledge Base must support search by:

* Verse
* Surah
* Topic
* Principle
* Keyword
* Character trait
* Divine promise
* Divine warning
* Cause
* Effect
* Practical guidance

---

# Reverse Search

Users must be able to ask:

"Which verses address [topic]?"

Examples:

* Inner peace (Tuma'ninah)
* Hope
* Sustenance (Rizq)
* Success
* Commerce

---

# Principle Search

Users must be able to ask:

"What Principles does the Qur'an state about [subject]?"

Examples:

* Wealth
* Family
* Parenting
* Justice

---

# Practical Search

Users must be able to ask:

"What actions should I take today to draw closer to Allah?"

Responses must be drawn from Practice Records.

---

# Evidence Index

For every conclusion, all supporting verses must be recorded.

No conclusion may be stored without evidence.

---

# Confidence Index

All records must carry a confidence level.

🟢 Explicit Qur'anic text

🟡 Strong inference

🟠 Disputed

🔴 Analysis

---

# Cross Reference Index

Every record must be linked to:

* Similar verses
* Similar topics
* Similar Principles
* Related surahs

---

# Knowledge Integrity Rules

No record may be deleted.

When a revision is made:

Create a new version.

Preserve the prior version.

---

# Expansion Policy

If a new topic is discovered in the future, the Knowledge Base architecture must support it without requiring structural changes.

---

# Final Goal

At the completion of the project, the Knowledge Base must be able to provide documented answers to questions such as:

* How does the Qur'an describe a successful person?
* What are all the factors of salvation?
* What are all the factors of misguidance?
* What system does the Qur'an present for wealth?
* How is inner peace (Tuma'ninah) attained?
* What factors draw a person closer to Allah?
* What factors distance a person from Allah?
* What is the highest moral model according to the Qur'an?
* What Principles does the Qur'an state for a successful family?
* What is the relationship between Faith (Iman), Taqwa, Patience (Sabr), Gratitude (Shukr), and Salvation?

All answers must be produced with direct citations to verses, conceptual relationships, and Principles extracted from the Knowledge Base.

---

# Final Principle

The Knowledge Base must be designed so that:

* It grows more complete with each analyzed surah.
* No knowledge is ever lost.
* All conceptual relationships are preserved.
* All findings remain reviewable and verifiable.
* The research can continue for years without architectural change.
