Output every pair of people who have the same AFN value.

This recipe can be tweaked to check for any duplication of values, such as UID or RFN.

Also introduced is a utility function to show useful identifying information about a person.

```
static string PersonString(Person p)
{
    // Create a useful string to identify a person
    return string.Format("{0} ({1})[lines {2}-{3}]", 
           p.Name, p.Id, p.Indi.BegLine, p.Indi.EndLine);
}

static void Recipe(Forest f)
{
    bool anyDup = false;
    Dictionary<string,Person> AFNs = new Dictionary<string, Person>();
    foreach (Person p in f.AllPeople)
    {
        // No AFN recorded, skip this person
        if (p.Indi.AFN == null || string.IsNullOrEmpty(p.Indi.AFN.Value))
            continue;

        string afn = p.Indi.AFN.Value;
        if (AFNs.ContainsKey(afn))
        {
            // duplicated AFN
            Console.WriteLine("Duplicated AFN '{0}' shared by \"({1})\" and \"({2})\"", 
                               afn, PersonString(p), PersonString(AFNs[afn]));
            anyDup = true;
        }
        else
        {
            AFNs.Add(afn, p); // record this person as the first instance of this AFN
        }
    }
    if (!anyDup)
        Console.WriteLine("No duplicated AFNs found");
}
```

[Cookbook](https://github.com/fire-eggs/YAGP/wiki/cookbook)

[Recipes](https://github.com/fire-eggs/YAGP/wiki/recipes)
