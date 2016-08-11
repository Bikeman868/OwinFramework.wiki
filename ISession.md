[[Session]] [[middleware]] must implement `IMiddleware<ISession>` to signal to the [[pipeline builder]] that it provides a [[session]] mechanism. Any [[middleware]] that specifies `.RunAfter<ISession>()` will be added to the OWIN pipeline after the [[middleware]] that implements `IMiddleware<ISession>` ensuring that the [[session]] mechanism is available to [[middleware]] that depends on it.

The methods and properties of the `ISession` interface are fully described in the XML documentation comments. Please use the Intellisense system in Visual Studio to access this documentation.

The [[example usage]] project in the source code has sample source code that implements the `ISession` interface.

