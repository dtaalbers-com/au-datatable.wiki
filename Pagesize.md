The pagesize component `au-datatable-pagesize` lets you change the page size of the table. You can place it anywhere on the page.

**Request**<br>
Like every other `au` components, it needs the callback function to control the table data when a event is fired. The components has only one events where you can bind your callback too.

* `on-page-size-change` This one is fired when a different page size is selected.

You can decide what page sizes to show in the dropdown by binding an array of numbers to the `page-sizes` property of the component, like this `page-sizes.bind="[25,50,100]"`. The initial pagesize will be the first number in the array you provide.

```
<div class="header">
    <div class="row">
        <div class="col-122">
            <au-datatable-pagesize 
                page-sizes.bind="[25,50,100]" 
                on-page-size-change.bind="fetch" 
                request.bind="request">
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