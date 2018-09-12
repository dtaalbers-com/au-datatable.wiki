```
export default interface IAuDatatableRequest {
    
    // The value that the user entered in the `au-datatable-search` component.
    searchQuery?: string;

    // The amount of records to skip when fetching data
    skip?: number;

    // The amount of records to fetch
    pageSize?: number;

    // The total amount of records available for the datatable
    totalRecords?: number;

    // The current set of data shown in the datatable
    data?: any[];

    // The current page of the table
    currentPage?: number;

    // The direction to sort the data on
    sortDirection?: string | undefined;

    // The name of the column that is being sorted on
    sortBy?: number;

    // The used filters on the datatable
    filters?: IAuDatatableFilter[];
}
```