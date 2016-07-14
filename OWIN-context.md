The Microsoft OWIN package defines an `IOwinContext` interface that is passed through the [[OWIN pipeline]]. This interface defines properties of type `IDictionary<string, object>` as well as `IRequest` and `IResponse` that allow middleware developers to handle the request and return a response.

See the [OWIN documentation](http://owin.org/) for further details.