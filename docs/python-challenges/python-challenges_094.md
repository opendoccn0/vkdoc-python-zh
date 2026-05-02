# **递归终止**

**if** len(remaining) == 0:

**return** {prefix}

candidates = set()

**for** i, current_char **in** enumerate(remaining):

new_prefix = prefix + current_char

new_remaining = remaining[0:i] + remaining[i + 1:]



