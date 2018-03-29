Output a list of people who "should" be dead, but who are not. Namely, identify people who were born more than 100 years ago, and do not have a death event.

The 100 year threshold can be changed depending on your assumptions about life expectancy.

For the resulting records, the recipe gives you the name, ID, line number range, and birth date.

The recipe skips people who have no birth, or birth-date, information. Since the recipe cannot determine when they were born, it cannot inform you if they "should" be dead!

```
static void Recipe(Forest f)
{
    const int YEARS_AGO = 100;   // Set up the threshold date
    DateTime thresh = DateTime.Now.AddYears(-YEARS_AGO);
    GEDDate threshold = new GEDDate(thresh.Day, thresh.Month, thresh.Year);

    foreach (Person p in f.AllPeople)
    {
        // No birth event, skip this person
        if (p.Birth == null)
            continue;

        // No birth date, or problem birthdate, skip this person
        if (p.BirthDate == null || !p.BirthDate.Initialized)
            continue;

        // Person was born too recently, skip
        if (p.BirthDate.JDN > threshold.JDN)
            continue;

        // No death event recorded: it's a zombie!
        if (p.Death == null)
        {
            Console.WriteLine("{0} ({1})[lines {3}-{4}] was born {2} and no death recorded",
                          p.Name, p.Id, p.BirthDate, p.Indi.BegLine, p.Indi.EndLine);
        }
    }
}
```

#### Sample Output

Here is a portion of the output from a (anonymized) random GEDCOM:

```
John Foebourg (I149)[lines 1245-1251] was born 1643 and no death recorded
Jane Hoebois (I150)[lines 1252-1258] was born 1647 and no death recorded
John Joebois (I151)[lines 1259-1265] was born 1665 and no death recorded
John Doeson (I153)[lines 1275-1281] was born 5-Jul-1719 and no death recorded
John Doeson (I155)[lines 1288-1295] was born 1-Apr-1739 and no death recorded
John Loebois (I157)[lines 1305-1311] was born 1730 and no death recorded
Jane Moebois (I160)[lines 1330-1336] was born 1747 and no death recorded
John Yoeton (I161)[lines 1337-1343] was born 1741 and no death recorded
Jane Toeson (I162)[lines 1344-1350] was born 1754 and no death recorded
John Soeton (I163)[lines 1351-1358] was born 1763 and no death recorded
John Noebois (I165)[lines 1369-1376] was born 1691 and no death recorded
Jane Foeson (I166)[lines 1377-1384] was born 1697 and no death recorded
Jane Roebois (I172)[lines 1435-1441] was born 1659 and no death recorded
John Joebourg (I173)[lines 1442-1448] was born 1665 and no death recorded
```

[Cookbook](https://github.com/fire-eggs/YAGP/wiki/cookbook)

[Recipes](https://github.com/fire-eggs/YAGP/wiki/recipes)

