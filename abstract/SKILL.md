---
name: abstract
description: A skill for come up with an abstraction.
user-invocable: true
argument-hint: Target files
---

## Planning a new abstraction

<target-files>
$ARGUMENTS

</target-files>

### Step 1: Look for the commonalities

Look for similar concepts that could be generalized across multiple files.
Don't try to just extract common utilities that share similar signatures. Rather, try to find the underlying constructs that are common to the target files, even if they have different signatures/implementations.

### Step 2: Look for the differences

Look for differences that hinder abstraction. Reason about the intent behind those differences. Then, interview the user to confirm your understanding, or ask for clarification.

### Step 3: Confirm the intent

If the underlying intent is the same but it is expressed in different ways:

- if the code could be unified without changing its behavior, plan to unify the code.
- if unifying the code would result in a behavioral change, ask the user whether the change is acceptable.

### Step 4: Come up with an abstraction

Then, think hard to come up with an abstraction that is capable of expressing the original usecases.

Guildelines:

- if an interface has more than three properties, consider an abstraction at a higher level.
