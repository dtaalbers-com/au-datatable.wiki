This component adds an extra row to your table header (`thead` html element). It will add an filter button and filter input just below your header column. When clicked on the filter button it will show the provided filters. When a value is entered and a filter is selected it will trigger a filter event. That event will provid the selected filter, which column is used and what the entered value is through the callback parameters. Note that it is important that you add the component as <code>as-element</code> because when you don't, the browser doesn't understand it is an extra row in the <code>thead</code> element and renders the component above the table.

```
<table class="table table-bordered table-striped mb-0" au-datatable="on-init.bind: fetch; request.bind: request;">
    <thead>
        <tr>
            <th></th>
            <th data-name="Fullname">Fullname</th>
            <th data-name="Age">Age</th>
            <th data-name="Username">Username</th>
            <th data-name="Email">Email</th>
        </tr>
        <tr as-element="au-datatable-filter" on-filter.bind="fetch" btn-classes="btn btn-default filter-button" filters.bind="filters" columns.bind="[1,2,3,4]" request.bind="request">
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