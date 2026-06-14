Create a Python module that takes in an arbitrary list of instructions in a file containing a natural language and outputs working code. Call this file english.py.

An example of how the code should work is given below:

naturalLangCode.md:

```md
Make the following run for 69420 steps:
- Display "hello (some integer)" on the screen where (some integer) is the iteration count.
- Ask the user for some string input.
- If the user inputs "END" (all uppercase), exit the loop.
```

By running `python english.py naturalLangCode.md`, the following file should be generated:

```python
for i in range(69420):
    print("hello", i)
    if (input()) == "END":
        break

```

---
Coding this module probably requires the use of an LLM. You may refer to the OpenAI Python API library documentation at the following link: https://developers.openai.com/api/reference/python
