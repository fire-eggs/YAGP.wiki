Outputs a list of given ("first") names and counts, most frequent listed first. The resulting list could help identify opportunities for further research, problem entries, and is interesting trivia in itself!

```
private static void Recipe(Forest f)
{
    Dictionary<string, int> nameCount = new Dictionary<string, int>();
    foreach (var person in f.AllPeople)
    {
        var given = person.Given.ToLower(); // ignore variations in capitalization
        if (nameCount.ContainsKey(given))
            nameCount[given] = ++nameCount[given];  // another instance found
        else
            nameCount.Add(given, 1); // first instance found
    }

    // Output the list with most frequent first
    var sortedList = nameCount.OrderByDescending(d => d.Value).ToList();
    foreach (var keyValuePair in sortedList)
    {
        Console.WriteLine("{0}:{1}", keyValuePair.Value, keyValuePair.Key);
    }
}
```

#### Sample output:

A portion of the output from a random GEDCOM:
```
16:thomas
15:
13:mary
10:elizabeth
10:george
9:samuel
8:john
8:anna
8:mrs
7:sarah
6:robert
6:maria
5:martha
5:ann
5:lars
5:jane
5:mrs.
4:isaac
4:knut
3:rachel
3:ingeborg
3:unkown
```
Note how 15 people have no given name; 13 people the "name" mrs/mrs. and the misspelling of "unknown".

[Cookbook](https://github.com/fire-eggs/YAGP/wiki/cookbook)

[Recipes](https://github.com/fire-eggs/YAGP/wiki/recipes)

