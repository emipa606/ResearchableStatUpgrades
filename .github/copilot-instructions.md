# GitHub Copilot Instructions for Researchable Stat Upgrades (Continued)

## Mod Overview and Purpose

**Researchable Stat Upgrades (Continued)** is a RimWorld mod that adds stat upgrades that can be researched. It is a continuation and update of the original SS Researchable Stat Upgrades mod. The mod allows players to improve various aspects of their colony, such as mining speed, harvest success, construction speed, and combat abilities, through research.

## Key Features and Systems

### Tiers of Stat Upgrades
- **Mining**: Improves mining speed and includes Pneumatic Picks research.
- **Growing**: Enhances harvest speed and success chance.
- **Building**: Increases construction speed and success chance.
- **Animals**: Boosts animal gather speed and gather chance.
- **Productivity**: Enhances move speed and global work speed.
- **Combat**: Improves combat-related stats.
- **Medical Research**: Boosts medical operation speed, quality, and success chance.

### Single Stat Upgrades
- **Nutrient Resynthesis**: Reduces the resource usage of nutrient paste dispensers.
- **Gun Turret Cooldown**: Increases the number of shots fired in bursts by gun turrets.
- **Nutrient Flavoring**: Reduces the mood debuff from eating nutrient paste meals.
- **Psychology**: Increases the chance of prisoner recruitment.
- **Scanner Efficiency**: Reduces the time taken by long-range mineral scanners to detect resources.
- **Meat Cut Charts**: Increases the meat yield from animals.

### Research Dependent Stats
- **ResearchDependentStatDefs**: Handles building-related stats more efficiently.

## Coding Patterns and Conventions

### C# Files
The mod includes several C# files that handle different aspects of the mod's functionality:
- **LogicFieldEditor.cs**: Contains the `LogicFieldEditor` class with the `Resolve` method.
- **ResearchMod_EditDef.cs**: Contains the `ResearchMod_EditDef` class with the `Register` method.
- **ResearchFactor.cs**: Contains the `ResearchFactor` class.
- **ResearchMod_EditIngestibleProperties.cs**: Contains the `ResearchMod_EditIngestibleProperties` class with the `Register` method.
- **ResearchMod_EditVerbProperties.cs**: Contains the `ResearchMod_EditVerbProperties` class with the `Register` method.

### XML Files
The mod uses XML files to define various aspects of the mod:
- **HistoryEventDefs.xml**: Contains `HistoryEventDef` definitions.
- **ResearchProjectDefs_NoPatches.xml**: Contains `ResearchProjectDef` definitions for non-patched projects.
- **ResearchProjectDefs_Productivity.xml**: Contains `ResearchProjectDef` definitions for productivity-related projects.
- **ModSettings.xml**: Contains settings for the mod.
- **ResearchProjectDefs_Building_Animals.xml**: Contains `ResearchProjectDef` definitions for building and animal-related projects.

## XML Integration

### ResearchProjectDefs.xml
The `ResearchProjectDefs.xml` file is used to define research projects and their requirements. Each research project is defined using the `ResearchProjectDef` tag and includes attributes such as `defName`, `requiredResearchFacilities`, and `baseCost`.

xml
<ResearchProjectDef>
  <defName>ResearchableStatUpgrades_MiningSpeed</defName>
  <requiredResearchFacilities>ResearchBench</requiredResearchFacilities>
  <baseCost>1000</baseCost>
  <researchPrerequisites>
    <li>ResearchableStatUpgrades_MiningTier1</li>
  </researchPrerequisites>
</ResearchProjectDef>


### ModSettings.xml
The `ModSettings.xml` file is used to define settings for the mod, such as configuration options.

xml
<XmlExtensions.SettingsMenuDef>
  <modIdentifier>Mlie.ResearchableStatUpgrades</modIdentifier>
  <label>Researchable Stat Upgrades Settings</label>
  <category>Mod Settings</category>
  <priority>500</priority>
  <settings>
    <li>
      <setting>
        <label>Enable Nostalgia Research</label>
        <option>
          <type>bool</type>
          <default>True</default>
        </option>
      </setting>
    </li>
  </settings>
</XmlExtensions.SettingsMenuDef>


## Harmony Patching

### Harmony Patch Example
Harmony patching is used to modify vanilla game behavior without directly editing the game files. The mod includes harmony patches in the C# files to achieve desired effects.

csharp
using HarmonyLib;
using RimWorld;
using Verse;

namespace ResearchableStatUpgrades
{
    [HarmonyPatch(typeof(Mineable))]
    [HarmonyPatch("GetStatValue")]
    public static class Patch_Mineable_GetStatValue
    {
        public static void Postfix(Mineable __instance, StatDef stat, ref float __result)
        {
            if (stat == StatDefOf.MiningSpeed)
            {
                __result *= ResearchFactor.GetMineSpeedModifier(__instance);
            }
        }
    }
}


## Suggestions for Copilot

### General Suggestions
- **Code Snippets**: Provide code snippets for creating new research projects, editing stat values, and integrating with the XML system.
- **Harmony Patches**: Offer examples of how to create and apply harmony patches to modify vanilla game behavior.
- **XML Definitions**: Suggest how to define new research projects and settings in XML files.
- **Debugging**: Provide tips and examples for debugging mod issues, such as using logs and troubleshooting common problems.

### Example Code Snippets
#### Creating a New Research Project
xml
<ResearchProjectDef>
  <defName>ResearchableStatUpgrades_NewStatUpgrade</defName>
  <requiredResearchFacilities>ResearchBench</requiredResearchFacilities>
  <baseCost>5000</baseCost>
  <researchPrerequisites>
    <li>ResearchableStatUpgrades_ExistingStatUpgrade</li>
  </researchPrerequisites>
</ResearchProjectDef>


#### Editing Stat Values
csharp
public static void Register()
{
    StatDef stat = StatDef.Named("MyNewStat");
    stat.Worker = new MyNewStatWorker();
}


#### Applying Harmony Patches
csharp
[HarmonyPatch(typeof(MyVanillaClass))]
[HarmonyPatch("MyVanillaMethod")]
public static class Patch_MyVanillaMethod
{
    public static void Postfix(ref float __result)
    {
        __result *= MyCustomModifier();
    }
}


By following these guidelines, GitHub Copilot can assist developers in efficiently creating and maintaining the Researchable Stat Upgrades (Continued) mod for RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

