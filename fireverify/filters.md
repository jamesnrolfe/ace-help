---
title: Filters
order: 3
---

## Filters Overview {#overview}

Filters help you find the doors you want, out of all the doors you can see. They work like the filters on an Excel table.

**You start with everything.** Every option in every filter is ticked, so nothing is hidden yet. The one exception is **Status**: **Superseded** (old records replaced by newer ones) starts unticked, so you only see each door's latest record.

**Each filter is one question about a door**, for example:

- **Client**: who is the door for?
- **Building**: which building is it in?
- **Inspection Frequency**: how often must it be inspected?

**Untick what you don't want.** Only doors matching the options still ticked are kept.

**Filters work together.** If you tick only the client **Acme** and only the frequency **Quarterly**, you get Acme's doors that need checking every 3 months, and nothing else. Inside one filter, a door only has to match one of the options you've ticked.

**You can also narrow by date or by keyword**, for example only inspections from last year, or only doors on "Level 8". See [Date filtering](#date-filtering) and [Keyword filtering](#keyword-filtering).

**Then press the List button** to see the matching records. The number on the button tells you how many there will be.

::: {.callout-tip appearance="simple"}
Got too few results, or none? A filter is probably narrower than you meant. Tick its options back on, or clear the dates and keyword.
:::

## Methods of using filters

There are three ways to filter down your data, which you can choose freely. Switching between these different ways saves the current state of your filters, so you can try different methods out without losing your current filters. 

To see what each filter used in the example below means, see [What do filters mean?](#filter-meanings).

::: {.panel-tabset}

### Filter Boxes {#filter-boxes}

Filter boxes are the simplest and likely the most familiar method of filtering down your records.

![](../assets/filters-boxes-overview.png){fig-alt="Filter boxes overview"}

Each box represents a type of filter. Within each filter, you can select which options you would like to see the results for. 

::: {.callout-tip collapse="false" appearance="simple"}

To select a single value in a list, rather than unchecking every single value except the one you want, you can hover over the value, and click the 'Only' button that appears.

![](../assets/filters-only.png){fig-alt="Filters only button"}

:::


When you do this, you may notice that options change in other filters. This is because the values that you can see at any one time depend on what filters you have currently selected. For example, in the above, if Block B does not have any risers, if you filter to just `Building: 'Block B'`, then `Door Use: 'Riser'` will no longer be an option, as its count is 0.

The numbers on the right of each option is the total count of records shown within that option. For example, it is clear in the above that there are 186 `Package: 'Communal'` doors and 64 `Package: 'Flat Entrance'` doors in this current set. If you filter to just `Package: 'Communal'`, then the counts in the later filter boxes will change to reflect the narrowed filters. This is very useful if you wish to see at a glance how many doors match a certain set of filters.  

::: {.callout-note collapse="false" appearance="simple"}

### When to use

Use Filter Boxes when you are just getting started with filters, or want to see counts across your filter.

:::

### Flow {#flow}

The flow filter is a more visual approach to filtering down records. It shows how categories expand and collapse with number of records.

![](../assets/filter-sankey-overview.png){fig-alt="Flow filter overview"}

To read the flow diagram, start on the left. In the above example, we have two initial filters, `Package: 'Flat Entrance'` and `Package: 'Communal'`. Note how these filters have paths extending into the next filter: `Building`. The width of each path represents how many records flow into the next filter. For example, flat entrance doors extend into all three of the following buildings, and each path is of roughly equal width, so flat entrance doors are roughly evenly spread between the three buildings. 

Continue reading left to right to see how the data flows into each other.

You may notice however, as we get towards the center of the diagram, that it gets crowded, and it is hard to read. This is the main drawback of the Flow filter approach. However, if you know what you are looking for, this can be mitigated.

You can click on individual paths to highlight/narrow down the filters to just those paths. How you see this will depend on which view you are in (see next section).

#### Different flow diagram views {#flow-diagram-views}

There are two ways to view a diagram.

![](../assets/filters-flow-changing-mode.png){fig-alt="Changing filter mode"}

The default value is **Focus**. When you select a path, it narrows down the filters so that only those matching that condition are shown, and the rest are hidden from view. For example, in the above example, if we pressed on `Door User: 'Riser'`, we would see the following:

![](../assets/filters-sankey-flow-narrow-down.png){fig-alt="Narrow down a flow filter (focus)"}

You will notice that all paths both before and after the `Door Use: 'Riser'` filter have been trimmed down to only those where it can be a riser. For example, no `Package: 'Flat Entrance'` doors are shown anymore (as a flat entrance will not be a riser).

Paths to the right of your filter will show the possible outcomes. So we can see here that all risers are due an inspection, and some risers are pending, pass repaired etc. with various overall conditions.

Another option is **Highlight**. The key difference between this and *Focus* is that non-matching options are not hidden from view, rather greyed out. The following is the same narrowed filter `Door Use: 'Riser'`, this time in highlight mode:

![](../assets/filters-flow-narrow-down-highlight.png){fig-alt="Narrow down a flow filter (highlight)"}

You will note that what is 'highlighted' is the same as in the *Focus* example, but this time it is shown in context of all the other records.

::: {.callout-note collapse="false" appearance="simple"}

### When to use

Flow is best for visualising data, and seeing how large certain contributions are compared to others. It tends to work best when you are able to narrow down your search to a reasonable amount of records.

:::

### Text {#filter-text}

Text filtering is a quick method for finding information when you already know the filters for beforehand.

![](../assets/filter-text-overview.png){fig-alt="Text filtering overview"}

The only thing to do here is to type in the box. When you start typing, you will notice that this textbox has autocomplete, which will try to guess what you mean. For example, we can start by typing the beginning of a filter, e.g. `'doo'` (the start of `'Door Use'`):

![](../assets/filter-text-search-doo.png){fig-alt="Text filtering example 1: search 'doo'"}

and it finds that filter. We can use the arrow keys to select it, and `Enter` to apply it. Once applied, it will bring up the available options within that filter:


![](../assets/filter-text-search-door-applied.png){fig-alt="Text filtering example 1: search 'doo' applied"}

and again using the arrow keys, we can select a filter, and apply it using `Enter`. 

::: {.callout-tip collapse="false" appearance="simple"}

To pick several options at once from the same filter, use `Shift + Enter` to pick an option and then continue picking more.

:::

However, there was a faster way to do the same as what we just did. Instead of finding the filter `'Door Use'` and then clicking an option (say `'Riser'`), I could have just searched for `'Riser'` directly:

![](../assets/filter-text-search-riser-directly.png){fig-alt="Text filtering example 2: search 'riser' directly"}

We can see that here, the autocomplete realised that `'Riser'` was an option in the filter `'Door Use'`, and suggested that for us (along with `'Riser mechanical'` and `'Riser electrical'`, which also match the inputted 'Riser').

You will also notice that the counts are displayed on the right next to each option, much like in the Filter Boxes.

If you wish to [search by date](#date-search) or [search by keyword](#keyword) using the text filters, you can do so inline with this text box. 

#### Searching by date {#date-search}

Date searching can be done by typing `'date'` into the search bar, then the dates you want, such as `march 2025` or `last 30 days`. See [Searching by date](#date-search) below for everything you can type.

![](../assets/filter-text-date-search.png){fig-alt="Filter text date search"}


Type `date` into the search bar, then the dates you want. The suggestions show the range you've typed (for example **1 Mar 2025 – 31 Mar 2025**). Press `Enter` to apply it. The quick picks **This month**, **Last 3 months** and **Last 12 months** are also suggested.

Dates filter on the day each door was inspected, and both the first and last day are included.

| Type | Finds inspections | Example |
|---|---|---|
| A year | in that year | `2025` |
| A month | in that month | `2025-03`, `march 2025`, `mar 2025` |
| A month with no year | in the most recent one: this year's, or last year's if it hasn't happened yet | `march`, `sept` |
| A day | on that day | `2025-03-14`, `today`, `yesterday` |
| `this month`, `this year` | from the 1st of this month (or 1 January) up to today | `this month` |
| `last month`, `last year` | in the whole of the previous month or year | `last year` |
| `last` (or `past`) and a number of days, weeks, months or years | from that long ago up to today | `last 30 days`, `past 2 weeks`, `last 6 months` |
| `since` or `from`, then a date | from the start of that date onwards | `since 2024`, `from march 2025` |
| `after`, then a date | from the day after it ends | `after 2024` (2025 onwards) |
| `until` or `to`, then a date | up to the end of that date | `until june 2025` |
| `before`, then a date | up to the day before it starts | `before 2025` (up to 31 Dec 2024) |
| Two dates with `..` between | from the start of the first to the end of the second | `2024..2025`, `jan 2025..mar 2025` |
| `..` with one side left empty | open-ended, like `since` or `until` | `2025..`, `..2024` |

Months can be written in full or by their first three letters or more (`mar`, `march`, `sept`). Days are written year first: `2025-03-14`.

If what you've typed isn't a date the search understands, there's no suggestion for it: check it against the table above.

#### Searching by Keyword {#keyword}

Keyword searching can be done by finding the item in the dropdown surrounded by double quotes.

![](../assets/filter-text-keyword-search.png){fig-alt="Filter text keyword search"}

::: {.callout-note collapse="false" appearance="simple"}


### When to use

Text filtering is best for quick, targeted searches, and can be done the fastest of all the filters. If you don't know what you're looking for, this can be complicated and difficult to work out.

:::

:::

## Date filtering {#date-filtering}

Dates narrow your results to doors inspected between two days. They work alongside your other filters, whichever way you set those.

In the **Filter Boxes** and **Flow** views, set the dates under **Inspection Date**:

- Pick a start date in the first box and an end date in the second. Leave either one empty for an open-ended range, such as everything since a date.
- Or click a quick pick: **This month**, **Last 3 months**, **Last 12 months** or **This year**. Each runs up to today. Click the highlighted one again to clear it.

In the **Text** view, type the dates into the search bar instead. See [Searching by date](#date-search).

Both the start and end days are included. The date is the day of the inspection, so a door inspected twice can appear for one visit and not the other.

## Keyword filtering {#keyword-filtering}

Keywords find records by what's written in them, such as an address, a door ID or a project name. Like dates, they work alongside your other filters.

In the **Filter Boxes** and **Flow** views, type into the box **Filter results by keyword…** and press `Enter`. In the **Text** view, see [Searching by Keyword](#keyword).

How keywords match:

| You type | Finds records where |
|---|---|
| One word, e.g. `1423` | the word appears anywhere in what the results table shows for the record, even as part of a longer word |
| Several words, e.g. `level 8 1423` | every word appears, in any order and anywhere in the record |
| A phrase in double quotes, e.g. `"Level 8" 1423` | the phrase appears exactly as typed, and so does `1423` |

Capital letters don't matter: `riser` finds **Riser**.

If you get too many results, add another word or put a phrase in quotes. If you get none, use fewer words, or check the spelling against what the results table shows.

## What do filters mean? {#filter-meanings}

::: {.panel-tabset}

### Common Filters



<details><summary>Project</summary>
Ace refers to a `Project` as a group of buildings that are usually treated together with a common management.
</details>

<details><summary>Building</summary>
Ace refers to a `Building` as a single building. Some projects only have 1 building.
</details>

<details><summary>Cost Designation</summary>
Cost Designation is the accountable cost center.
</details>

<details><summary>Package</summary>
There are two essential packages -- Flat Entrances and Communal doors.

- **Flat Entrance**: Responsibility of the Tenant. Flat Storage units (e.g. in car parks that are restricted to only the tenant are included)
- **Superseded**: Responsibility of the Managing Agent / Freeholder / Building Owner 
</details>

<details><summary>Inspection Due</summary>
The month in which the next inspection is due.
</details>

<details><summary>Next Inspection</summary>
Whether the inspection is Due, Overdue or OK.

- **Overdue**: The door is overdue for inspection
- **Due**: The door is due this month
- **OK**: The door is not due until earliest next month
</details>

<details><summary>Remedial Status</summary>
The status of the door.

- **No Access**: Ace has never known of an inspection
- **Not Firedoor**: The door has been inspected, but isn't a fire door
- **Pass**: The door was inspected and passed it's last inspection
- **Pass Repaired**: The door was remediated and passed
- **Pending**: The door [failed]{color="red"}
- **Pending Maintenance**: The door has failed, but it is under warranty and Ace will repair it.
</details>

### Optional Filters




<details><summary>Status</summary>
Whether this is the latest record or not. You can see golden thread records for each individial door when you click it.

- **Latest**: The current valid record.  
- **Superseded**: Old records that are not currently valid.  
</details>

<details><summary>Inspection Frequency</summary>
How often inspections are required.

- **Annual**: Annual inspection required by BS:8214, because it's a Flat Entrance, building lower than 11m or other reasons
- **Quarterly**: Quarterly inspection required by BS:8214 because it's a communal door or the build is over 11m.
- **Not Applicable**: The door is not subject to legally mandated inspections, usually because it is not a fire door.
</details>

<details><summary>Client</summary>
The name of the client that we record as the primary beneficiary of the inspection report.
</details>

<details><summary>Group</summary>
If your organisation has multiple groups, then you can filter by internal group.
</details>

:::

::: {.callout-tip collapse="true" appearance="simple"}

## Can't see a filter?

Most clients do not have all filters (especially Optional Filters), because they are not usually useful or don't apply. If you need access, [contact us](mailto:melinda.trufasu@aceconstructions.co.uk).
:::
