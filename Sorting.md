The sort attribute `au-datatable-sort` allows you to sort columns ascending or descending. When added to the `thead` component of your table it will automatically add sort buttons to your header columns.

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