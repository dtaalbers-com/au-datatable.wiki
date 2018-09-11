This component adds an extra row to your table header (`thead` html element). It will add a filter button and filter input just below your header column. When clicked on the filter button it will show the provided filters. 

When a value is entered and a filter is selected it will trigger a filter event. That event will provide the selected filter, which column is used and what the entered value is through the callback parameters.

**Important** 
<br>that it is important that you add the component as `as-element` because when you don't, the browser doesn't understand it is an extra row in the `thead` element and renders the component above the table.

**Filters**<br>
The view model needs to have an object available of type `IAuDatatableFilter[]`. The `IAuDatatableFilter` has two requirements. The `description` is shown above in the filter row. `applyToColumns`, this will tell the `au-datatable-filter` component which column to apply the that current filter on. Note that this uses a zero based index.

**Request**<br>
Of course, like all the other components it needs a request callback method. Which will be fired when a filter and a filter value is selected. The filter and value will be provided in the callback via the callback parameter.

```
export class App {

    private request: IAuDatatableRequest = {};
    private filters: IAuDatatableFilter[] =
        [
            {
                description: 'Contains',
                applyToColumns: [1, 2, 3, 4]
            },
            {
                description: 'Equals',
                applyToColumns: [2]
            }
        ];

    constructor(
        private userService: UserService
    ) { }

    private fetch = async (request: IAuDatatableRequest): Promise<IAuDatatableResponse> => {
        const response = await this.userService.search(request);
        return {
            data: response.data,
            totalRecords: response.total
        } as IAuDatatableResponse;
    }
}
```

```
<table au-datatable="on-init.bind: fetch; request.bind: request;">
    <thead>
        <tr>
            <th></th>
            <th>Fullname</th>
            <th>Age</th>
            <th>Username</th>
            <th>Email</th>
        </tr>
        <tr as-element="au-datatable-filter" 
            on-filter.bind="fetch" 
            btn-classes="btn btn-default filter-button" 
            filters.bind="filters" 
            columns.bind="[1,2,3,4]" 
            request.bind="request">
        </tr>
    </thead>
    <tbody>
        <tr repeat.for="item of request.data">
            <td><img src="${ item.thumbnail }"></td>
            <td>${ item.name }</td>
            <td>${ item.age }</td>
            <td>${ item.username }</td>
            <td>${ item.email }</td>
        </tr>
    </tbody>
</table>
```