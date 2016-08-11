[[Authorization]] [[middleware]] must implement `IMiddleware<IAuthorization>` to signal to the [[Pipeline Builder]] that it provides an [[authorization]] mechanism. Any [[middleware]] that specifies `.RunAfter<IAuthorization>()` will be added to the OWIN pipeline after the [[middleware]] that implements `IMiddleware<IAuthorization>` ensuring that the [[authorization]] mechanism is available to [[middleware]] that depends on it.

The methods and properties of the IAuthorization interface are fully described in the XML documentation comments. Please use the Intellisense system in Visual Studio to access this documentation.

The [[example usage]] project in the source code has sample source code that implements the `IAuthorization` interface.

