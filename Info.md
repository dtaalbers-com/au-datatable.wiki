This component displays information about the data in the table. E.g. what record set is shown and how many records are available for the table.

```                         
<au-datatable-info parameters.bind="parameters" </au-datatable-info>
```
                            
You need to bind the `request` object to the `au-datatable-info` component so that the component is able to calculate and display the current data set and total records available.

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
        <div class="col-md-12">
            <au-datatable-info request.bind="request"></au-datatable-info>
        </div>
    </div>
</div>
```