The question to ask for each rule: does it keep the model's meaning, or does it guess?

1. **Accept.** Case and surrounding spaces don't change the meaning of `"Returns "`. The normalization is safe and easy to test.
2. **Push back.** You're now deciding urgency in code, from a list of synonyms that will never be complete. "Critical" from a customer whose sofa is a week late is not the same as "critical" from one whose crib is broken. If the model keeps inventing values, fix the prompt (or use a schema) instead.
3. **Accept, with logging.** The meaning is clear, but the model didn't follow the format. Count how often it happens: a rising count tells you a prompt or model change made things worse.
4. **Push back hard.** This turns a detectable failure into a silent one. A ticket the model couldn't classify lands in the "other" queue looking exactly like a ticket the model *chose* to put there. Fail, retry or send it to a person, and keep the failure visible.

The general rule: normalize formatting, never guess meaning, and log every fix so you can see how often the model misses. The next article removes most of this work: with structured outputs, values outside the enum can't come back at all.
