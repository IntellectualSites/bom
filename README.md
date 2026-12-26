# Bill of materials for IntellectualSites plugins

> [!WARNING]
> This BOM is deprecated and no longer updated. Published versions remain available on Maven Central, so existing builds keep working, but the versions they provide are outdated.

Depend on FastAsyncWorldEdit and PlotSquared directly instead. The documentation contains the Gradle and Maven snippets you need:

* [FastAsyncWorldEdit API usage](https://intellectualsites.gitbook.io/fastasyncworldedit/api/api-usage)
* [PlotSquared API documentation](https://intellectualsites.gitbook.io/plotsquared/api/api-documentation)

## Migrating

1. Remove `com.intellectualsites.bom:bom-newest` or `com.intellectualsites.bom:bom-1.16.x` from your build script.
2. Add a version to every dependency that was declared without one. Besides our plugins, this can affect other dependencies the BOM managed, such as `paper-api`, bStats, ServerLib or PaperLib.
