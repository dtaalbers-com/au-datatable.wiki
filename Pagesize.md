The search components add a single point of filtering for the table. You can place it anywhere on the page.

**Request**<br>
Like every other `au` components, it needs the callback function to control the table data when a event is fired. The components has only one events where you can bind your callback too.

* `on-search-change` This one is fired when a search query is entered in the input (key-up event).

You can throttle the speed at which the event is triggered after the user has entered a character by adding the `debounce` option the component.

```
<div class="header">
    <div class="row">
        <div class="col-122">
            <au-datatable-search 
               debounce="300" 
               placeholder="Search.." 
               input-class="form-control" 
               on-search-change.bind="fetch" 
               request.bind="request">
            </au-datatable-search>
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