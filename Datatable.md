We initialise the table by using the `au-datatable` attribute. This attribute needs two objects. A `request` and a `callback` that fetches the table data based on the parameters provided by the plugin. In my example that is the `fetch` function. Note: make sure you give the `callback` the context of the view model. 

The `callback` function should expect a parameter of type `IAuDatatableRequest`. This parameter will contain all the data you need to properly fetch your data. `Skip`, `Take`, `SearchQuery`, `filters` etc. 

The `callback` should return a response of type `Promise<IAuDatatableResponse>`. It will use the response data to fill the table and other components/attributes with the fetched data. 

 As you can see the view model doesn't require more.

    export class App {

        private request: IAuDatatableRequest = {};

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

Once you've setup your viewmodel with the required objects, you can setup the html table. Add the `au-datatable` attribute to your html table and bind the `request` and the `callback` to it.

    <table class="table table-bordered table-striped" au-datatable="on-init.bind: fetch; request.bind: request;">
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

This is the minimal plumbing you need to start the plugin and render your data. Of course this is not much of usable table! Take a look to the other attributes and components to enrich your table with the available functionalities. Just use what you need!