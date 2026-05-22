# Basic things I didn't know about

**Safe removal:**

- Use rm -i for safety, maybe create an alias with it:
It asks me if I am sure about my decision, very helpful.

**Grep mastering:**

- Use grep -i for case insensitive search, always forget about it;

- Use grep -o to only show the parts that matched a specific pattern.

**Single quotes vs. double quotes:**

- Single quotes ignore everything, but double quotes are looking for patterns!

**More REGEX:**

- Use '^' to match expression that is after the character;

- Use '$' to match expression that is before the character;

- Use '.' to specify that any single character can match, but it has to exist.

**Man:**

- Use man man and inspect sections.

```bash
man printf
man 3 printf
```

**Other info:**

- Use less instead of cat, it's life changing;

- Abuse pipes.

*Demo time! Having fun inside /usr/share/dict/words*

## Challenges:

**Challenge 1: The "cat" Starter**

- Requirement: Find all words in the dictionary that start with the letters
"cat";

- Goal: It should match words like catfish and catalog, but not bobcat or
scatter;

```bash
grep '^cat' /usr/share/dict/words
```

**Challenge 2: The "ing" Ender**

- Requirement: Find all words that end exactly with "ing";

- Goal: It should match running and cooking, but not ingredient or kingdom;

```bash
grep 'ing$' /usr/share/dict/words
```

**Challenge 3: The Exact Match**

- Requirement: Find if the exact word "bash" exists in the dictionary as
a standalone word;

- Goal: It must match only bash. It must not return abash, bashful, or smash;

```bash
grep '^bash$' /usr/share/dict/words
```

**Challenge 4: The 4-Letter Word (Slightly harder)**

- Requirement: Find words that are exactly 4 characters long and start with
"b" and end with "t";

- Goal: Match boot, boat, belt, but not boasting or bet.

```bash
grep '^b..t$' /usr/share/dict/words
```

**Challenge 5: The Boss Fight**

- Requirement: Find all words in the dictionary that are exactly 5 characters
long, start with the letter "a", and have the letter "p" exactly in the middle
(the 3rd letter).

- Goal: It must match words like apple and ample, but it must not match apply
(only 5 letters but 'p' is 2nd/3rd), approve (too long), or maple
(doesn't start with a).

```bash
 grep '^a.p..$' /usr/share/dict/words
```

