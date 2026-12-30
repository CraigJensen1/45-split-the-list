# Lesson: 45: Split the List

Cheat concern: medium

## Estimated time

~25 minutes

## Goal

Write a C# program that splits a comma-separated line of text and prints each item on its own line.

## Concepts

Split(), string[], foreach, and Trim().

## Instructions (step by step)

Lesson: Split the List. The student writes a C# program that splits a comma-separated line of text and prints each item on its own line.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Ask. The student asks for a list of items separated by commas and reads it as one line. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Split. New idea: Split cuts text at a chosen character and gives back an array of the pieces. Show the date example. The comma itself disappears.
4. Print. A foreach loop prints each piece on its own line.
5. Real input. Have the student type a space after each comma. Recap Trim() from assignment 10 to clean each piece. Ask what appears for "book,,pencil", which gives an empty piece: explaining it is enough.
6. Explain it. Ask the student, in their own words, what Split gives back, and what happens to the commas.

Common mistakes: double quotes and single quotes mixed up in Split, printing the array itself so its type name shows, not storing what Split gives back, a fixed number of items, Trim on the whole line only.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Try input that people really type, such as spaces after commas, and decide what the program should do with it. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Read one line**
   Student must show: The program asks for several items and reads them as one line of text.
3. **Split the line**
   Student must show: Split cuts the line at the commas and the pieces are stored in an array.
4. **Print each item**
   Student must show: A loop prints every item on its own line, without spaces in front.
5. **Test different lines**
   Student must show: The student ran it with one item, with several, and with spaces after the commas.
6. **Explain it**
   Student must show: The student explains in their own words what Split gives back, and what happens to the commas.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 20 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Cutting text into pieces

```csharp
string date = "2027-01-15";
string[] parts = date.Split('-');
Console.WriteLine(parts.Length);
Console.WriteLine(parts[0]);
```

### Going through the pieces

```csharp
string sentence = "good morning class";
foreach (string word in sentence.Split(' '))
    Console.WriteLine("[" + word + "]");
```

### Removing spaces around text

```csharp
string city = "  Provo ";
Console.WriteLine("[" + city.Trim() + "]");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
