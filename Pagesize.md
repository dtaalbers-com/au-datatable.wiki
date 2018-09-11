The pagesize component lets you change the pagesize (skip parameter) of the table. You can place it anywhere on the page.

```
<div class="header">
    <div class="row">
        <div class="col-122">
            <au-datatable-pagesize page-sizes.bind="[25,50,100]" classes="form-control" on-page-size-change.bind="fetch" request.bind="request">
            </au-datatable-pagesize>
        </div>
    </div>
</div>
<table au-datatable="on-init.bind: fetch; request.bind: request;">
    <thead>
        <tr>
            <th></th>
            <th>Fullname</th>
            <th>Age</th>
            <th>Username</th>
            <th>Email</th>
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