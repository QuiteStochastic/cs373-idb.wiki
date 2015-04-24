## Search

Several refinements to the search API were considered and rejected due to a lack of time. The first concept we thought about implementing was limiting searches to specific pillars. This would have taken the form of an additional parameter to the search api called pillars. Such a search would have looked like

`/api/search?query=Robert?pillar=characters`

Another feature of search that was dropped due to a lack of time was truncating the descriptions in the search results. Ideally the search results would show about 100 characters of the description around the best match for the search terms. However, this would have required a significant amount of time to implement and our search API was only completed the day before the project was due.

Finally, highlighting of the search terms in the search results was rejected because it would require a large amount of new javascript to be written and we decided time was better spent on other requirements.

## Spoiler Toggle

The Game of Thrones universe is rife with deaths. People who are not caught up with the series may want to avoid information that may spoil recent events. We were considering a spoiler toggle, but decided against since practically everything on the site can be considered a spoiler.

## Hodor Easter Egg

An easter egg was planned which would turn all content on the page into hodor. Hodor hodor huh hodor. Hodor huh. HODOR!

This feature was ultimately discarded since it would not add to our project and again, time was limited. Adding this would have taken time away from work that was required.