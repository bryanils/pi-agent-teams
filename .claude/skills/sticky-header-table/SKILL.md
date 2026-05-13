---
name: sticky-header-table
description: Build a data table with sticky header that scrolls vertically (and horizontally when needed) inside a viewport-sized container. Body scrolls, header stays put, page does NOT scroll.
---

# Sticky Header Scroll Table

The ONE working recipe. Copy this verbatim. Do not improvise.

## The pattern (battle-tested from t3reports LoanExplorer)

```tsx
// 1. PAGE WRAPPER — fills available space inside the app shell
<div className="flex min-h-0 flex-1 flex-col">

  // 2. INTERMEDIATE FLEX CHAIN — every level needs min-h-0 + flex-1
  <Tabs className="flex min-h-0 flex-1 flex-col">
    <TabsContent className="flex min-h-0 flex-1 flex-col">

      // 3. SCROLLAREA — gets the flex-1 + min-h-0, NOT a wrapper div
      <ScrollArea className="min-h-0 flex-1 rounded-md border">

        // 4. TABLE with sticky header
        <Table className="min-w-[1100px]">  {/* min-w only if wider than viewport */}
          <TableHeader className="bg-background sticky top-0 z-20 [&_tr]:border-b-0 [&_th]:border-b">
            <TableRow className="border-border hover:bg-background">
              <TableHead className="bg-background">Col A</TableHead>
              <TableHead className="bg-background">Col B</TableHead>
              {/* every TableHead needs bg-background */}
            </TableRow>
          </TableHeader>
          <TableBody>
            {rows.map((r) => <TableRow key={r.id}>...</TableRow>)}
          </TableBody>
        </Table>

        // 5. ONLY if horizontal scroll needed
        <ScrollBar orientation="horizontal" />
      </ScrollArea>
    </TabsContent>
  </Tabs>
</div>
```

## Critical rules — break any one of these and it BREAKS

1. **No `<div>` wrapper inside Table component.** `src/components/ui/table.tsx` must return a bare `<table>`. Any wrapper with `overflow-*` kills `position: sticky`.

2. **`ScrollArea` gets `min-h-0 flex-1`** (NOT a wrapper div around it). The viewport element radix renders inside ScrollArea is what actually scrolls; sticky positions relative to that.

3. **Every flex parent up the chain needs `min-h-0 flex-1 flex-col`**. Miss one → content pushes container larger → page scrolls. Default `min-height: auto` on flex children is what wrecks this.

4. **`TableHeader` classes verbatim:**
   ```
   bg-background sticky top-0 z-20 [&_tr]:border-b-0 [&_th]:border-b
   ```
   - `bg-background` so rows scrolling underneath don't bleed through
   - `sticky top-0` is the actual sticky behavior
   - `z-20` keeps header above body rows
   - `[&_tr]:border-b-0 [&_th]:border-b` moves the border from the row to each th so it sticks WITH the header

5. **Every `TableHead` cell also needs `bg-background`.** Without it the gap between `th` cells shows scrolling content through.

6. **`TableRow` inside `TableHeader`** needs `border-border hover:bg-background` so hover doesn't tint the sticky header.

7. **NO viewport `calc()` math.** No `h-[calc(100vh-9rem)]`. The flex chain handles sizing. If you're typing `calc` you broke rule 3.

## Root-level requirement

The page must live inside a parent that establishes the viewport-bound flex column. In this project that's `<main className="flex min-h-0 flex-1 flex-col overflow-hidden">` inside `__root.tsx`'s `<div className="flex h-screen flex-col">`. If you're starting a project, you need this once at the root.

## Common breakage modes

| Symptom | Cause | Fix |
|---|---|---|
| Whole page scrolls instead of just the body | Missing `min-h-0` somewhere in the flex chain OR overflow on Table wrapper | Audit every parent from page → ScrollArea, add `min-h-0 flex-1` |
| Header scrolls away with body | `<table>` wrapped in a `<div>` with overflow | Strip the wrapper in `table.tsx` |
| Rows show through header gaps | Missing `bg-background` on `TableHead` cells | Add `bg-background` to every TableHead |
| Header border disappears | `[&_tr]:border-b-0 [&_th]:border-b` not applied | Add it to TableHeader |
| Header background flickers on hover | Missing `hover:bg-background` on the header TableRow | Add it |

## What NOT to do

- Do not add `overflow-y-auto` to a Table wrapper. Use ScrollArea.
- Do not give `ScrollArea` a pixel/`calc` height. Use the flex chain.
- Do not put `position: sticky` on `<thead>` without setting `bg-background` and `z-20`.
- Do not wrap `<Table>` in a `<div className="overflow-hidden">` thinking it'll help. It kills sticky.
- Do not nest `ScrollArea` inside another scrolling container. One scroll context per table.

## Reference

Working example: `src/components/vici/LinkedTable.tsx` + `src/routes/vici/browse.tsx` (this project), and `t3reports/src/app/(authenticated)/admin/loan-explorer/_components/LoansTable.tsx` (sibling project, original source of this pattern).
