# Vintage Story ImprovedHandbookRecipes - 1.20.0 → 1.21.6 Update

## Summary of Changes

This update prepares the mod for Vintage Story 1.21.6 (latest stable). The core functionality remains the same, but compatibility updates were made.

### Version Information
- **Previous**: Mod v1.1.3, targeting VS 1.20.0
- **Updated**: Mod v1.2.0, targeting VS 1.21.6
- **Release Date**: March 31, 2026

### Files Modified

1. **modinfo.json**
   - Updated game version dependency from "1.20.0" to "1.21.6"
   - Updated mod version from "1.1.3" to "1.2.0"

2. **Handbook_Patch.cs**
   - Added diagnostic logging to IL transpilation to help debug patch failures
   - Improved error tracking for IL pattern matching
   - No functional changes to core logic

### What Changed in VS 1.20.0 → 1.21.6

The API appears stable with no breaking changes, but:
- IL bytecode may have been optimized or refactored
- Recipe and handbook system refinements
- New aquatic recipes and content

### Known Issues & Testing

**Reported Issue (User Feedback):**
- Some recipes missing buttons
- Buttons that appear may not function correctly
- Mod loads successfully but features are partially broken

**Root Cause Analysis:**
The IL transpilation patches for `RenderInteractiveElements` may not be matching the new bytecode patterns in 1.21.6, even though method signatures haven't changed. This is a common issue when the .NET JIT compiler reorganizes IL instructions.

### Compilation Instructions

#### Requirements
- .NET 7.0 SDK
- Vintage Story 1.21.6 installed
- HarmonyLib 2.x

#### Setup
1. Set the `VINTAGE_STORY` environment variable to your 1.21.6 game installation:
   ```powershell
   $env:VINTAGE_STORY = "C:\Path\To\VintageStory"
   ```

2. Verify the path contains:
   - `VintagestoryAPI.dll`
   - `Lib/0Harmony.dll`
   - `Mods/VSSurvivalMod.dll`
   - Other game DLLs

#### Compiling
```powershell
cd ImprovedHandbookRecipes
dotnet build -c Release
```

Or use Visual Studio:
```
File → Open → Solution → ImprovedHandbookRecipes.sln
Build → Build Solution
```

#### Output
The compiled mod will be at:
```
bin/Release/Mods/mod/
```

Copy contents to your Vintage Story mods folder:
```
~\AppData\Roaming\Vintage Story\mods\ImprovedHandbookRecipes\
```

### Diagnostic Information

If the mod doesn't work after recompilation:

1. **Enable Debug Logging**
   - Check Vintage Story debug output for messages containing "ImprovedHandbookRecipes WARNING"
   - These will indicate if IL transpilation patches are failing

2. **Test Each Feature**
   - [ ] Buttons appear on recipe variants
   - [ ] Mouse wheel scrolls through recipe variants
   - [ ] "+" button adds one set of ingredients
   - [ ] "*" button adds maximum sets possible
   - [ ] Wrench icon shows for tool recipes
   - [ ] Durability cost displayed in tooltip

3. **Check Game Logs**
   - Location: `%APPDATA%\VintageStory\logs\` or game folder `logs\`
   - Look for Harmony patch errors
   - Look for mod initialization messages

### Troubleshooting

#### Issue: Mod doesn't load
- Check that `VintagestoryAPI` version matches 1.21.6
- Verify modinfo.json syntax is valid
- Check game logs for .NET errors

#### Issue: Buttons don't appear
- IL transpilation may be failing silently
- Check debug output for WARNING messages
- Verify `CollectibleBehaviorHandbookTextAndExtraInfo.addCreatedByInfo` is being called

#### Issue: Buttons don't work
- Backend recipe matching may have changed
- Inventory system interface may have changed  
- Try enabling shift-key mode (filter opened inventories)

### Next Steps for Development

If issues persist after 1.21.6 release:

1. **IL Transpilation Fallback**
   - Consider alternative patching strategy if IL bytecode continues changing
   - Use Reflection.Emit for more robust pattern matching
   - Or use prefix/postfix hooks instead of transpilation

2. **API Inspection**
   - Access the 1.21.6 DLLs to inspect actual IL bytecode
   - Use dnSpy to examine `RenderInteractiveElements` methods
   - Compare with 1.20.0 to identify differences

3. **Alternative Approaches**
   - Use event-based hooking instead of IL transpilation
   - Look for public methods/events in newer VS API

### Contact & Support

If you encounter issues:
1. Provide game logs and debug output
2. List exactly which features don't work
3. Specify your Vintage Story version
4. Report on the mod's GitHub: https://github.com/kathanon/VintageStory-ImprovedHandbookRecipes

---

**Updated**: March 31, 2026
**Mod Version**: 1.2.0
**Target Game Version**: 1.21.6 (stable)
