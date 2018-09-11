The sort attribute `au-datatable-sort` allows you to sort columns ascending or descending. When added to the `thead` component of your table it will automatically add sort buttons to your header columns.

**Request**<br>
Like every other `au` component, it needs the callback function to control the table data when a event is fired. The component has only one event where you can bind your callback too.

* `on-sort` This one is fired when a search query is entered in the input (key-up event).

You will need to add a `data-name` attribute to your column headers. This name will be used to decide which columns are sortable. The value you enter and the direction for the sorting will be given to your callback function, so that you know which column was sorted on.

```
<table au-datatable="on-init.bind: fetch; request.bind: request;">
    <thead au-datatable-sort="on-sort.bind: fetch; request.bind: request">
        <tr>
            <th></th>
            <th data-name="Fullname">Fullname</th>
            <th data-name="Age">Age</th>
            <th data-name="Username">Username</th>
            <th data-name="Email">Email</th>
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