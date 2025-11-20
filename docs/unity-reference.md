# SoB Unity App - Key Patterns to Port

## Campaign Data Structure (from CampaignData.cs)
```csharp
class CampaignData {
    List<TownData> towns;
    List<MineData> mines;
    // Additional fields...
}

class TownData {
    string name;
    int gold;
    // Town-specific fields...
}
```

## Dice Rolling Logic (from DieRoller.cs)
```csharp
int Roll(int sides) {
    return Random.Range(1, sides + 1);
}
```

## UI Pattern (from TownTable.cs)
- Rows represent individual entries
- populateUI() binds data to table
- Save triggers data serialization

## Data Persistence
- Unity: JsonUtility.ToJson() → Application.persistentDataPath
- Web target: JSON.stringify() → localStorage