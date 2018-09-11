Pagination is needed to change the pages of the table, luckily a component is provided that will take care of that for you, `au-datatable-pagination`! Place it anywhere on the page. Here is what the component needs.

**Request**<br>
Like every other `au` components, it needs the callback function to control the table data when events are fired. The components has three events where you can bind the same callback too.

* `on-next-page` This one is fired when the next (&raquo;) button is pressed.
* `on-previous-page` This one is fired when the next (&laquo;) button is pressed.
* `on-page-change` This one is fired when the any of the numeric buttons is pressed.

```
<table au-datatable="on-init.bind: fetch; request.bind: request;">
    <thead>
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
<div class="footer">
    <div class="row">
        <div class="col-12">
            <au-datatable-pagination class="float-right" 
                on-next-page.bind="fetch" 
                on-previous-page.bind="fetch" 
                on-page-change.bind="fetch" 
                request.bind="request">
            </au-datatable-pagination>
        </div>
    </div>
</div>
```