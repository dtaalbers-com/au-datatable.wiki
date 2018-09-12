```
export default interface IAuDatatableFilter {

    // The description of the filter that is displayed in the column header filters
    description?: string;

    // The value that is entered by the user when filtering
    value?: string | undefined;

    // The index of the column that is currently being filtered on
    selectedColumn?: number;

    // The indexes of the columns (zero based) on where to apply this specific filter on.
    applyToColumns?: number[];
}
```