## The frozen offset rule

Everything in SaveBlock2 from byte 0 through `saveVersion` can never be reordered. Documented loudly in `include/global.h`, `include/constants/global.h`, and `src/save_migration.c`.

## Adding future feature questions

Add to `sVersionUpdaterSteps[]` in `src/main_menu.c`:
```c
{
    .promptText = sText_YourQuestion,
    .minimumFrom = FROM_VERSION_35,
    .yesActionType = VU_ACTION_SET_FLAG,
    .yesTarget = FLAG_YOUR_FEATURE,
    .yesValue = 0,
    .noActionType = VU_ACTION_NONE,
    .noTarget = 0,
    .noValue = 0,
},
```

For saveblock fields: use `VU_ACTION_SET_SB1_FIELD` + add a case to `ApplyVersionUpdaterAction()`.

## Adding a struct layout migration

1. Define `ME_SAVE_VERSION_X_Y` in `include/constants/global.h`
2. Update `ME_SAVE_VERSION_CURRENT`
3. Add old size constant + update `TryMigrateSectorData` in `src/save_migration.c`
4. If only appending fields: add the new size constant, the fallback logic handles it
5. If reordering fields: write a byte remap function

## Bumping version without new features

Change `ME_SAVE_VERSION_CURRENT`. System silently stamps without bothering the player.

## Tested

- Old save (version 0) → version select → questions → stamp → Continue works
- After save → no prompt on next boot
- New game → version stamped, no migration shown