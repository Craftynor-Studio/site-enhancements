# Relationships and choices

Hosts present **Site Enhancements** with **Enhancements** and **Ad Filters** tabs. Each source has separate controls for the two kinds; each site has its own controls. Site protection and the Ad Filters tab share the same per-site choice.

For a site, `mapping.json` can declare no relationship, one direction, or both directions:

```json
{
  "format": "site-feature-mapping",
  "version": 1,
  "sites": {
    "example.com": {
      "relationships": [
        { "from": "enhancement", "to": "adFilters", "type": "requires" }
      ]
    }
  }
}
```

`requires` means the `from` part needs the `to` part. Enabling the dependent enables its dependency; disabling the dependency disables the dependent. Add the reverse rule for a mutual dependency. Turning off a dependent alone leaves its dependency on.

`suppresses` means an effective `from` part temporarily prevents `to` from running. Saved choices remain unchanged and return when suppression ends. Contradictory relationships and mutual suppression are rejected.

Every relationship is local to **one source and one canonical site**. An enhancement in source A cannot change filters from source B, even for the same domain. Cross-site and cross-source references are invalid. The mapping contains no source override fields.

Protection policy gates ad filters. An enhancement requiring filters cannot run while those filters are blocked by policy. Independent enhancements continue according to their own choice. Page presentation modes remain independent. Small helpers belong to their parent package rather than receiving extra switches.
