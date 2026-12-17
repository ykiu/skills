---
name: bonsai
description: Fix redundancies across the codebase
user-invocable: true
disable-model-invocation: true
argument-hint: Target files
---

A redundancy is a notion expressed in multiple ways across the codebase.
Find and fix a redundancy by following the steps below.

### Step 0: Look for target files

Target files may or may not be explicitly provided as arguments.

<target-files>
$ARGUMENTS

</target-files>

If not provided, list files that potentially have redundancy. Redundancy often appears in:

- Implementations of the same interface
- Backend and frontend code concerned with the same type of object/model/table

### Step 1: Look for the commonalities

Look for similar concepts that appear multiple times across the target files. Don't try to just extract common utilities that share similar signatures. Rather, try to find the underlying constructs that are common to the target files, even if they have different signatures/implementations.

### Step 2: Look for the differences

Look for differences that hinder abstraction. Reason about the intent behind those differences. Then, interview the user to confirm your understanding, or ask for clarification.

### Step 3: Confirm the intent

If the underlying intent is the same but it is expressed in different ways:

- if the code could be unified without changing its behavior, plan to unify the code.
- if unifying the code would result in a behavioral change, ask the user whether the change is acceptable.

### Step 4: Design an abstraction

Then, think hard to come up with an abstraction that is capable of expressing the original usecases.

Guildelines:

- if an interface has more than three properties, consider an abstraction at a higher level.
