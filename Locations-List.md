Output a list of places referenced in the GEDCOM. The resulting list could be used to find spelling errors or inconsistent / incomplete entry of place names.

Because the recipe only shows the *first* record where the location appears, the recipe will need to be run again after any fixes are made.

```
private static void AddLoc(SortedDictionary<string, string> locs, string loc, string recordId)
{
    if (string.IsNullOrEmpty(loc))
        return;

    // Attempt to add a location to our dictionary. If it is already there, do nothing.
    // If the location is new, remember it and the record it appeared in.

    // This eliminates uppercase/lowercase differences. Remove this if you want to track
    // the original strings.
    loc = loc.ToLower();

    if (locs.ContainsKey(loc))
        return;
    locs.Add(loc, recordId);
}

private static void Recipe(Forest f)
{
    // This data structure lets us track a location as the 'key' and the *first* 
    // instance as the 'value'.
    SortedDictionary<string, string> locs = new SortedDictionary<string, string>();

    foreach (var person in f.AllPeople)
    {
        // All person events and attributes may have a location
        // You might want to filter these for particular events/attributes
        foreach (var indiEvent in person.Indi.Events)
        {
            string loc = indiEvent.Place;
            AddLoc(locs, loc, person.Id);
        }
        foreach (var indiEvent in person.Indi.Attribs)
        {
            string loc = indiEvent.Place;
            AddLoc(locs, loc, person.Id);
        }
    }

    // Likewise, marriage events may have a location
    foreach (var aUnion in f.AllUnions)
    {
        foreach (var familyEvent in aUnion.FamRec.FamEvents)
        {
            string loc = familyEvent.Place;
            AddLoc(locs, loc, aUnion.Id);
        }
    }

    // Output the resulting list of locations. By using a SortedDictionary
    // to store them, they are already in sorted order.
    foreach (var loc in locs)
    {
        Console.WriteLine("{0} : {1}", loc.Value, loc.Key);
    }
}
```

#### Sample Output:

Here is a portion of the output from a random GEDCOM:
```
I199 : amsterdam, noord,,,netherlands
I128 : anderstorp,fagre, skaraborg, sweden
I74 : angen vid krak,molltorp,skaraborg,sweden
I74 : angen vid krak,molltorp,sweden
I75 : arnekaar, molltrop, sweden
I47 : arnekarr, molltorp, skaraborg, sweden
I640 : aspenas, sweden
I2151 : aspenas,sweden
I2152 : aspenes,,vastmanland,sweden
I46 : atlantic ocean
I43 : awkley, finningly parish,yorkshire,england
I158 : baltak, skaraborg, sweden
I900 : banckebohl, ransberg, sweden
I200 : batavia republic,amsterdam,noord holland,netherlands
I66 : bently, arksey parish,yorkshire, england
F87 : bently,yorkshire,england
I701 : billeerica, middlesex co, conneticut, usa
I705 : billerica, middlesex co, massachusetts, usa
I42 : blaxton, finningly parish, yorkshire, england
I22 : blaxton, yorkshire, england
I42 : blaxton,yorkshire,england
```
Note the duplicated locations due to extra spaces, and the incorrect spelling and state for "billeerica".


[Cookbook](https://github.com/fire-eggs/YAGP/wiki/cookbook)

[Recipes](https://github.com/fire-eggs/YAGP/wiki/recipes)
